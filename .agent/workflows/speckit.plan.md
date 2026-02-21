---
description: 구현 계획 템플릿을 사용하여 구현 계획 워크플로우를 실행하고 설계 산출물을 생성합니다.
handoffs: 
  - label: 작업 생성 (Create Tasks)
    agent: speckit.tasks
    prompt: 계획을 작업(tasks)으로 분할합니다.
    send: true
  - label: 체크리스트 생성 (Create Checklist)
    agent: speckit.checklist
    prompt: 다음 도메인에 대한 체크리스트를 생성합니다...
---

## User Input (사용자 입력)

```text
$ARGUMENTS
```

진행하기 전에 사용자 입력을 **반드시** 고려하십시오 (비어 있지 않은 경우).

## Outline (개요)

1. **Setup (설정)**: 리포지토리 루트에서 `.specify/scripts/bash/setup-plan.sh --json`을 실행하고 FEATURE_SPEC, IMPL_PLAN, SPECS_DIR, BRANCH에 대한 JSON을 파싱합니다. 모든 경로는 절대 경로여야 합니다.

2. **Load context (컨텍스트 로드)**: FEATURE_SPEC 및 `.specify/memory/constitution.md`를 읽습니다. (이미 복사된) IMPL_PLAN 템플릿을 로드합니다.

3. **Execute plan workflow (계획 워크플로우 실행)**: IMPL_PLAN 템플릿의 구조에 따라 다음을 수행합니다:
   - Technical Context를 채웁니다 (알 수 없는 부분은 "NEEDS CLARIFICATION"으로 표시).
   - constitution을 바탕으로 Constitution Check 섹션을 채웁니다.
   - 게이트(Gates)를 평가합니다 (정당화되지 않은 위반 사항이 있으면 ERROR 발생).
   - Phase 0: research.md를 생성합니다 (모든 NEEDS CLARIFICATION 해결).
   - Phase 1: data-model.md, contracts/, quickstart.md를 생성합니다.
   - Phase 1: 에이전트 스크립트를 실행하여 에이전트 컨텍스트를 업데이트합니다.
   - 설계 후 Constitution Check를 재평가합니다.

4. **Stop and report (중단 및 보고)**: Phase 2 계획 수립 후 명령이 종료됩니다. 브랜치명, IMPL_PLAN 경로 및 생성된 산출물을 보고합니다.

## Phases (단계)

### Phase 0: Outline & Research (개요 및 리서치)

1. 위의 Technical Context에서 **알 수 없는 사항(unknowns)을 추출**합니다:
   - 각 NEEDS CLARIFICATION → 리서치 작업(research task)
   - 각 의존성(dependency) → 모범 사례 작업(best practices task)
   - 각 통합(integration) → 패턴 작업(patterns task)

2. **리서치 작업을 생성하고 할당**합니다:

   ```text
   Technical Context의 각 알 수 없는 사항에 대해:
     작업: "{feature context}에 대한 {unknown} 리서치"
   각 기술 선택에 대해:
     작업: "{domain}에서의 {tech} 모범 사례 찾기"
   ```

3. 다음 형식을 사용하여 **발견된 내용을 `research.md`에 통합**합니다:
   - Decision (결정 사항): [선택된 것]
   - Rationale (근거): [선택 이유]
   - Alternatives considered (고려된 대안): [그 외 검토된 것]

**출력물**: 모든 NEEDS CLARIFICATION이 해결된 research.md

### Phase 1: Design & Contracts (설계 및 계약)

**사전 조건:** `research.md` 완료

1. **기능 명세서에서 엔티티 추출** → `data-model.md`:
   - 엔티티 명칭, 필드, 관계
   - 요구사항 기반의 유효성 검사 규칙
   - 해당하는 경우 상태 전이(State transitions)

2. **기능적 요구사항으로부터 API contracts 생성**:
   - 각 사용자 작업 → 엔드포인트
   - 표준 REST/GraphQL 패턴 사용
   - OpenAPI/GraphQL schema를 `/contracts/`로 출력

3. **에이전트 컨텍스트 업데이트**:
   - `.specify/scripts/bash/update-agent-context.sh agy` 실행
   - 스크립트가 사용 중인 AI 에이전트를 감지함
   - 적절한 에이전트 전용 컨텍스트 파일을 업데이트함
   - 현재 계획에서 새로 추가된 기술만 추가함
   - 마커(markers) 사이의 수동 추가 사항을 보존함

**출력물**: data-model.md, /contracts/*, quickstart.md, 에이전트 전용 파일

## 주요 규칙

- 절대 경로를 사용하십시오.
- 게이트 실패나 해결되지 않은 명확화 사항이 있는 경우 ERROR를 발생시키십시오.
