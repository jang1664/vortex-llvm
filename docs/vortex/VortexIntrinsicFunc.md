# Vortex Intrinsic Functions Analysis

Vortex LLVM 백엔드는 C/C++ 수준에서 하드웨어 기능을 직접 제어할 수 있도록 다양한 인트린직(Intrinsic)을 제공합니다. 이 문서는 `VortexIntrinsicFunc.cpp`와 `IntrinsicsRISCV.td`를 기반으로 인트린직의 종류와 처리 과정을 분석합니다.

## 파일 정보
- **구현 파일**: `llvm/lib/Target/RISCV/VortexIntrinsicFunc.cpp`
- **정의 파일**: `llvm/include/llvm/IR/IntrinsicsRISCV.td`

## 인트린직 목록 (Intrinsic List)

Vortex 인트린직은 `int_riscv_vx_*` 접두사를 가집니다.

### 1. 시스템 정보 및 ID 조회
스레드, 워프, 코어 등의 ID와 구성을 조회합니다.

| 인트린직 이름 | C API (예상) | 설명 |
| :--- | :--- | :--- |
| `int_riscv_vx_tid` | `vx_thread_id()` | 현재 스레드 ID (Thread ID) 반환 |
| `int_riscv_vx_wid` | `vx_warp_id()` | 현재 워프 ID (Warp ID) 반환 |
| `int_riscv_vx_cid` | `vx_core_id()` | 현재 코어 ID (Core ID) 반환 |
| `int_riscv_vx_nt` | `vx_num_threads()` | 워프 당 스레드 수 반환 |
| `int_riscv_vx_nw` | `vx_num_warps()` | 코어 당 워프 수 반환 |
| `int_riscv_vx_nc` | `vx_num_cores()` | 전체 코어 수 반환 |

### 2. 제어 흐름 및 동기화 (Control Flow & Sync)
SIMT 실행 제어를 위한 인트린직입니다.

| 인트린직 이름 | 설명 |
| :--- | :--- |
| `int_riscv_vx_tmc` | **Thread Mask Control**: 인자로 전달된 마스크를 사용하여 활성 스레드를 설정합니다. |
| `int_riscv_vx_bar` | **Barrier**: 워프 간 동기화를 수행합니다. (Barrier ID, Warp Count 등을 인자로 받음) |
| `int_riscv_vx_split` | 분기 지점에서 마스크를 저장하고 분할합니다. (컴파일러 내부용) |
| `int_riscv_vx_join` | 분기 병합 지점에서 마스크를 복원합니다. (컴파일러 내부용) |
| `int_riscv_vx_pred` | 조건부 실행을 위한 Predicate 설정 (True 조건) |
| `int_riscv_vx_pred_n` | 조건부 실행을 위한 Predicate 설정 (False 조건) |

### 3. 기타
| 인트린직 이름 | 설명 |
| :--- | :--- |
| `int_riscv_vx_tmask` | 현재 활성 스레드 마스크를 반환합니다. |

## Lowering Process (`VortexIntrinsicFunc.cpp`)

`VortexIntrinsicFuncLowering` 패스는 모듈 레벨에서 동작하며, 특정 이름의 함수 호출을 LLVM 인트린직으로 변환합니다.

### 동작 방식
1.  **타겟 함수 식별**: 코드 내에서 `vx_barrier`, `vx_num_threads` 등의 이름을 가진 함수 호출을 찾습니다.
2.  **Intrinsic 교체**: 해당 호출을 `int_riscv_vx_*` 인트린직 호출로 변경합니다.
3.  **인자 처리**:
    - `vx_barrier(barID, count)`와 같이 인자가 필요한 경우, 적절한 타입(i32 등)으로 변환하여 전달합니다.
    - `vx_tmc(mask)`의 경우 마스크 값을 전달합니다.

```cpp
// 예시: vx_thread_id() 호출을 int_riscv_vx_tid로 변환
if (check == 4) { // vx_thread_id
  auto tidinst = CallInst::Create(tid_func_, "tid", Instr);
  Instr->replaceAllUsesWith(tidinst);
  CallToRemove.insert(Instr);
}
```

이 패스를 통해 개발자는 어셈블리나 복잡한 인트린직 이름을 직접 쓰지 않고도, 직관적인 C 함수 인터페이스로 Vortex의 기능을 활용할 수 있습니다.
