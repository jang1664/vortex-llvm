# Vortex LLVM Support Analysis

이 디렉토리는 LLVM 내에 구현된 Vortex GPGPU 지원에 대한 상세 분석 문서를 포함합니다.

## 문서 목록

1.  **[Vortex LLVM Support Overview](VortexOverview.md)**
    - Vortex LLVM 지원에 대한 전반적인 개요
    - 주요 컴포넌트(Target, Instructions, Intrinsics, Passes) 요약
    - Clang 프론트엔드와의 관계

2.  **[Vortex Branch Divergence Analysis](VortexBranchDivergence.md)**
    - SIMT 실행 모델의 핵심인 분기 발산(Branch Divergence) 처리 로직 분석
    - `VortexBranchDivergence.cpp`의 3단계 패스 상세 설명
    - Split/Join 메커니즘 및 루프 처리 방식

3.  **[Vortex Intrinsic Functions Analysis](VortexIntrinsicFunc.md)**
    - C/C++ 레벨에서 사용 가능한 Vortex 인트린직 함수 목록
    - `VortexIntrinsicFunc.cpp`의 Lowering 과정 분석

4.  **[Vortex Instruction Set Analysis](VortexInstructions.md)**
    - `RISCVInstrInfoVX.td`에 정의된 커스텀 명령어 분석
    - Opcode 인코딩 및 CSR 레지스터 정보

## 개요 (Overview)

Vortex 지원은 LLVM의 RISC-V 백엔드(`llvm/lib/Target/RISCV`)에 통합되어 있으며, `vortex`라는 Subtarget Feature로 구현되어 있습니다.

- **Target Feature**: `vortex`
- **주요 기능**:
    - SIMT 실행 모델 지원 (Branch Divergence Handling)
    - 커스텀 명령어 및 인트린직 지원
    - GPU 특화 기능 (Texture, Rasterization 등)

## Clang 및 프론트엔드

분석 결과, **Clang 프론트엔드(`clang/`)에는 Vortex와 관련된 직접적인 코드 변경 사항이 없습니다.**
Vortex 기능 활성화는 표준 RISC-V 타겟 옵션(`-mattr=+vortex`)을 통해 LLVM 백엔드로 전달됩니다.
