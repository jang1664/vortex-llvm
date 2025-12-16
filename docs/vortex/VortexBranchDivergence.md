# Vortex Branch Divergence Analysis

`VortexBranchDivergence` 패스는 SIMT(Single Instruction, Multiple Threads) 실행 모델을 지원하기 위해 LLVM IR을 변환하는 핵심 컴포넌트입니다. 이 패스는 조건부 분기에서 스레드 간의 제어 흐름이 갈라지는 현상(Divergence)을 감지하고, 하드웨어 마스킹 기능을 활용하여 이를 직렬화(Serialization) 및 재수렴(Re-convergence)하도록 코드를 재구성합니다.

## 파일 정보
- **소스 파일**: `llvm/lib/Target/RISCV/VortexBranchDivergence.cpp`
- **헤더 파일**: `llvm/lib/Target/RISCV/VortexBranchDivergence.h`

## 패스 구성 (Pass Structure)

이 기능은 총 3단계의 패스로 구성되어 순차적으로 실행됩니다.

### 1. VortexBranchDivergence0 (Pre-processing)

이 단계는 IR을 SIMT 실행에 적합한 형태로 정규화(Canonicalization)합니다.

- **Select 명령어 변환**: `SelectInst` (삼항 연산자 `cond ? true : false`)가 발산하는 조건(Divergent Condition)을 가질 경우, 이를 명시적인 `if-then-else` 제어 흐름으로 변환합니다. 이는 하드웨어 마스크 제어가 명령어 단위가 아닌 블록 단위로 이루어지기 때문입니다.
- **Min/Max 인트린직 변환**: `smin`, `smax` 등의 인트린직도 발산하는 경우 분기문으로 변환합니다.
- **Return Block 통합**: 함수 내에 여러 개의 `return` 문이 존재할 경우, 이를 하나의 `UnifiedReturnBlock`으로 통합합니다. 이는 함수 종료 시 모든 스레드가 동기화되어야 하는 SIMT 특성상 필수적입니다.

### 2. VortexBranchDivergence1 (Divergence Handling)

가장 핵심적인 변환을 수행하는 패스입니다. `UniformityAnalysis`를 사용하여 발산 여부를 판단하고 제어 흐름을 변경합니다.

#### A. 루프 처리 (`processLoops`)
루프는 반복 횟수가 스레드마다 다를 수 있으므로 특별한 처리가 필요합니다.

1.  **Preheader**: 루프 진입 전(`LoopPreheader`)에서 현재 스레드 마스크를 백업합니다 (`vx_tmask`).
2.  **Exiting Block**: 루프를 빠져나가는 블록에서, 루프를 계속 수행하는 스레드와 빠져나가는 스레드를 구분해야 합니다.
    - `vx_pred` 또는 `vx_pred_n` 명령어를 사용하여, 루프를 탈출하는 스레드를 현재 활성 마스크에서 제외합니다.
    - 이렇게 하면 루프를 계속 도는 스레드만 활성화된 상태로 루프 바디를 실행하게 됩니다.

#### B. 분기 처리 (`processBranches`)
일반적인 `if-else` 분기에서의 발산을 처리합니다.

1.  **IPDOM 식별**: 발산하는 분기(`div_blocks_`)에 대해, 갈라진 제어 흐름이 다시 합쳐지는 지점인 **Immediate Post-Dominator (IPDOM)**를 찾습니다.
2.  **Split 삽입**: 분기 블록의 마지막(`Terminator`) 직전에 `vx_split`을 삽입합니다.
    - `vx_split`은 현재 마스크를 스택에 저장하고, 조건에 따라 마스크를 업데이트합니다.
3.  **Join Stub 생성**: IPDOM 블록 직전에 새로운 블록(`join_stub`)을 생성합니다.
    - 이 블록에는 `vx_join` 명령어가 삽입됩니다.
    - `vx_join`은 스택에서 마스크를 복원(Pop)하여, 분기 이전의 활성 스레드 상태로 되돌립니다.
4.  **CFG 수정**: IPDOM으로 들어오는 모든 엣지를 `join_stub`를 거치도록 수정하여, 재수렴이 강제되도록 합니다.

### 3. VortexBranchDivergence2 (MachineIR Fixups)

LLVM IR이 기계어(MachineInstr)로 변환된 후, 최종적인 수정을 수행합니다.

- **Opcode Fixup**: `vx_split` 명령어는 기본적으로 `true` 조건에 대해 동작하도록 생성되지만, 실제 분기 명령어가 `BEQ`(같으면 분기)인지 `BNE`(다르면 분기)인지에 따라 의미가 달라질 수 있습니다. 이 패스에서 분기 조건에 맞춰 `vx_split`을 `vx_split_n`(negated)으로 변경합니다.
- **Cleanup**: 최적화 과정에서 분기 자체가 사라지거나 변경된 경우, 짝이 맞지 않는 `vx_split`/`vx_join`을 제거합니다.

## 주요 함수 및 로직

```cpp
// processBranches 요약
void processBranches(...) {
  // 1. IPDOM 찾기
  auto ipdom = PDT.findNearestCommonDominator(succ1, succ2);
  
  // 2. Split 삽입
  auto stack_ptr = CallInst::Create(split_func_, cond, "", branch);
  
  // 3. Join Stub 생성
  auto stub = BasicBlock::Create(..., "join_stub", ...);
  CallInst::Create(join_func_, stack_ptr, "", stub_br);
  
  // 4. Successor 교체 (IPDOM -> Stub)
  replaceSuccessor(pred, ipdom, stub);
}
```

이러한 과정을 통해 Vortex GPU는 하드웨어적인 스택 기반의 마스킹을 사용하여 복잡한 제어 흐름을 효율적으로 처리할 수 있습니다.
