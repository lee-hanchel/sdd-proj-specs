---
description: 가용한 설계 산출물을 바탕으로 실행 가능하고 의존성이 정렬된 tasks.md를 생성합니다. (Generate actionable tasks.md)
handoffs: 
  - label: 일관성 분석 (Analyze For Consistency)
    agent: speckit.analyze
    prompt: 프로젝트의 일관성 분석을 실행합니다.
    send: true
  - label: 프로젝트 구현 (Implement Project)
    agent: speckit.implement
    prompt: 단계별로 구현을 시작합니다.
    send: true
---

## User Input (사용자 입력)

```text
$ARGUMENTS
```

진행하기 전에 사용자 입력을 **반드시** 고려하십시오 (비어 있지 않은 경우).

## Outline (개요)

1. **Setup (설정)**: 리포지토리 루트에서 `.specify/scripts/bash/check-prerequisites.sh --json`을 실행하고 FEATURE_DIR 및 AVAILABLE_DOCS 목록을 파싱합니다. 모든 경로는 절대 경로여야 합니다.

2. **Load design documents (설계 문서 로드)**: FEATURE_DIR에서 다음을 읽습니다:
   - **필수**: plan.md (기술 스택, 라이브러리, 구조), spec.md (우선순위가 지정된 User Stories)
   - **선택**: data-model.md (엔티티), contracts/ (API 엔드포인트), research.md (결정 사항), quickstart.md (테스트 시나리오)
   - 참고: 모든 프로젝트가 모든 문서를 가지고 있지는 않습니다. 가용한 문서를 바탕으로 작업을 생성하십시오.

3. **Execute task generation workflow (작업 생성 워크플로우 실행)**:
   - plan.md를 로드하여 기술 스택, 라이브러리, 프로젝트 구조를 추출합니다.
   - spec.md를 로드하여 우선순위(P1, P2, P3 등)와 함께 User Stories를 추출합니다.
   - data-model.md가 존재하는 경우: 엔티티를 추출하고 User Story에 매핑합니다.
   - contracts/가 존재하는 경우: 엔드포인트를 User Story에 매핑합니다.
   - research.md가 존재하는 경우: 설정 작업을 위한 결정 사항을 추출합니다.
   - User Story별로 정리된 작업을 생성합니다 (아래 작업 생성 규칙 참조).
   - User Story 완료 순서를 보여주는 의존성 그래프(Dependency graph)를 생성합니다.
   - User Story별 병렬 실행 예시를 생성합니다.
   - 작업 완결성을 검증합니다 (각 User Story가 필요한 모든 작업을 포함하고 독립적으로 테스트 가능한지 확인).

4. **Generate tasks.md (tasks.md 생성)**: `.specify/templates/tasks-template.md`를 구조로 사용하고 다음을 채웁니다:
   - plan.md에서 올바른 기능 명칭(Feature name)을 가져옵니다.
   - Phase 1: Setup tasks (프로젝트 초기화)
   - Phase 2: Foundational tasks (모든 User Story의 차단형 필수 요건)
   - Phase 3+: User Story별 단계 (spec.md의 우선순위 순서)
   - 각 하위 단계 포함: Story 목표(Goal), 독립적 테스트 기준, 테스트(요청된 경우), 구현 작업
   - Final Phase: Polish & Cross-cutting concerns (마무리 및 공통 개선)
   - 모든 작업은 엄격한 체크리스트 형식을 따라야 합니다 (아래 작업 생성 규칙 참조).
   - 각 작업에 명확한 파일 경로를 포함합니다.
   - Story 완료 순서를 보여주는 의존성 섹션을 포함합니다.
   - Story별 병렬 실행 예시를 포함합니다.
   - 구현 전략 섹션 (MVP 우선, 증분 전달/Incremental delivery)을 포함합니다.

5. **Report (보고)**: 생성된 tasks.md의 경로와 요약을 출력합니다:
   - 전체 작업 수
   - User Story별 작업 수
   - 식별된 병렬 실행 기회 (Parallel opportunities)
   - 각 Story의 독립적 테스트 기준
   - 제안된 MVP 범위 (보통 User Story 1만 포함)
   - 형식 검증: 모든 작업이 체크리스트 형식(체크박스, ID, 라벨, 파일 경로)을 따르는지 확인

작업 생성 컨텍스트: $ARGUMENTS

tasks.md는 즉시 실행 가능해야 합니다. 각 작업은 추가 컨텍스트 없이도 LLM이 완료할 수 있을 정도로 구체적이어야 합니다.

## Task Generation Rules (작업 생성 규칙)

**중요 (CRITICAL)**: 작업은 독립적인 구현과 테스트가 가능하도록 반드시 User Story별로 정리되어야 합니다.

**테스트는 선택 사항 (OPTIONAL)**: 기능 명세서(Feature specification)에서 명시적으로 요청하거나 사용자가 TDD 방식을 요청한 경우에만 테스트 작업을 생성하십시오.

### Checklist Format (체크리스트 형식 - 필수)

모든 작업은 반드시 이 형식을 엄격히 따라야 합니다:

```text
- [ ] [TaskID] [P?] [Story?] 설명 (파일 경로 포함)
```

**형식 구성 요소**:

1. **Checkbox (체크박스)**: 항상 `- [ ]`로 시작 (마크다운 체크박스)
2. **Task ID (작업 ID)**: 실행 순서에 따른 순차적 번호 (T001, T002, T003...)
3. **[P] 마커**: 작업이 병렬화 가능한 경우에만 포함 (서로 다른 파일, 미완료 작업에 대한 의존성 없음)
4. **[Story] 라벨**: User Story 단계의 작업에만 필수
   - 형식: [US1], [US2], [US3] 등 (spec.md의 User Story와 매핑)
   - Setup 단계: Story 라벨 없음
   - Foundational 단계: Story 라벨 없음
   - User Story 단계: 반드시 Story 라벨 포함
   - Polish 단계: Story 라벨 없음
5. **Description (설명)**: 정확한 파일 경로를 포함한 명확한 작업 내용

**예시**:

- ✅ 올바름: `- [ ] T001 구현 계획에 따라 프로젝트 구조 생성`
- ✅ 올바름: `- [ ] T005 [P] src/middleware/auth.py 에 인증 미들웨어 구현`
- ✅ 올바름: `- [ ] T012 [P] [US1] src/models/user.py 에 User 모델 생성`
- ✅ 올바름: `- [ ] T014 [US1] src/services/user_service.py 에 UserService 구현`
- ❌ 잘못됨: `- [ ] User 모델 생성` (ID 및 Story 라벨 누락)
- ❌ 잘못됨: `T001 [US1] 모델 생성` (체크박스 누락)
- ❌ 잘못됨: `- [ ] [US1] User 모델 생성` (작업 ID 누락)
- ❌ 잘못됨: `- [ ] T001 [US1] 모델 생성` (파일 경로 누락)

### Task Organization (작업 구성)

1. **User Stories (spec.md) 기반 - 기본 구성**:
   - 각 User Story(P1, P2, P3...)는 자체 단계를 가집니다.
   - 모든 관련 컴포넌트를 해당 Story에 매핑합니다:
     - 해당 Story에 필요한 Models
     - 해당 Story에 필요한 Services
     - 해당 Story에 필요한 Endpoints/UI
     - 테스트가 요청된 경우: 해당 Story에 특화된 테스트
   - Story 간 의존성을 표시합니다 (대부분의 Story는 독립적이어야 함).

2. **Contracts 기반**:
   - 각 Contract/Endpoint → 해당 서비스가 속한 User Story에 매핑합니다.
   - 테스트가 요청된 경우: 각 Contract → 해당 Story 단계에서 구현 전에 Contract test 작업 [P]를 배치합니다.

3. **Data Model 기반**:
   - 각 Entity를 필요한 User Story에 매핑합니다.
   - Entity가 여러 Story에서 사용되는 경우: 가장 빠른 Story 또는 Setup 단계에 배치합니다.
   - 관계(Relationships) → 적절한 Story 단계의 service layer 작업으로 배치합니다.

4. **Setup/Infrastructure 기반**:
   - 공통 인프라(Shared infrastructure) → Setup 단계 (Phase 1)
   - Foundational/Blocking 작업 → Foundational 단계 (Phase 2)
   - Story별 특정 설정 → 해당 Story 단계 내에 배치

### Phase Structure (단계 구조)

- **Phase 1**: Setup (프로젝트 초기화)
- **Phase 2**: Foundational (차단형 필수 요건 - User Story 시작 전에 반드시 완료해야 함)
- **Phase 3+**: 우선순위 순서에 따른 User Stories (P1, P2, P3...)
  - 각 Story 내: 테스트(요청 시) → Models → Services → Endpoints → Integration
  - 각 단계는 완전하고 독립적으로 테스트 가능한 증분(increment)이어야 합니다.
- **Final Phase**: Polish & Cross-Cutting Concerns (정리 및 공통 개선 사항)
