# Feature Specification: [FEATURE NAME]

**Feature Branch**: `[###-feature-name]`  
**Created**: [DATE]  
**Status**: Draft  
**Input**: User description: "$ARGUMENTS"

## User Scenarios & Testing *(필수)*

<!--
  중요: User stories는 중요도에 따라 우선순위가 매겨진 사용자 여정(user journeys)이어야 합니다.
  각 user story/journey는 독립적으로 테스트 가능해야 합니다.
  즉, 단 하나만 구현하더라도 가치를 창출하는 최소 기능 제품(MVP)이어야 합니다.
  
  가장 중요한 것을 P1으로 하여 각 story에 우선순위(P1, P2, P3 등)를 할당하십시오.
  각 story를 독립적인 기능 단위로 간주하여 다음이 가능하도록 하십시오:
  - 독립적인 개발 (Developed independently)
  - 독립적인 테스트 (Tested independently)
  - 독립적인 배포 (Deployed independently)
  - 사용자에게 독립적인 시연 (Demonstrated to users independently)
-->

### User Story 1 - [간단한 제목] (Priority: P1)

[이 사용자 여정을 일상적인 언어로 설명하십시오]

**Why this priority**: [이 가치를 설명하고 이 우선순위인 이유를 명시하십시오]

**Independent Test**: [이것이 어떻게 독립적으로 테스트될 수 있는지 설명하십시오 - 예: "[특정 작업]을 통해 완전히 테스트될 수 있으며 [특정 가치]를 제공함"]

**Acceptance Scenarios**:

1. **Given** [초기 상태], **When** [작업/행동], **Then** [예상 결과]
2. **Given** [초기 상태], **When** [작업/행동], **Then** [예상 결과]

---

### User Story 2 - [간단한 제목] (Priority: P2)

[이 사용자 여정을 일상적인 언어로 설명하십시오]

**Why this priority**: [이 가치를 설명하고 이 우선순위인 이유를 명시하십시오]

**Independent Test**: [이것이 어떻게 독립적으로 테스트될 수 있는지 설명하십시오]

**Acceptance Scenarios**:

1. **Given** [초기 상태], **When** [작업/행동], **Then** [예상 결과]

---

### User Story 3 - [간단한 제목] (Priority: P3)

[이 사용자 여정을 일상적인 언어로 설명하십시오]

**Why this priority**: [이 가치를 설명하고 이 우선순위인 이유를 명시하십시오]

**Independent Test**: [이것이 어떻게 독립적으로 테스트될 수 있는지 설명하십시오]

**Acceptance Scenarios**:

1. **Given** [초기 상태], **When** [작업/행동], **Then** [예상 결과]

---

[필요에 따라 각 우선순위가 할당된 user stories를 계속 추가하십시오]

### Edge Cases (예외 사례)

<!--
  작업 필요: 이 섹션의 내용은 자리 표시자(placeholders)입니다.
  올바른 예외 사례(edge cases)로 채워 넣으십시오.
-->

- [경계 조건/boundary condition]이 발생하면 어떻게 됩니까?
- 시스템이 [에러 상황/error scenario]을 어떻게 처리합니까?

## Requirements *(필수)*

<!--
  작업 필요: 이 섹션의 내용은 자리 표시자(placeholders)입니다.
  올바른 기능 요구사항(functional requirements)으로 채워 넣으십시오.
-->

### Functional Requirements (기능적 요구사항)

- **FR-001**: 시스템은 반드시 [특정 기능, 예: "사용자가 계정을 생성하도록 허용"]해야 함
- **FR-002**: 시스템은 반드시 [특정 기능, 예: "이메일 주소의 유효성을 검증"]해야 함
- **FR-003**: 사용자는 반드시 [핵심 상호작용, 예: "자신의 비밀번호를 재설정"]할 수 있어야 함
- **FR-004**: 시스템은 반드시 [데이터 요구사항, 예: "사용자 환경설정을 유지"]해야 함
- **FR-005**: 시스템은 반드시 [동작, 예: "모든 보안 이벤트를 기록"]해야 함

*불명확한 요구사항 표시 예시:*

- **FR-006**: 시스템은 [내용 확인 필요: 인증 방식이 명시되지 않음 - 이메일/비밀번호, SSO, OAuth?]를 통해 사용자를 인증(Authenticate)해야 함
- **FR-007**: 시스템은 [내용 확인 필요: 보존 기간이 명시되지 않음] 동안 사용자 데이터를 보존해야 함

### Key Entities *(기능과 관련된 데이터가 있을 경우 포함)*

- **[Entity 1]**: [이것이 무엇을 나타내는지, 구현 세부정보가 없는 핵심 속성]
- **[Entity 2]**: [이것이 무엇을 나타내는지, 다른 엔티티와의 관계]

## Success Criteria *(필수)*

<!--
  작업 필요: 측정 가능한 성공 기준을 정의하십시오.
  이는 기술에 구애받지 않고(technology-agnostic) 측정 가능해야 합니다.
-->

### Measurable Outcomes (측정 가능한 결과)

- **SC-001**: [측정 가능한 지표, 예: "사용자는 2분 이내에 계정 생성을 완료할 수 있음"]
- **SC-002**: [측정 가능한 지표, 예: "시스템은 성능 저하 없이 동시에 1000명의 사용자를 처리함"]
- **SC-003**: [사용자 만족도 지표, 예: "90%의 사용자가 첫 시도에 기본 작업을 성공적으로 완료함"]
- **SC-004**: [비즈니스 지표, 예: "[X]와 관련된 지원 티켓(support tickets)을 50%까지 줄임"]
