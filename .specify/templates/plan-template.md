# Implementation Plan: [FEATURE]

**Branch**: `[###-feature-name]` | **Date**: [DATE] | **Spec**: [link]
**Input**: `/specs/[###-feature-name]/spec.md` 의 Feature specification

**Note**: 이 템플릿은 `/speckit.plan` 명령을 통해 작성됩니다. 구동 방식에 대해서는 `.specify/templates/plan-template.md` 에 기재된 workflow 를 참고하십시오.

## Summary (요약)

[Feature spec 의 기본 요구사항 발췌 + 사전 지식/Research 기반 기술적 접근 방식 요약]

## Technical Context (기술적 배경)

<!--
  작업 필요: 이 섹션의 내용을 프로젝트에 맞는 기술적 세부 정보(Technical details)로
  교체하십시오. 여기에 제시된 구조는 반복 작업(iteration process)을 안내하기 위한
  권장 사항입니다.
-->

**Language/Version**: [예: Python 3.11, Swift 5.9, Rust 1.75 또는 NEEDS CLARIFICATION]  
**Primary Dependencies**: [예: FastAPI, UIKit, LLVM 또는 NEEDS CLARIFICATION]  
**Storage**: [해당할 경우, 예: PostgreSQL, CoreData, files 또는 N/A]  
**Testing**: [예: pytest, XCTest, cargo test 또는 NEEDS CLARIFICATION]  
**Target Platform**: [예: Linux server, iOS 15+, WASM 또는 NEEDS CLARIFICATION]
**Project Type**: [single/web/mobile - 소스 구조를 결정함]  
**Performance Goals**: [도메인에 따라, 예: 1000 req/s, 10k lines/sec, 60 fps 또는 NEEDS CLARIFICATION]  
**Constraints**: [도메인에 따라, 예: <200ms p95, <100MB memory, 오프라인 지원 또는 NEEDS CLARIFICATION]  
**Scale/Scope**: [도메인에 따라, 예: 10k users, 1M LOC, 50 screens 또는 NEEDS CLARIFICATION]

## Constitution Check (프로젝트 헌장 검사)

*GATE: Phase 0 (Research) 전 반드시 통과해야 함. Phase 1 설계 후 재확인.*

[constitution file 에 정의된 내용에 기반하여 검토]

## Project Structure (프로젝트 구조)

### Documentation (해당 Feature의 문서)

```text
specs/[###-feature]/
├── plan.md              # 이 파일 (/speckit.plan 명령의 결과)
├── research.md          # Phase 0 결과물 (/speckit.plan 명령)
├── data-model.md        # Phase 1 결과물 (/speckit.plan 명령)
├── quickstart.md        # Phase 1 결과물 (/speckit.plan 명령)
├── contracts/           # Phase 1 결과물 (/speckit.plan 명령)
└── tasks.md             # Phase 2 결과물 (/speckit.tasks 명령 - plan 명령에서 생성되지 않음)
```

### Source Code (리포지토리 루트)
<!--
  작업 필요: 아래의 예시 트리를 이 Feature의 실제 구조로 교체하십시오.
  사용하지 않는 옵션은 삭제하고, 선택된 구조에 실제 경로(예: apps/admin,
  packages/something)를 확장하여 표기하십시오. 완성된 plan에는 Option 라벨이
  포함되지 않아야 합니다.
-->

```text
# [사용하지 않으면 삭제] Option 1: 단일 프로젝트 (DEFAULT)
src/
├── models/
├── services/
├── cli/
└── lib/

tests/
├── contract/
├── integration/
└── unit/

# [사용하지 않으면 삭제] Option 2: 웹 애플리케이션 ("frontend" 및 "backend" 감지 시)
backend/
├── src/
│   ├── routes/
│   ├── controllers/
│   ├── services/
│   └── repositories/
└── tests/

frontend/
├── src/
│   ├── components/
│   ├── pages/
│   └── services/
└── tests/

# [사용하지 않으면 삭제] Option 3: 모바일 및 API ("iOS/Android" 감지 시)
api/
└── [위에 있는 backend 와 동일]

ios/ or android/
└── [플랫폼 전용 구조: 기능 모듈, UI 플로우, 플랫폼 테스트 등]
```

**Structure Decision**: [위에서 결정/선택된 실제 구조와 디렉토리를 구체적으로 기록]

## Complexity Tracking (복잡성 추적)

> **Constitution Check 에서 피할 수 없는 위반(Violations)이 생겼을 때만 작성하십시오**

| Violation                 | Why Needed (사용 이유) | Simpler Alternative Rejected Because (더 단순한 대안이 거부된 이유) |
| ------------------------- | ---------------------- | ------------------------------------------------------------------- |
| [예: 4번째 프로젝트 추가] | [현재 요구사항]        | [왜 3개 프로젝트로 불충분한지]                                      |
| [예: Repository 패턴]     | [특정 문제 해결]       | [왜 직접 DB 접근으로는 불충분한지]                                  |
