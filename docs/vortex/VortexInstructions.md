# Vortex Instruction Set Analysis

Vortex GPGPU는 RISC-V ISA를 기반으로 하며, SIMT 실행 및 GPU 특화 기능을 위해 커스텀 명령어 세트를 추가했습니다. 이 문서는 `RISCVInstrInfoVX.td`에 정의된 명령어들을 분석합니다.

## 파일 정보
- **정의 파일**: `llvm/lib/Target/RISCV/RISCVInstrInfoVX.td`

## Opcode 공간
Vortex 명령어는 RISC-V의 **Custom** opcode 공간을 사용합니다.

- **RISCV_CUSTOM0** (`0b0001011`, `0x0B`): 제어 흐름 및 스레드 관리 명령어
- **RISCV_CUSTOM1** (`0b0101011`, `0x2B`): 텍스처 및 래스터 연산 명령어

## 명령어 상세 (Instruction Details)

### 1. 제어 흐름 및 스레드 관리 (Control Flow & Thread Management)
주로 `CUSTOM0` opcode를 사용하며, `func3` 필드로 세부 기능을 구분합니다.

| 명령어 | Mnemonic | Opcode | Func3 | 인자 | 설명 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Thread Mask Control** | `vx_tmc` | CUSTOM0 | 0 | `rs1` | `rs1` 레지스터 값으로 활성 스레드 마스크를 설정합니다. |
| **Warp Spawn** | `vx_wspawn` | CUSTOM0 | 1 | `rs1`, `rs2` | `rs1`(PC), `rs2`(Mask)를 사용하여 새로운 워프를 생성합니다. |
| **Split** | `vx_split` | CUSTOM0 | 2 | `rd`, `rs1` | 분기 지점. `rs1`(predicate)에 따라 마스크를 분할하고, 이전 마스크를 스택에 저장한 뒤 스택 포인터를 `rd`에 반환합니다. |
| **Split Negated** | `vx_split_n` | CUSTOM0 | 2 | `rd`, `rs1` | `vx_split`과 같으나, 조건이 반대(`!rs1`)인 경우를 우선 실행합니다. (`rs2=1`로 구분) |
| **Join** | `vx_join` | CUSTOM0 | 3 | `rs1` | 분기 병합. `rs1`(스택 포인터) 위치에서 마스크를 복원합니다. |
| **Barrier** | `vx_bar` | CUSTOM0 | 4 | `rs1`, `rs2` | `rs1`(BarID), `rs2`(WarpCount)를 사용하여 워프 동기화를 수행합니다. |
| **Predicate** | `vx_pred` | CUSTOM0 | 5 | `rs1`, `rs2` | `rs1`(cond), `rs2`(mask)를 사용하여 조건부 실행 마스크를 계산합니다. |

### 2. 그래픽스 및 메모리 (Graphics & Memory)
`CUSTOM1` opcode를 사용합니다.

| 명령어 | Mnemonic | Opcode | Func3 | 인자 | 설명 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Texture Lookup** | `vx_tex` | CUSTOM1 | 0 | `rd`, `rs1`.. | 텍스처 메모리에서 데이터를 읽어옵니다. |
| **Raster Op** | `vx_rop` | CUSTOM1 | 1 | `rs1`.. | 래스터화 관련 연산을 수행합니다. |

### 3. CSR (Control Status Registers)
Vortex는 하드웨어 상태를 조회하기 위해 전용 CSR을 정의합니다.

| CSR 이름 | 주소 | 설명 |
| :--- | :--- | :--- |
| `CSR_TID` | `0xCC0` | Thread ID |
| `CSR_WID` | `0xCC1` | Warp ID |
| `CSR_CID` | `0xCC2` | Core ID |
| `CSR_GID` | `0xCC3` | Grid ID |
| `CSR_TMASK` | `0xCC4` | 현재 활성 스레드 마스크 |
| `CSR_NT` | `0xFC0` | Number of Threads (per Warp) |
| `CSR_NW` | `0xFC1` | Number of Warps (per Core) |
| `CSR_NC` | `0xFC2` | Number of Cores |

## TableGen 패턴 매칭
LLVM 인트린직을 실제 명령어로 변환하기 위한 패턴(`Pat`)이 정의되어 있습니다.

```tablegen
// 예시: int_riscv_vx_tmc 인트린직을 VX_TMC 명령어로 변환
def : Pat<(int_riscv_vx_tmc_i32 GPR:$rs1), (VX_TMC GPR:$rs1)>;

// 예시: int_riscv_vx_tid 인트린직을 CSR 읽기 명령어로 변환
def : Pat<(int_riscv_vx_tid_i32), (CSRRS CSR_TID.Encoding, (XLenVT X0))>;
```

이러한 정의를 통해 LLVM 백엔드는 IR 단계의 인트린직을 적절한 기계어 코드로 변환할 수 있습니다.
