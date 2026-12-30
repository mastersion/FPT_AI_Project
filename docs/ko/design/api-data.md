# API와 데이터 명세 · 현재 구현

> 이 문서는 [영어 원본](../../design/api-data.md)의 번역본입니다. 내용이 다르면 영어 원본이 기준입니다.

> **저장소 상태 (2026-12-30):** 이 저장소에서는 구현이 시작되지 않았습니다. 아래에 나오는 프로토타입, 지원 동작, 테스트 결과, 실험은 여기에 포함되지 않은 자료를 가리킵니다. 이 저장소만으로는 재현할 수 없으므로, 구현하고 검증하기 전까지는 계획으로 봐야 합니다.

[FastAPI 구현](../../../backend/app.py) · [프런트엔드 타입](../../../frontend/src/types.ts) · [개체 관계도](diagrams.md)

## 1. 요청과 응답

기본 URL은 `http://127.0.0.1:8123/api`이며 아래 경로를 뒤에 붙입니다. 파일 업로드를 제외한 요청 본문은 JSON입니다. 표의 성공 응답은 HTTP 200입니다.

| 메서드와 경로 | 입력 | 응답과 부수 효과 |
|---|---|---|
| GET /library | 없음 | 예시, engine, 모델을 반환합니다. 모델을 찾지 못하면 engine이 빕니다. |
| POST /draft | jd | 규칙 엔진의 초안 규칙 배열을 반환합니다. |
| POST /llm/draft | jd | rules, engine, discarded(검증에서 제거한 기준 수)를 반환합니다. |
| POST /jobs | Job | 정수 직무 ID를 반환합니다. 새 직무는 v1입니다. 기존 id와 현재 버전이면 다음 버전을 만들고 모든 CV를 재평가합니다. |
| GET /jobs/{job}?version=0 | version 생략 또는 0은 최신 | jobs, id, current, version, jd, rules, engine, example, rows를 반환합니다. |
| POST /{job}/{v}/file | multipart 필드 file 하나 | 추출에 실패해도 정수 접수 번호를 반환합니다. 해당 행의 error를 확인하세요. |
| POST /{job}/{v}/text | name 1–100자, text 1–20,000자 | 직접 텍스트 입력의 접수 번호를 반환합니다. |
| GET /{job}/original/{num} | 원본이 저장된 접수 | 원본 파일을 첨부로 반환하거나 HTTP 404를 반환합니다. |
| GET /{job}/{v}/cv/{num}/{pos} | 기준 위치 | 검색 방식과 후보 인덱스 최대 3개를 반환합니다. |
| POST /{job}/{v}/cv/{num}/{pos} | Review | 검토를 추가하고 null을 반환합니다. 갱신된 점수는 직무를 다시 불러와 확인합니다. |
| DELETE /{job}/{v}/cv/{num} | 현재 버전 | null을 반환합니다. 모든 버전에서 CV와 평가를 삭제합니다. |

`job`은 직무, `v`는 1부터 시작하는 버전, `num`은 직무 안의 접수 번호입니다. `pos`는 0부터 시작하는 기준 위치입니다. 검토의 `index`는 추출된 줄 배열에서의 0부터 시작하는 위치입니다. 원문 쪽과 줄은 `lines[index].place`로 표시합니다.

## 2. 검증 규칙

- **Job.** company와 title은 1–120자입니다. JD는 1–12,000자, rules는 1–30개여야 합니다. 새 직무는 id 0, version 0이 기본값입니다. engine 식별자는 160자까지입니다. 규칙 매칭이면 빈 문자열을, AI 초안이면 받은 engine 식별자를 그대로 보냅니다. example을 지정하면 company, title, JD가 해당 샘플과 일치해야 합니다. include_samples는 새 샘플 직무에서만 true로 설정할 수 있습니다.
- **Rule.** term은 1–120자, quote는 1–1,000자, aliases는 400자까지입니다. required는 불리언입니다. weight는 1–100 정수, months는 0–1,200 정수이며 0은 최소 기간 없음입니다. term은 대소문자를 무시하고 고유해야 합니다. 각 인용은 JD에 있어야 합니다. 개인 특성 패턴에 해당하는 기준은 서버가 거부합니다.
- **PDF.** 10,000,000바이트, 50쪽, 비어 있지 않은 추출 줄 1,500개, 그 줄의 총 60,000자가 한도입니다. 암호화 파일과 빈 파일은 추출에 실패합니다. 추가 경로인 DOCX는 압축 해제 크기를 32,000,000바이트로 제한합니다.
- **Review.** 아래 전송 값으로 미검토, 근거 확인, 추가 확인 중 하나를 고릅니다. note 필드는 필수이며 500자까지입니다. index는 null 또는 유효한 원문 위치입니다. 근거 확인에는 줄이 필요합니다. 근거 확인·추가 확인을 고르면서 자동 판정이나 근거 위치를 바꾸면, 서버는 빈 메모를 거부합니다.

### 상태 값

영어 화면은 상태 문자열을 번역합니다. API는 한국어 문자열을 사용하며, 여기서는 JSON 유니코드 이스케이프로 표기합니다. JSON 파서가 자동으로 해석합니다. 마지막 세 행은 CV 단위 응답에만 쓰입니다.

| 의미 | JSON 문자열 | 사용처 |
|---|---|---|
| 미검토 | `"\ubbf8\uac80\ud1a0"` | 기준 또는 CV |
| 근거 확인 | `"\uadfc\uac70 \ud655\uc778"` | 기준 |
| 추가 확인 | `"\ucd94\uac00 \ud655\uc778"` | 기준 |
| 검토 중 | `"\uac80\ud1a0 \uc911"` | CV |
| 검토 완료 | `"\uac80\ud1a0 \uc644\ub8cc"` | CV |
| 실패 | `"\uc2e4\ud328"` | CV |

## 3. 재현 가능한 요청

[검증 예시](../verification.md)의 수동 평가 기준을 승인하려면 `POST /api/jobs`에 이 본문을 보냅니다. engine을 생략하면 규칙 매칭입니다.

```json
{
  "company": "Demo",
  "title": "Web Developer",
  "jd": "Required: Django, HTML. Preferred: Python.",
  "rules": [
    {"term":"Django","quote":"Django","required":true,"weight":3,"months":0,"aliases":""},
    {"term":"HTML","quote":"HTML","required":true,"weight":3,"months":0,"aliases":""},
    {"term":"Python","quote":"Python","required":false,"weight":1,"months":0,"aliases":""}
  ]
}
```

반환된 직무 ID로 A~E 파일을 순서대로 올립니다. B의 첫 번째 기준을 **추가 확인**으로 표시하려면 `POST /api/{job}/1/cv/2/0`에 이 본문을 보냅니다.

```json
{"status":"\ucd94\uac00 \ud655\uc778","index":0,"note":"Verify project context"}
```

갱신 후 `GET /api/jobs/{job}`은 B에 대해 다음 필드를 반환해야 합니다. CV는 **검토 중**이 됩니다.

```json
{"num":2,"name":"B.pdf","points":1,"score":14.3,"rank":4,"status":"\uac80\ud1a0 \uc911"}
```

## 4. 저장과 일관성

| 테이블 | 키 | 저장 값 |
|---|---|---|
| jobs | id | 회사, 직무명, 마지막 접수 번호(seq) |
| versions | job, v | JD와 순서 있는 rules 배열 |
| policies | job, v | engine과 example. 정책 없는 옛 버전은 규칙 매칭 |
| cvs | job, num | 표시 이름, 추출 줄과 위치, 원본 BLOB, 오류. 추출 실패 시 원본은 비어 있음 |
| assessments | job, v, num | 자동 판정(auto), 사유, index, 선택적 발췌, 방식, 검색 여부, 검토 이력을 담은 results 배열 |

각 이력 항목은 상태, 메모, 근거 인덱스, UTC 시각을 저장합니다. results의 위치는 그 버전 rules 배열의 같은 위치에 대응합니다. 실패한 접수는 빈 배열을 씁니다. 조회할 때 서버는 최신 검토 또는 자동 판정에서 `ok`를 도출해 점수와 순위를 계산합니다. 자동 근거 인덱스는 검토자가 마지막으로 고른 것과 다를 수 있습니다. 서버의 원점수를 직접 표시하려면 프런트엔드 CV 타입에 points 필드가 필요합니다.

## 5. 실패 응답

| HTTP 상태 | 의미 | 클라이언트 조치 |
|---|---|---|
| 403 | GET이 아닌 요청의 출처 불일치 | 앱과 API가 같은 출처인지 확인합니다. |
| 404 | 직무, 버전, 기준, 원본 없음 | 목록을 다시 불러오고 원본 유무를 확인합니다. |
| 409 | 요청한 평가 기준 버전이 오래됨 | 현재 버전을 열고 기준을 다시 선택합니다. |
| 422 | 길이, 범위, 중복, 인용, 근거, 메모 오류 | 문자열 상세가 있으면 표시합니다. 구조화 오류면 필드를 확인하도록 안내합니다. |
| 503 | MODEL_UNAVAILABLE, MODEL_CHANGED, MODEL_OUTPUT, MODEL_LIMIT | 현재 요청을 멈춥니다. 모델과 입력을 확인한 뒤 해당 항목을 재시도합니다. |

응답이 유실되면 재시도 전에 작업이 성공했는지 확인합니다. 업로드와 검토 요청에는 멱등성 키가 없습니다.
