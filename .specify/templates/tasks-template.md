---
description: "기능 구현을 위한 작업 목록 템플릿 (Task list template)"
---

# Tasks: [FEATURE NAME]

**Input**: `/specs/[###-feature-name]/` 의 설계 문서
**Prerequisites**: plan.md (필수), spec.md (User Story 확인용 필수), research.md, data-model.md, contracts/

**Tests**: 아래 예시에는 테스트 작업이 포함되어 있습니다. 테스트는 선택 사항(OPTIONAL)이며, 기능 명세서(feature specification)에서 명시적으로 요청된 경우에만 포함하십시오.

**Organization**: 작업은 각 User Story별로 그룹화되어, 각 Story를 독립적으로 구현하고 테스트할 수 있도록 합니다.

## Format: `[ID] [P?] [Story] 설명`

- **[P]**: 병렬 실행 가능 (Parallel) - 서로 다른 파일이며 의존성 없음
- **[Story]**: 해당 작업이 속한 User Story (예: US1, US2, US3)
- 설명에 정확한 파일 경로(File Paths)를 포함하십시오.

## Path Conventions

- **Single project**: 리포지토리 루트의 `src/`, `tests/`
- **Web app**: `backend/src/`, `frontend/src/`
- **Mobile**: `api/src/`, `ios/src/` 또는 `android/src/`
- 아래 예시 경로는 단일 프로젝트를 가정합니다 - plan.md 구조에 따라 조정하십시오.

<!-- 
  ============================================================================
  중요: 아래 작업들은 예시(SAMPLE TASKS)일 뿐입니다.
  
  /speckit.tasks 명령은 다음을 바탕으로 실제 작업으로 교체해야 합니다:
  - spec.md의 User Stories (우선순위 P1, P2, P3... 포함)
  - plan.md의 기능 요구사항 (Feature requirements)
  - data-model.md의 엔티티 (Entities)
  - contracts/의 엔드포인트 (Endpoints)
  
  작업은 각 User Story가 다음을 충족할 수 있도록 구성되어야 합니다:
  - 독립적으로 구현 가능
  - 독립적으로 테스트 가능
  - MVP 증분(increment)으로 전달 가능
  
  생성된 tasks.md 파일에서 이 샘플 작업들을 유지하지 마십시오.
  ============================================================================
-->

## Phase 1: Setup (공통 인프라/Shared Infrastructure)

**Purpose**: 프로젝트 초기화 및 기본 구조 설정

- [ ] T001 [P] ../shared_ssot 과의 스키마 및 문서 동기화(SSOT) 우선 점검
- [ ] T002 구현 계획(Implementation plan)에 따라 프로젝트 구조 생성
- [ ] T003 [Framework] 의존성을 포함한 [Language] 프로젝트 초기화
- [ ] T003 [P] Linting 및 Formatting 도구 설정

---

## Phase 2: Foundational (차단형 필수 요건/Blocking Prerequisites)

**Purpose**: 어떤 User Story를 구현하기 전에도 반드시 완료되어야 하는 핵심 인프라

**⚠️ CRITICAL**: 이 단계가 완료되기 전에는 어떤 User Story 작업도 시작할 수 없습니다.

Foundational 작업 예시 (프로젝트에 따라 조정):

- [ ] T004 Database schema 및 migrations 프레임워크 설정
- [ ] T005 [P] Authentication/Authorization 프레임워크 구현
- [ ] T006 [P] API Routing 및 Middleware 구조 설정
- [ ] T007 모든 Story가 의존하는 기본 Models/Entities 생성
- [ ] T008 Error handling 및 Logging 인프라 구성
- [ ] T009 환경 설정 관리(Environment configuration management) 구축

**Checkpoint**: Foundation 준비 완료 - 이제 User Story 구현을 병렬로 시작할 수 있습니다.

---

## Phase 3: User Story 1 - [제목] (Priority: P1) 🎯 MVP

**Goal**: [이 Story가 제공하는 가치에 대한 간략한 설명]

**Independent Test**: [이 Story가 독립적으로 작동하는지 확인하는 방법]

### User Story 1을 위한 테스트 (선택 사항 - 테스트가 요청된 경우에만) ⚠️

> **참고: 구현 전에 이 테스트들을 먼저 작성하고, 실패(FAIL)하는지 확인하십시오.**

- [ ] T010 [P] [US1] tests/contract/test_[name].py 에 [endpoint]용 Contract test 작성
- [ ] T011 [P] [US1] tests/integration/test_[name].py 에 [user journey]용 Integration test 작성

### User Story 1 구현

- [ ] T012 [P] [US1] src/repositories/[entity1]-repository.ts 에 [Entity1] Repository 생성
- [ ] T013 [P] [US1] src/repositories/[entity2]-repository.ts 에 [Entity2] Repository 생성
- [ ] T014 [US1] src/services/[service]-service.ts 에 [Service] 구현 (T012, T013에 의존, try-catch 기반 에러 핸들링 포함)
- [ ] T015 [US1] src/controllers/[controller]-controller.ts 에 [Controller] 구현
- [ ] T016 [US1] src/routes/[route]-route.ts 에 Route 설정 및 Middleware 연동
- [ ] T017 [US1] Validation 및 전역 Error handling 처리 (Global error handler에서 throw된 에러 맵핑)
- [ ] T018 [US1] User Story 1 작업에 대한 Logging 및 보안/성능 요소 점검

**Checkpoint**: 이 시점에서 User Story 1은 완전히 기능해야 하며 독립적으로 테스트 가능해야 합니다.

---

## Phase 4: User Story 2 - [제목] (Priority: P2)

**Goal**: [이 Story가 제공하는 가치에 대한 간략한 설명]

**Independent Test**: [이 Story가 독립적으로 작동하는지 확인하는 방법]

### User Story 2를 위한 테스트 (선택 사항 - 테스트가 요청된 경우에만) ⚠️

- [ ] T018 [P] [US2] tests/contract/test_[name].py 에 [endpoint]용 Contract test 작성
- [ ] T019 [P] [US2] tests/integration/test_[name].py 에 [user journey]용 Integration test 작성

### User Story 2 구현

- [ ] T020 [P] [US2] src/models/[entity].py 에 [Entity] 모델 생성
- [ ] T021 [US2] src/services/[service].py 에 [Service] 구현
- [ ] T022 [US2] src/[location]/[file].py 에 [endpoint/feature] 구현
- [ ] T023 [US2] 필요한 경우 User Story 1 컴포넌트와 통합

**Checkpoint**: 이 시점에서 User Story 1과 2가 모두 독립적으로 작동해야 합니다.

---

## Phase 5: User Story 3 - [제목] (Priority: P3)

**Goal**: [이 Story가 제공하는 가치에 대한 간략한 설명]

**Independent Test**: [이 Story가 독립적으로 작동하는지 확인하는 방법]

### User Story 3를 위한 테스트 (선택 사항 - 테스트가 요청된 경우에만) ⚠️

- [ ] T024 [P] [US3] tests/contract/test_[name].py 에 [endpoint]용 Contract test 작성
- [ ] T025 [P] [US3] tests/integration/test_[name].py 에 [user journey]용 Integration test 작성

### User Story 3 구현

- [ ] T026 [P] [US3] src/models/[entity].py 에 [Entity] 모델 생성
- [ ] T027 [US3] src/services/[service].py 에 [Service] 구현
- [ ] T028 [US3] src/[location]/[file].py 에 [endpoint/feature] 구현

**Checkpoint**: 모든 User Story가 이제 독립적으로 작동해야 합니다.

---

## Phase N: Polish & Cross-Cutting Concerns (마무리 및 공통 개선)

**Purpose**: 여러 User Story에 영향을 미치는 개선 사항

- [ ] TXXX [P] docs/ 에 문서 업데이트
- [ ] TXXX 코드 정리(Cleanup) 및 리팩토링(Refactoring)
- [ ] TXXX 모든 Story에 걸친 성능 최적화(Performance optimization)
- [ ] TXXX [P] 요청된 경우 tests/unit/ 에 추가 Unit tests 작성
- [ ] TXXX 보안 강화(Security hardening)
- [ ] TXXX quickstart.md 검증 실행

---

## Dependencies & Execution Order (의존성 및 실행 순서)

### Phase Dependencies (단계별 의존성)

- **Setup (Phase 1)**: 의존성 없음 - 즉시 시작 가능
- **Foundational (Phase 2)**: Setup 완료 후 시작 - 모든 User Story의 진행을 차단(BLOCK)함
- **User Stories (Phase 3+)**: 모두 Foundational 단계 완료에 의존함
  - 이후 User Story들은 병렬로 진행 가능 (인력 여유 시)
  - 또는 우선순위 순서대로(P1 → P2 → P3) 순차적 진행
- **Polish (Final Phase)**: 원하는 모든 User Story가 완료된 후 시작

### User Story Dependencies (User Story 간 의존성)

- **User Story 1 (P1)**: Foundational (Phase 2) 이후 시작 가능 - 다른 Story에 대한 의존성 없음
- **User Story 2 (P2)**: Foundational (Phase 2) 이후 시작 가능 - US1과 통합될 수 있으나 독립적으로 테스트 가능해야 함
- **User Story 3 (P3)**: Foundational (Phase 2) 이후 시작 가능 - US1/US2와 통합될 수 있으나 독립적으로 테스트 가능해야 함

### Within Each User Story (User Story 내 순서)

- 테스트(포함된 경우)는 반드시 구현 전에 작성되어야 하며, 실패(FAIL)하는 것을 확인해야 함
- Services 전에 Models
- Endpoints 전에 Services
- 통합(Integration) 전에 핵심 구현(Core implementation)
- 다음 우선순위로 넘어가기 전에 해당 Story 완료

### Parallel Opportunities (병렬 실행 기회)

- [P] 표시된 모든 Setup 작업은 병렬 실행 가능
- [P] 표시된 모든 Foundational 작업은 병렬 실행 가능 (Phase 2 내에서)
- Foundational 단계가 완료되면, 모든 User Story는 동시에 시작 가능 (팀 역량이 허용하는 경우)
- User Story 하나 내에서 [P] 표시된 모든 테스트는 병렬 실행 가능
- Story 내에서 [P] 표시된 모델들은 병렬 실행 가능
- 서로 다른 User Story는 팀원들에 의해 병렬로 작업될 수 있음

---

## Parallel Example: User Story 1 (병렬 실행 예시)

```bash
# User Story 1의 모든 테스트를 한꺼번에 실행 (테스트 요청 시):
Task: "Contract test for [endpoint] in tests/contract/test_[name].py"
Task: "Integration test for [user journey] in tests/integration/test_[name].py"

# User Story 1의 모든 모델을 한꺼번에 생성:
Task: "Create [Entity1] model in src/models/[entity1].py"
Task: "Create [Entity2] model in src/models/[entity2].py"
```

---

## Implementation Strategy (구현 전략)

### MVP First (User Story 1 전용)

1. Phase 1 완료: Setup
2. Phase 2 완료: Foundational (중요 - 모든 Story를 차단함)
3. Phase 3 완료: User Story 1
4. **STOP and VALIDATE**: User Story 1을 독립적으로 테스트
5. 준비되었다면 배포/데모 진행

### Incremental Delivery (증분 전달)

1. Setup + Foundational 완료 → Foundation 준비 완료
2. User Story 1 추가 → 독립적 테스트 → 배포/데모 (MVP!)
3. User Story 2 추가 → 독립적 테스트 → 배포/데모
4. User Story 3 추가 → 독립적 테스트 → 배포/데모
5. 각 Story는 이전 Story를 깨뜨리지 않으면서 가치를 추가함

### Parallel Team Strategy (병렬 팀 전략)

여러 개발자가 있는 경우:

1. 팀이 함께 Setup + Foundational 완료
2. Foundational 완료 후:
   - 개발자 A: User Story 1
   - 개발자 B: User Story 2
   - 개발자 C: User Story 3
3. 각 Story는 독립적으로 완료 및 통합됨

---

## Notes (참고 사항)

- [P] 작업 = 서로 다른 파일, 의존성 없음
- [Story] 라벨은 추적성을 위해 작업을 특정 User Story에 매핑함
- 각 User Story는 독립적으로 완료 및 테스트 가능해야 함
- 구현 전에 테스트가 실패하는지 확인하십시오.
- 각 작업 또는 논리적 그룹 완료 후 커밋(Commit)하십시오.
- 필요할 때마다 중단하여 Story를 독립적으로 검증(Validate)하십시오.
- 피해야 할 사항: 모호한 작업, 동일 파일 충돌, 독립성을 깨뜨리는 Story 간 의존성
