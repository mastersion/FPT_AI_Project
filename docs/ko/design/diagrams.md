# 설계 다이어그램 · 현재 프로토타입

> 이 문서는 [영어 원본](../../design/diagrams.md)의 번역본입니다. 내용이 다르면 영어 원본이 기준입니다.

> **저장소 상태 (2026-12-30):** 이 저장소에서는 구현이 시작되지 않았습니다. 아래에 나오는 프로토타입, 지원 동작, 테스트 결과, 실험은 여기에 포함되지 않은 자료를 가리킵니다. 이 저장소만으로는 재현할 수 없으므로, 구현하고 검증하기 전까지는 계획으로 봐야 합니다.

[구성 요소와 결정](SAD.md) · [데이터 계약](api-data.md) · [검토 화면](ui-ux.md)

## 1. 실행 구조와 데이터 흐름

```mermaid
flowchart LR
    U["채용 담당자"]
    subgraph Local["1인용 컴퓨터"]
        UI["React · TypeScript"]
        API["FastAPI · 8123"]
        E["문서 추출과 규칙 매칭"]
        AI["JD·CV 근거 검증"]
        L["Ollama · Qwen3 4B"]
        S["TF-IDF, 선택적 E5"]
        DB[("SQLite")]
        UI -->|"JD, CV, 검토"| API
        API -->|"점수, 근거, 순위"| UI
        API --> E
        API --> AI
        AI <-->|"로컬 JSON 요청과 응답"| L
        API -->|"유사 근거 검색"| S
        API <-->|"버전, 원본, 검토 이력"| DB
    end
    U <-->|"판정 확인과 정정"| UI
```

## 2. 평가 기준 승인과 파일 처리

```mermaid
sequenceDiagram
    actor R as 검토자
    participant UI as 화면
    participant API as FastAPI
    participant AI as 로컬 AI 모듈
    participant DB as SQLite
    R->>UI: 영어 JD 입력
    UI->>API: POST /api/llm/draft
    API->>AI: 기준과 JD 인용 추출
    AI-->>API: rules, engine, discarded
    API-->>UI: 편집 가능한 초안
    R->>UI: 인용과 3:1 가중치 확인
    UI->>API: POST /api/jobs
    API->>DB: 승인한 평가 기준과 정책 저장
    API-->>UI: 직무 ID
    loop 선택한 PDF마다
        UI->>API: POST /api/{job}/{v}/file
        API->>API: 텍스트 추출과 제한 확인
        API->>DB: 쓰기 시작, 현재 버전 확인
        alt 오래된 버전
            API-->>UI: 409, 중단하고 다시 불러오기
        else 추출 실패
            API->>DB: 실패 행과 빈 결과 커밋
            API-->>UI: 접수 번호
        else 텍스트 추출 성공
            API->>AI: 기준과 CV 구절 비교
            alt 모델 성공
                AI-->>API: 인용 검사를 거친 판정
                API->>DB: 원본과 판정 커밋
                API-->>UI: 접수 번호
            else 모델 오류
                API->>DB: 현재 파일 롤백
                API-->>UI: 503, 배치 중단
            end
        end
    end
    UI->>API: 완료 후 GET /api/jobs/{job}
    API->>DB: 현재 버전과 결과 읽기
    API-->>UI: 최신 검토를 반영한 점수와 순위
```

## 3. 기준 하나의 검토 상태

```mermaid
stateDiagram-v2
    state "미검토" as Auto
    state "근거 확인" as Yes
    state "추가 확인" as Hold
    [*] --> Auto : 자동 평가 완료
    Auto --> Yes : 근거 줄 선택
    Auto --> Hold : 추가 확인 표시
    Yes --> Hold : 판정 다시 열기
    Hold --> Yes : 원문 확인
    Yes --> Auto : 자동 판정 복원
    Hold --> Auto : 자동 판정 복원
```

저장할 때마다 이력 항목이 추가됩니다. 일부 기준만 검토한 CV는 **검토 중**입니다. 모든 기준을 검토하면 **검토 완료**입니다. 추출 실패는 이 상태 기계를 거치지 않습니다.

## 4. 논리 데이터 모델

```mermaid
erDiagram
    JOBS ||--|{ VERSIONS : defines
    JOBS ||--o{ CVS : receives
    VERSIONS ||--o| POLICIES : uses
    VERSIONS ||--o{ ASSESSMENTS : evaluates
    CVS ||--o{ ASSESSMENTS : has
    JOBS {
        int id PK
        string company
        string title
        int seq
    }
    VERSIONS {
        int job PK,FK
        int v PK,FK
        string jd
        string rules
    }
    POLICIES {
        int job PK,FK
        int v PK,FK
        string engine
        string example
    }
    CVS {
        int job PK,FK
        int num PK
        string name
        string lines
        blob original
        string error
    }
    ASSESSMENTS {
        int job PK,FK
        int v PK,FK
        int num PK,FK
        string results
    }
```

rules, lines, results 필드는 JSON 문자열을 담습니다. results의 각 항목은 자체 검토 이력을 가집니다. 정책이 없는 옛 평가 기준은 규칙 매칭을 사용합니다.
