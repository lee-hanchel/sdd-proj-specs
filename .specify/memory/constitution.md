<!--
  Sync Impact Report:
  - Version: 0.1.0 -> 1.0.0
  - Modified Principles:
    - Added: 보안 우선 (Security First)
    - Added: 코드 품질 (Code Quality)
    - Added: 사용자 경험의 일관성 (Consistent UX)
    - Added: 성능 지향 (Performance Oriented)
    - Added: 계층화된 아키텍처 (Layered Architecture)
    - Added: 데이터 보호 (Data Protection)
  - Added Sections: 코딩 규칙 (Coding Standards), Naming, Error Handling, SSOT
  - Removed Sections: Default Template Principles
  - Templates requiring updates:
    - `plan-template.md` (✅ updated)
    - `tasks-template.md` (✅ updated)
-->

# Project Constitution

## Core Principles

### I. 보안 우선 (Security First)
모든 통신은 HTTPS 기반(Nginx Proxy)으로 이루어져야 하며, 명시적으로 허용되지 않은 권한 없는 접근은 기본적으로 시스템에서 원천 차단해야 합니다.

### II. 성능 지향 (Performance Oriented)
대용량 데이터 처리와 효율적인 이미지 최적화를 기본 설계 원칙으로 삼아야 합니다.

### III. 계층화된 아키텍처 (Layered Architecture)
관심사 분리(Separation of Concerns)를 위해 반드시 4계층 구조인 `Route` - `Controller` - `Service` - `Repository` 패턴을 강제합니다.

### IV. 데이터 보호 (Data Protection)
비밀번호는 서명되거나 저장되기 전 항상 고성능 해싱 알고리즘을 사용해 보호해야 하며, API 응답 시에는 사용자의 민감 정보가 불필요하게 노출되지 않도록 엄격히 통제해야 합니다.

### V. 코드 품질 및 가독성 (Readability & Maintainability)
과도하게 축약된 간결함보다는 가독성과 유지보수성을 최우선 원칙으로 삼으며, 언제나 명확하고 의도가 전달되는 변수명과 함수명을 사용해야 합니다.

### VI. 사용자 경험(UX)의 일관성 (Consistent UX)
백엔드 응답 규격부터 클라이언트 인터페이스에 이르기까지 일관성 있는 구조와 사용자 경험을 유지해야 합니다. 

## 코딩 규칙 (Coding Standards)

### 명명 규칙 (Naming)
- **Variables/Functions (변수/함수):** `camelCase`
- **Classes/Interfaces/Types (클래스/인터페이스/타입):** `PascalCase`
- **Files (파일명):** `kebab-case` (예: `user-service.ts`)
- **Constants (상수):** `UPPER_SNAKE_CASE`

### 에러 핸들링 (Error Handling)
- `try-catch` 블록은 주로 **Service 레이어**에서 트랜잭션과 비즈니스 로직을 감쌀 때 관리합니다.
- 예외 상황이 발생하면 `throw`를 통해 예외를 던지고, 애플리케이션 최상단의 전역 에러 핸들러(Global Error Handler)에서 일괄적으로 포맷에 맞게 처리 및 응답합니다.

## SSOT (Single Source of Truth)

- 프로젝트 외부에 `../shared_ssot` 리포지토리/폴더가 없으면 새롭게 생성합니다.
- `../shared_ssot/.../contracts/` 에 이전에 정의된 명세나 문서가 존재할 경우, 작업 중인 현재 기능의 `specs/.../contracts/` 문서들을 기준 삼아 반드시 양방향 동기화를 진행하여 단일 정보 출처를 유지해야 합니다.

## Governance

헌장은 모든 개발 및 리뷰에 앞서 최우선 기준으로 작용합니다. 모든 PR 및 구현은 헌장에 기재된 4계층 아키텍처 및 코딩 규칙, SSOT 동기화를 준수하는지 검토받아야 합니다.

**Version**: 1.0.0 | **Ratified**: 2026-02-21 | **Last Amended**: 2026-02-21
