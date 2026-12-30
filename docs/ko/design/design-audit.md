# 요구사항·설계 점검 · DA-FPT3-01

> 이 문서는 [영어 원본](../../design/design-audit.md)의 번역본입니다. 내용이 다르면 영어 원본이 기준입니다. 점검은 blueprint 작성 전에 한 것입니다.

2026-12-30 · 팀 검토용 초안 · **Gate 결과: FAIL (통과 불가)**

| 항목 | 값 |
|---|---|
| 점검 대상 | 커밋 `7f5b368`의 `docs/` |
| Checklist | `6996dae` 시점의 [minhtrantrong/SDLC-Prompt-Checklist](https://github.com/minhtrantrong/SDLC-Prompt-Checklist). `design/Design_Audit_Prompt.md` v2.0의 방법을 응용 |
| 점검자 | Claude (AI 도우미). 팀원의 확인이 필요합니다. |
| 하지 않은 것 | 저장소에 소프트웨어가 없어 실행한 것은 없습니다. 활동 다이어그램 checklist는 적용하지 않았습니다(flowchart는 데이터 흐름 뷰). |

요구사항 연결(BR → FR → 설계 → 테스트)은 대체로 갖춰져 있습니다. blueprint가 없고, 요구사항이 미승인이며, 만들지 않은 소프트웨어를 구현된 것처럼 설명해서 통과하지 못합니다.

## 1. 지적 사항

담당자는 BRD §2의 역할을 보고 제안한 것입니다. 기한은 팀 회의 전까지 TBD입니다.

| ID | 심각도 | 지적 | 권고 | 담당(제안) |
|---|---|---|---|---|
| DA-001 | Critical | `blueprint.md`가 없습니다. 필수 설계 입력입니다. | SAD와 다이어그램으로 작성합니다. | TBD |
| DA-002 | Critical | BRD와 SRS가 승인되지 않았습니다(`checkpoint.md` 승인 기록). | CP1, CP2 검토를 진행합니다. | YONGWOOK |
| DA-003 | High | SRS, SAD, API, 다이어그램이 "Supported", "Current implementation"이라고 써서 저장소 상태 안내문과 모순됩니다. | 계획된 동작으로 고쳐 씁니다. | QUAN |
| DA-004 | High | 가중치 충돌: FR5는 3:1, SRS FR5 비고·SAD D2·UI §1은 기본값 2:1입니다. | 기본값 하나를 정해 모두에 적용합니다. | QUAN |
| DA-005 | High | SAD D4는 모델 추론을 쓰기 트랜잭션 안에서 실행합니다. 모델 제한 시간(180초)이 잠금 제한 시간(60초)보다 길어 다른 쓰기가 실패할 수 있습니다. | 추론을 먼저 하고, 짧은 트랜잭션에서 버전 확인 후 저장합니다. | SION |
| DA-006 | Medium | 없는 파일(`backend/`, `frontend/`, `tests/`, `validation/`, `fulljd-report.md`, `fulljd-results.json`)로 가는 링크가 있습니다. SAD는 README에 없는 실행 방법도 가리킵니다. | 링크를 제거하거나 자료를 추가합니다. | QUAN |
| DA-007 | Medium | 영어 프로젝트인데 API 상태 값이 한국어 문자열입니다. | `unreviewed` 같은 영어 코드를 씁니다. | SION |
| DA-008 | Medium | US5(AI와 사람 판단 비교)에 대한 화면이나 오프라인 절차가 UI 설계에 없습니다. | 앱 밖에서 한다고 명시하거나 화면을 추가합니다. | QUAN |
| DA-009 | Medium | 측정 가능한 성능 목표(CV당 시간, 응답 시간)가 없습니다. | CP2에서 목표를 정합니다. | QUAN |
| DA-010 | Medium | 모델·DB·프레임워크의 버린 대안 기록과 하드웨어 요구 사양이 없습니다. | 짧은 결정 기록과 최소 RAM·디스크를 추가합니다. | GOHO, SION |
| DA-011 | Medium | 유스케이스·클래스·컴포넌트·배포 다이어그램이 없습니다. `openapi.yaml`, `data/model.md`, `.drawio` 원본도 없습니다(Markdown과 Mermaid 사용). | 현재 형식을 인정하는지 검토자에게 묻고, 빠진 뷰를 추가합니다. | TBD |
| DA-012 | Low | 이전 프로토타입에서 이어진 내용(옛 평가 기준, 한국어 물류 데모)은 이 저장소에 근거가 없습니다. | 삭제합니다. | QUAN |

## 2. 점수

| 산출물 | Checklist | Pass | Partial | Fail | N/A | 항목 수 |
|---|---|---:|---:|---:|---:|---:|
| BRD | BRD_IEEE_29148 | 4 | 10 | 5 | 1 | 20 |
| SRS | PRD_IEEE_29148 | 3 | 11 | 4 | 2 | 20 |
| SAD | SAD_IEEE_1016 | 7 | 7 | 2 | 0 | 16 |
| API | API_Design_IEEE-1016-2009 | 4 | 3 | 6 | 8 | 21 |
| UI/UX | UI_UX_Design_IEEE-1016-2009 | 5 | 5 | 8 | 4 | 22 |
| 데이터 모델 | Database_Design | 2 | 8 | 6 | 9 | 25 |
| 시퀀스 다이어그램 | Sequence_Diagram_UML2.0 | 12 | 1 | 2 | 7 | 22 |
| Blueprint | BluePrint_Design | 채점 안 함: 문서 없음 | | | | |

N/A 사유: 데모는 1인용 로컬 애플리케이션이므로 확장, 복제, 인증, 요청 제한 등의 항목은 해당하지 않습니다. 팀의 확인이 필요합니다.

## 3. 항목별 결과

항목 이름은 각 checklist의 영어 이름을 그대로 썼습니다.

### BRD
- **Pass:** Business purpose (§1); Scope (§4); To-be workflow (§2); Operational scenario (§1, §2)
- **Partial:** Objectives and metrics (§5, 목표 미정); Stakeholders (§2, 후원자·지원자 없음); User personas (§2); Constraints (§4, 시간·예산 없음); As-is workflow (§1, 문제만 있음); Singularity (§3, "shall" 문장 아님); Implementation-free (§4에 로컬 AI 명시); Rationale (§3, ID만 있고 근거 없음); Feasibility (만든 것 없음); Security policy (BR5만)
- **Fail:** Vision statement; Compliance and privacy; Assumptions; Dependencies; Risks
- **N/A:** Business continuity

### SRS
- **Pass:** Business context (BRD 연결); Verifiable (T1–T9); Traceable and numbered
- **Partial:** Purpose and scope (범위 절 없음); User characteristics (§1); Operating environment (NFR1만); Singular (FR3, FR6이 여러 동작 결합); Implementation-free (§5에 Python); Security (§6, 범위 밖); Reliability (EX3, 복구 목표 없음); UI (FR에 분산); Software interfaces (§6, Ollama 없음); Design constraints (NFR1–NFR3); Unambiguous ("some numeric limits")
- **Fail:** Performance; Communication interfaces; Dependencies; Consistent (DA-004)
- **N/A:** Scalability; Hardware interfaces

### SAD
- **Pass:** Scope and boundary (§1); Context view (§1, 다이어그램 §1); Composition (§2); Interaction (다이어그램 §2); State (다이어그램 §3); Information (다이어그램 §4, API §4); Physical mapping (§1)
- **Partial:** Drivers (NFR을 동인으로 명시 안 함); Constraints (§1); Logical view (데이터 개체만); Dependency (다이어그램 §1); Interface (Ollama 계약 없음); Decisions (D1–D4, 기술 스택 선택 없음); Traceability (일부 결정이 요구사항과 연결 안 됨)
- **Fail:** Resource view; Rejected alternatives

### API
- **Pass:** Protocol; Statelessness; Status codes (§5); Input validation (§2)
- **Partial:** Resource naming (`/draft`, `/llm/draft`); JSON standards (한국어 값); Error envelope (§5, 문자열 또는 구조체)
- **Fail:** Idempotency (§5); Pluralization (`/jobs`와 `/{job}`); Nesting depth; Pagination; Versioning; Machine-readable documentation
- **N/A:** Filtering and sorting; Partial updates; Correlation IDs; Deprecation; Authentication; Authorization; Rate limiting; HATEOAS

### UI/UX
- **Pass:** Task flows (§1–§4); Keyboard navigation (§5); Error prevention (§5); System status (§2); Empty states (§5)
- **Partial:** Personas; Information architecture; Breakpoints (좁은 화면만); Visual hierarchy; State documentation (화면 상태만, 컴포넌트 상태 없음)
- **Fail:** Grid; Design system; Color; Typography; Iconography; Contrast; Micro-interactions; 개발자용 상세 사양
- **N/A:** Touch targets; Chart clarity; Data density; Asset export

### 데이터 모델
- **Pass:** ER modeling; Primary keys (다이어그램 §4)
- **Partial:** Consistency (D4); Normalization, Denormalization (JSON 열, 전략 없음); Constraints (CHECK, UNIQUE, NOT NULL 없음); Data types; Semi-structured data; Primary indexes (DDL 없음); Audit logging (검토 이력만)
- **Fail:** Workload; Data volume; Read/write ratio; Latency; Foreign key indexes; Backup and recovery
- **N/A:** Vector data; Time series; Specialized indexes; Covering indexes; Partitioning; Sharding; Replication; RBAC; Encryption (가상 데이터만)

### 시퀀스 다이어그램
- **Pass:** Name; Time axis; Lifelines; Actor distinction; 동기·반환·자기 메시지; Frames; alt; loop; 끊긴 메시지 없음; Readability
- **Partial:** Message signatures
- **Fail:** `object : Class` 명명; Activation boxes
- **N/A:** 비동기; 생성·소멸; 중첩 활성화; opt; par; ref; State invariants

## 4. 다시 gate를 통과하기 위한 조건

1. DA-001과 DA-002를 해결합니다.
2. DA-003, DA-004, DA-005를 해결하거나 담당자와 기한을 기록합니다.
3. 바뀐 산출물을 다시 채점하고 새 커밋을 기록합니다.
