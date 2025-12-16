# Vortex LLVM Support: Detailed Code Analysis

이 문서는 LLVM 내 Vortex GPGPU 지원 구현에 대한 심층 분석 보고서입니다. Vortex는 RISC-V 기반의 SIMT(Single Instruction, Multiple Threads) 아키텍처를 지원하며, 이를 위해 LLVM 백엔드에 커스텀 명령어와 분기 발산(Branch Divergence) 처리 로직이 추가되었습니다.

## 1. 아키텍처 및 실행 모델 (Architecture & Execution Model)

Vortex는 GPU와 유사한 SIMT 모델을 따릅니다. 여러 스레드(Thread)가 워프(Warp) 단위로 묶여 동일한 명령어를 실행하지만, 각 스레드는 서로 다른 데이터를 처리할 수 있습니다.

### 분기 발산 (Branch Divergence)
조건부 분기(`if-else`)에서 워프 내의 일부 스레드는 `true` 경로로, 다른 스레드는 `false` 경로로 이동해야 할 때 "발산(Divergence)"이 발생합니다. Vortex는 하드웨어적으로 이를 처리하기 위해 **Split/Join** 메커니즘을 사용합니다.

- **Split**: 분기 지점에서 실행 마스크를 저장하고, 우선 한쪽 경로(예: taken)를 실행하도록 설정합니다.
- **Join**: 분기 경로가 다시 합쳐지는 지점(Re-convergence point)에서, 대기 중이던 다른 경로(예: not-taken)의 스레드를 실행하거나 원래의 마스크를 복원합니다.

## 2. 주요 파일 및 컴포넌트 (Key Files & Components)

| 파일 경로 | 설명 |
| :--- | :--- |
| `llvm/lib/Target/RISCV/VortexBranchDivergence.cpp` | **핵심 로직**. 분기 발산 분석 및 제어 흐름 구조화(Structurization) 패스. |
| `llvm/lib/Target/RISCV/RISCVInstrInfoVX.td` | Vortex 커스텀 명령어(TableGen) 정의. |
| `llvm/lib/Target/RISCV/VortexIntrinsicFunc.cpp` | C API 함수 호출을 LLVM Intrinsic으로 변환하는 패스. |
| `llvm/include/llvm/IR/IntrinsicsRISCV.td` | Vortex용 LLVM Intrinsic 정의. |

---

## 3. 상세 코드 분석: VortexBranchDivergence.cpp

이 파일은 SIMT 실행을 지원하기 위해 가장 중요한 역할을 합니다. 총 3단계의 패스로 구성되어 있습니다.

### 3.1. Pass 0: Pre-processing (`VortexBranchDivergence0`)

이 패스는 함수가 SIMT 실행에 적합하도록 IR을 정규화합니다.

**주요 기능:**
1.  **Select 명령어 Lowering**: `SelectInst`(삼항 연산자 등)가 발산하는 경우, 이를 명시적인 `if-then-else` 분기로 변환합니다. 이는 하드웨어 마스킹을 적용하기 위함입니다.
2.  **Return Block 통합**: 함수에 여러 개의 `return` 문이 있는 경우, 이를 하나의 종료 블록(Unified Return Block)으로 통합합니다. 이는 SIMT 재수렴을 보장하기 위해 필수적입니다.

```cpp
// VortexBranchDivergence.cpp (Lines 1020-1050 approx)
// 모든 리턴 블록을 하나로 통합하는 로직
BasicBlock *NewRetBlock = BasicBlock::Create(Context, "UnifiedReturnBlock", &F);
// ... PHI 노드 생성 및 기존 리턴을 분기로 변경 ...
for (auto BB : ReturningBlocks) {
  BranchInst::Create(NewRetBlock, BB);
}
```

### 3.2. Pass 1: Divergence Handling (`VortexBranchDivergence1`)

가장 핵심적인 패스로, `UniformityAnalysis`를 사용하여 발산하는 분기를 찾고 `vx_split`/`vx_join`을 삽입합니다.

**주요 로직:**

1.  **분기 분석**: `UniformityAnalysis`를 통해 조건부 분기가 "Uniform"(모든 스레드가 동일하게 이동)인지 "Divergent"(스레드마다 다를 수 있음)인지 판단합니다.
2.  **IPDOM 계산**: 발산하는 분기의 재수렴 지점인 **Immediate Post-Dominator (IPDOM)**를 찾습니다.
3.  **Split 삽입**: 발산 분기 직전에 `vx_split` 인트린직을 삽입합니다.
4.  **Join 삽입**: IPDOM 직전에 `join_stub` 블록을 만들고 `vx_join` 인트린직을 삽입합니다.

```cpp
// VortexBranchDivergence.cpp (Lines 1400-1430 approx)
// 1. Split 삽입
auto stack_ptr = CallInst::Create(split_func_, cond, "", branch);

// 2. Join Stub 생성 및 Join 삽입
auto stub = BasicBlock::Create(*context, "join_stub", function, ipdom);
auto stub_br = BranchInst::Create(ipdom, stub);
CallInst::Create(join_func_, stack_ptr, "", stub_br);

// 3. IPDOM으로 가는 엣지를 Join Stub로 우회
FindSuccessor(block, ipdom, preds);
for (auto pred : preds) {
  replaceSuccessor_.replaceSuccessor(pred, ipdom, stub);
}
```

**루프 처리 (`processLoops`)**:
루프의 경우, 루프 진입 전 마스크를 백업(`vx_tmask`)하고, 루프를 빠져나가는 엣지에서 `vx_pred`를 사용하여 활성 스레드를 관리합니다.

### 3.3. Pass 2: MachineIR Fixups (`VortexBranchDivergence2`)

IR 레벨에서 처리된 내용을 기계어 생성 직전에 정리합니다.

- **Opcode Fixup**: 분기 조건(`BEQ` vs `BNE`)에 따라 `vx_split`을 `vx_split_n`(negated)으로 변경합니다.
- **Cleanup**: 최적화 과정에서 불필요해진 `vx_split`/`vx_join` 쌍을 제거하거나, 임시로 사용된 `vx_mov`를 정리합니다.

---

## 4. 상세 코드 분석: VortexIntrinsicFunc.cpp

이 파일은 사용자가 C/C++ 코드에서 Vortex 기능을 쉽게 사용할 수 있도록 돕는 "Lowering" 패스입니다.

**기능:**
사용자가 `vx_thread_id()`, `vx_barrier()` 같은 함수를 호출하면, 이를 컴파일러가 인식하여 해당하는 LLVM Intrinsic(`int_riscv_vx_tid`, `int_riscv_vx_bar` 등)으로 바꿔치기합니다.

```cpp
// VortexIntrinsicFunc.cpp
std::vector<StringRef> FTargets = {
  "vx_barrier", "vx_num_threads", "vx_thread_id", ...
};

// 함수 이름을 확인하여 Intrinsic으로 교체
if (check == 4) { // vx_thread_id
  auto tidinst = CallInst::Create(tid_func_, "tid", Instr);
  Instr->replaceAllUsesWith(tidinst);
}
```

---

## 5. 명령어 정의 (Instruction Definitions)

`RISCVInstrInfoVX.td` 파일에 정의된 주요 명령어입니다. `RISCV_CUSTOM0` (opcode `0x0B`) 영역을 주로 사용합니다.

| 명령어 | Opcode | 설명 |
| :--- | :--- | :--- |
| `vx_tmc` | `CUSTOM0` | **Thread Mask Control**: 활성 스레드 마스크를 레지스터 값으로 설정합니다. |
| `vx_wspawn` | `CUSTOM0` | **Warp Spawn**: 지정된 PC와 마스크로 새로운 워프를 생성합니다. |
| `vx_split` | `CUSTOM0` | **Divergence Split**: 현재 마스크를 스택에 저장하고, 조건에 따라 마스크를 업데이트합니다. |
| `vx_join` | `CUSTOM0` | **Divergence Join**: 스택에서 마스크를 복원하여 재수렴합니다. |
| `vx_bar` | `CUSTOM0` | **Barrier**: 워프 간 동기화를 수행합니다. |

```tablegen
// RISCVInstrInfoVX.td
def VX_SPLIT : RVInstR<0, 2, RISCV_CUSTOM0, (outs GPR:$rd), (ins GPR:$rs1), "vx_split", "$rd, $rs1">;
def VX_JOIN  : RVInstR<0, 3, RISCV_CUSTOM0, (outs), (ins GPR:$rs1), "vx_join", "$rs1">;
```

## 6. 결론

Vortex LLVM 백엔드는 표준 RISC-V 컴파일러에 **SIMT 제어 흐름 관리** 기능을 추가한 형태입니다. 가장 중요한 부분은 `VortexBranchDivergence` 패스로, 여기서 일반적인 순차 실행 프로그램을 GPU 스타일의 병렬 실행 흐름으로 변환하는 작업이 수행됩니다.
