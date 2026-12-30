# 소프트웨어 설계 기술서 (blueprint) · CV 심사 지원

> 이 문서는 [영어 원본](../../design/blueprint.md)의 번역본입니다. 내용이 다르면 영어 원본이 기준입니다.

> **상태:** 초안 0.1, 계획 설계. 이 저장소에는 코드가 없습니다. BRD, SRS, SAD 승인 전에 작성했으므로 CP2 이후 다시 확인해야 합니다.

## 문서 관리

| 항목 | 값 |
|---|---|
| 시스템 | AI 채용 서류 심사 도우미 (FPT TEAM 3) |
| 버전과 날짜 | 0.1 · 2026-12-30 |
| 소유자 / 승인자 | TBD (CP3에서 YONGWOOK이 지정) |
| 프롬프트 기준 | `design/bluePrint_design_prompt.md` v2.0, AI 도우미와 함께 작성 |
| 입력 | [SRS](../SRS.md), [SAD](SAD.md), [다이어그램](diagrams.md), [API와 데이터](api-data.md) |

## 1. 맥락과 대상

채용 담당자 한 명이 직무의 모든 CV에 승인된 같은 기준을 적용하고, 부여한 점수를 지원자의 표현까지 추적하도록 돕습니다. 누구를 채용할지는 시스템이 결정하지 않습니다(NFR4).

```mermaid
flowchart LR
    R["채용 담당자"] <--> S["심사 애플리케이션"]
    S <--> O["Ollama (로컬 모델)"]
    S <--> D[("SQLite 파일")]
```

| 경계 | 설명 |
|---|---|
| 외부 시스템 | `127.0.0.1:11434`의 Ollama. 외부 추론 API 없음(NFR1) |
| 사용자 | 채용 담당자 (1인) |
| 외부 인터페이스 | 브라우저와 서버 간 HTTP JSON, 파일 업로드 |
| 신뢰 경계 | 컴퓨터 한 대. 인증 없음. CV 텍스트는 신뢰할 수 없는 입력이며 모델을 겨냥한 지시문이 들어 있을 수 있음 |
| 환경 | 브라우저, `127.0.0.1:8123`의 FastAPI, Python 3.12 |

| 종류 | 가정 또는 제약 |
|---|---|
| 기술 | React와 TypeScript, FastAPI, SQLite, `qwen3:4b`를 쓰는 Ollama (SAD §1, 다이어그램 §1) |
| 데이터 | 공개 또는 팀이 만든 영어 샘플 CV만 (NFR2, NFR3) |
| 제한 | PDF당 10 MB, 50쪽, 1,500줄, 60,000자 (API §2) |
| 가정 | 데모는 한 번에 배치 하나를 처리 (SAD D4) |

## 2. 이해관계자와 관심사

| ID | 이해관계자 | 관심사 | 우선순위 | 인수 기준 | 뷰 |
|---|---|---|---|---|---|
| C1 | 담당자 | 모든 점수를 CV 텍스트까지 추적 | 높음 | 인정 기준마다 원문 줄이 있음 (BR4, FR7) | 3.2, 3.8 |
| C2 | 담당자 | 점수와 동점이 재현 가능 | 높음 | 수동 재계산과 일치 (BR3, FR5, FR8) | 3.8 |
| C3 | 담당자 | 장애가 기록을 잃거나 손상시키지 않음 | 높음 | 모델 오류 시 해당 파일의 부분 결과가 남지 않음 (EX3) | 3.4, 3.7 |
| C4 | 개발자 | 모델 없이 점수 계산을 테스트 | 중간 | Ollama를 끈 상태에서 점수·규칙 매칭 실행 | 3.1, 3.3 |
| C5 | 평가자 | 두 방식을 비교 | 중간 | 규칙과 AI에 같은 평가 기준과 파일 (NFR5) | 3.2, 3.6 |
| C6 | 운영자 | 컴퓨터 한 대에서 오프라인 실행 | 중간 | 외부 네트워크 차단 상태로 T7 통과 (NFR1) | 3.3, 4 |

### 품질 시나리오

| 속성 | 시나리오와 측정 |
|---|---|
| 무결성 | 업로드 중 모델이 실패하면 그 파일에 대해 0행이 기록됩니다. |
| 정확성 | 저장된 모든 버전에서 재계산한 점수와 순위가 표시 값과 100% 일치합니다. |
| 테스트 용이성 | 점수 계산 단위 테스트는 모델 프로세스와 네트워크 없이 실행됩니다. |
| 성능 | CV당 처리 시간: 목표 TBD (QUAN, CP2) |

### UX 시나리오와 제약

| 속성 | 시나리오 | 검증 |
|---|---|---|
| 접근성 | 키보드만으로 행을 열고 검토를 저장 | 수동 테스트 (UI §5) |
| 피드백 | 업로드 중 처리 수와 전체 수 표시 | 수동 테스트 (UI §2) |
| 오류 복구 | 버전 충돌이나 메모 누락 시 다음 행동을 알리고 입력 유지 | 수동 테스트 (UI §5) |

색상, 글꼴, 대비, 화면 크기는 아직 정의하지 않았습니다(OQ-005).

## 3. 설계 뷰

### 3.1 구성

| 요소 | 상위 | 책임 | 의존 | 실현 요구사항 |
|---|---|---|---|---|
| `frontend/src/main.tsx` (App, Applicant) | 프런트엔드 | 직무·버전 선택, 표, 필터 | `panels.tsx`, `types.ts` | FR6, FR8 |
| `frontend/src/panels.tsx` (Editor, UploadPanel, Detail, ReviewForm) | 프런트엔드 | 평가 기준 편집, 업로드, 근거 검토 | `types.ts`, API | FR1–FR3, FR7, EX2 |
| `frontend/src/types.ts` | 프런트엔드 | API 데이터 타입 | 없음 | 모든 UI 요구사항 |
| `backend/app.py` | 백엔드 | 라우트, 검증, 트랜잭션, 점수와 순위 | `engine.py`, `local_ai.py`, SQLite | FR3, FR5, FR8, EX1–EX3 |
| `backend/engine.py` | 백엔드 | 텍스트 추출, 규칙 매칭, 근거 검색 | PyMuPDF, python-docx, scikit-learn | FR3, FR7, NFR5 |
| `backend/local_ai.py` | 백엔드 | 평가 기준 초안, 평가, 인용 검사, 모델 식별자 | httpx, Ollama | FR2, FR4, NFR1 |
| `validation/` | 도구 | 방식 비교 | `engine.py`, `local_ai.py` | NFR5 |

2단계 챗봇(FR9)은 여기서 설계하지 않습니다.

### 3.2 논리

| 타입 | 필드 |
|---|---|
| `Job` | id, company, title, seq |
| `Version` | job, v, jd, rules[], engine, example |
| `Rule` | term, quote, required, weight, months, aliases |
| `CV` | job, num, name, lines[], original, error |
| `Line` | text, place |
| `Finding` | auto, reason, index, excerpt?, method, retrieved, history[] |
| `Review` | status, note, index, time (UTC) |

관계는 [다이어그램 §4](diagrams.md)에 있습니다. 위치 *i*의 `Finding`은 같은 버전의 위치 *i* `Rule`에 속합니다.

### 3.3 의존

```mermaid
flowchart TD
    FE["frontend"] -->|HTTP| APP["app.py"]
    APP --> ENG["engine.py"]
    APP --> AI["local_ai.py"]
    APP --> DB[("SQLite")]
    AI --> OL["Ollama"]
```

규칙: `engine.py`와 `local_ai.py`는 DB에 접근하지 않습니다. `local_ai.py`만 Ollama를 호출합니다. 프런트엔드는 점수나 순위를 계산하지 않습니다.

### 3.4 상호작용

주요 순서도는 [다이어그램 §2](diagrams.md)에 있습니다. 이 blueprint는 추론이 쓰기 잠금을 잡지 않도록 파일 처리의 변경 하나를 제안합니다(audit DA-005, OQ-001).

```mermaid
sequenceDiagram
    participant API as app.py
    participant AI as local_ai.py
    participant DB as SQLite
    API->>API: 텍스트 추출과 제한 확인
    API->>DB: 현재 버전과 규칙 읽기
    API->>AI: 줄을 규칙에 대해 평가
    alt 모델 오류
        API-->>API: 503 반환, 아무것도 쓰지 않음
    else 판정 준비 완료
        API->>DB: BEGIN IMMEDIATE
        API->>DB: 현재 버전 다시 읽기
        alt 버전이 바뀜
            API->>DB: ROLLBACK 후 409 반환
        else 같은 버전
            API->>DB: CV와 판정 저장, COMMIT
        end
    end
```

새 버전 생성은 모든 CV를 재평가하며 같은 방식을 따릅니다. 먼저 평가한 뒤, 하나의 트랜잭션에서 버전과 CV 목록이 그대로인지 확인하고 모든 결과를 씁니다. 바뀌었으면 409를 반환합니다.

### 3.5 정보

| 테이블 | 키 | 제약 (제안) |
|---|---|---|
| jobs | id | company와 title NOT NULL |
| versions | job, v | jobs FK; jd와 rules NOT NULL |
| policies | job, v | versions FK; engine NOT NULL, 빈 값은 규칙 매칭 |
| cvs | job, num | jobs FK; lines NOT NULL |
| assessments | job, v, num | versions와 cvs FK; results NOT NULL |

`rules`, `lines`, `results`는 JSON 문자열입니다. 외래 키는 SQLite 연결마다 켜야 합니다(`PRAGMA foreign_keys = ON`).

### 3.6 인터페이스

외부 HTTP 계약은 [API와 데이터](api-data.md)에 있습니다. 제안하는 내부 시그니처:

| 모듈 | 함수 | 반환 |
|---|---|---|
| engine | `extract(filename, data) -> list[Line]` | 줄 목록, 또는 추출 오류 발생 |
| engine | `draft(jd) -> list[Rule]` | 규칙 기반 평가 기준 초안 |
| engine | `match(rules, lines) -> list[Finding]` | 규칙당 판정 하나 |
| engine | `similar(rule, lines) -> list[int]` | 줄 인덱스 최대 3개 |
| local_ai | `identify() -> str` | 모델 이름, 다이제스트, 로직 개정 |
| local_ai | `draft(jd) -> (rules, engine, discarded)` | 검증된 초안 |
| local_ai | `assess(rules, lines) -> list[Finding]` | 규칙당 판정 하나, 또는 모델 오류 |
| app | `score(rules, findings) -> (points, score, ok[])` | 순수 함수 |
| app | `rank(rows) -> rows` | 순수 함수 |

`match`와 `assess`는 같은 타입을 반환해 두 방식을 비교할 수 있게 합니다(C5).

### 3.7 상태

기준 상태는 [다이어그램 §3](diagrams.md)에 있습니다. CV 상태는 저장하지 않고 도출합니다.

| 조건 | CV 상태 |
|---|---|
| 추출 오류 | 실패 |
| 검토한 기준 없음 | 미검토 |
| 일부 기준 검토 | 검토 중 |
| 모든 기준 검토 | 검토 완료 |

최신 버전만 쓰기를 받습니다(EX1).

### 3.8 알고리즘

**유효 판정.** 최신 검토가 근거 확인이면 인정하고, 추가 확인이면 인정하지 않습니다. 그 외에는 자동 판정을 따릅니다.

**점수.** `points`는 인정 기준의 가중치 합입니다. `score = round(100 * points / total_weight, 1)`. 기본 가중치는 필수 3, 우대 1입니다(FR5, OQ-002).

**순위.** 한 버전 안에서 `rank = 1 + 점수가 더 높은 CV 수`. 동점은 접수 번호순으로 나열합니다. 실패한 CV는 점수와 순위가 없습니다.

**자동 점수 (AI).**
1. 개인 특성이나 삽입 지시문 패턴에 해당하는 줄을 제거합니다.
2. 텍스트가 약 7,500자를 넘으면 TF-IDF로 구절을 고릅니다.
3. 요청당 최대 6개 기준을 보냅니다.
4. 모델이 뒷받침을 보고하고, 인용이 지원자 구절 하나와 일치하며, 해당하는 부정·기간·언어 수준 검사를 모두 통과할 때만 인정합니다.
5. 그 외에는 점수를 주지 않고 사유를 기록합니다.

## 4. 자원, 결정, 가정

| 요소 | 자원 |
|---|---|
| 모델 | `qwen3:4b`, 다운로드 2.5 GB. 실행 메모리: TBD (GOHO, CP3) |
| 제한 시간 | 모델 요청 180초, DB 잠금 60초 |

한 버전 안에서 비교하고, 방식과 가중치를 분리하고, 검색과 점수를 분리하고, 파일 단위로 커밋하는 이유는 SAD §3(D1–D4)에 있습니다. 검토 후 버린 대안은 기록되지 않았습니다(OQ-004).

## 5. 추적성

| 요구사항 | 설계 요소 | 테스트 |
|---|---|---|
| FR1, FR2 | Editor, `local_ai.draft`, `engine.draft` | T1 |
| FR3 | UploadPanel, `engine.extract` | T2 |
| FR4, FR7 | `local_ai.assess`, ReviewForm, Line | T3 |
| FR5, FR6, FR8 | `score`, `rank`, App | T4 |
| EX2, NFR4 | ReviewForm, Review | T5 |
| EX1, EX3 | `app.py` 트랜잭션 | T6, T7 |
| NFR1, NFR3 | 로컬 배포 | T7 |
| NFR2 | `extract`, 인용 검사 | T1, T2 |
| NFR5 | `match`, `assess`, `validation/` | T8 |
| FR9 | 설계 전 (2단계) | T9 |

## 6. 미결 질문

기한은 체크포인트를 따르며, 체크포인트의 날짜는 아직 정해지지 않았습니다.

| ID | 질문 | 담당 | 기한 |
|---|---|---|---|
| OQ-001 | 트랜잭션 밖 추론을 채택하고 SAD D4와 다이어그램 §2를 고칠 것인가? | SION | CP3 |
| OQ-002 | 3:1을 유일한 기본값으로 확정하고 SAD D2와 UI §1을 고칠 것인가? | QUAN | CP2 |
| OQ-003 | API의 한국어 상태 문자열을 `unreviewed`, `verified`, `follow_up`으로 바꿀 것인가? | SION | CP3 |
| OQ-004 | 모델, DB, 프레임워크에서 어떤 대안을 검토했는가? | GOHO, SION | CP3 |
| OQ-005 | 시각 디자인, 대비, 지원 화면 크기를 정의해야 함 | QUAN, shin | CP3 |
| OQ-006 | 어떤 코딩 규칙을 적용하는가? 승인된 것이 없음 | YONGWOOK | CP3 |

## 7. 자체 점검

작성을 도운 AI가 `BluePrint_Design_IEEE_1016_2009_Checklist`로 채점했습니다. 독립 검토가 아닙니다.

| 결과 | 항목 |
|---|---|
| Pass (13) | 설계 대상 범위(§1), 맥락 뷰(§1), 이해관계자(§2), 구성(3.1), 논리(3.2), 의존(3.3), 상호작용(3.4), 정보(3.5), 상태(3.7), 알고리즘(3.8), 요소 속성(3.1), 가정과 제약(§1), 추적성(§5) |
| Partial (5) | 설계 관심사(성능 목표 TBD, QUAN, CP2), 인터페이스(기계 판독 계약 없음, SION, CP3), 자원 할당(메모리 TBD, GOHO, CP3), 결정 문서화(SAD에 있음, SION, CP3), 완전성(FR9와 시각 디자인 미정, QUAN, CP3) |
| Fail (1) | 검토한 대안(OQ-004) |
