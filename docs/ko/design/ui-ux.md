# UI/UX 설계 · CV 비교와 근거 확인

> 이 문서는 [영어 원본](../../design/ui-ux.md)의 번역본입니다. 내용이 다르면 영어 원본이 기준입니다. 화면 예시는 실제 화면 언어인 영어 그대로 두었습니다.

> **저장소 상태 (2026-12-30):** 이 저장소에서는 구현이 시작되지 않았습니다. 아래에 나오는 프로토타입, 지원 동작, 테스트 결과, 실험은 여기에 포함되지 않은 자료를 가리킵니다. 이 저장소만으로는 재현할 수 없으므로, 구현하고 검증하기 전까지는 계획으로 봐야 합니다.

초안 0.1 · [SRS](../SRS.md) · [대시보드 코드](../../../frontend/src/main.tsx) · [패널 코드](../../../frontend/src/panels.tsx)

이 와이어프레임은 현재의 직무 편집기, 비교표, 상세 패널을 바탕으로 합니다. 3:1 가중치 안내, 원점수, 강점과 공백의 나란한 요약은 개선 제안입니다. 수치는 [임시 데이터베이스 테스트](../verification.md)에서 가져왔습니다.

## 1. 직무 만들기 · US1

```text
New job                                                         [Close]
Company   Demo                       Job title   Web Developer
JD        Required: Django, HTML. Preferred: Python.
Method    Rule match                                  [Generate rubric]

Criterion    Priority     Points    Minimum months    JD quotation
Django       Required        3             0          Django
HTML         Required        3             0          HTML
Python       Preferred       1             0          Python

[Add criterion]      Total 7 points     [Approve rubric and create job]
```

팀 데모에서는 필수 기준의 기본 가중치를 2에서 3으로 바꿉니다. AI 흐름에서는 로컬 모델을 선택하고, 원문과 대조해 빠진 기준, OR 대안, 수치 제한을 확인합니다. 초안을 다시 만들면 수정 내용이 대체되므로 검토자에게 경고합니다. 합계는 승인 버튼 옆에 둡니다.

## 2. CV 업로드 · US2

```text
Add CV                                      Demo / Web Developer / v1
[Upload files]     A.pdf  B.pdf  C.pdf  D.pdf  E.pdf
Fictional English text-based PDFs · 10 MB and 50 pages per file
Processed  3 / 5                                       [Processing...]
```

파일은 순차적으로 올립니다. 처리 수에는 추출 실패도 포함될 수 있습니다. 처리 중에는 중복 제출을 막습니다. 검토자는 실패 행의 오류를 읽고, 텍스트를 추출할 수 있는 교체 PDF를 올릴 수 있습니다. 추론이 멈추면 이미 등록된 파일과 재시도 대기 파일을 구분해 보여줍니다.

## 3. 비교표 · US2

```text
Demo / Web Developer   [v1 v]                   [View rubric]  [Add CV]
Applicants 5         Reviewed 0          Missing required evidence 3
[All] [Unreviewed] [In review] [Reviewed] [Failed]             [Search]

Rank  CV      Score   Supported        Missing required    Status
 1    A.pdf    85.7   Django, HTML     None                Unreviewed
 2    B.pdf    57.1   Django, Python   HTML                Unreviewed
 2    C.pdf    57.1   HTML, Python     Django              Unreviewed
 4    D.pdf    42.9   Django           HTML                Unreviewed
 -    E.pdf       -   Unable to extract text.              Failed
```

요약 수치는 선택한 버전 기준입니다. 검색과 상태 필터는 보이는 행만 줄이고 전체 순위는 유지합니다. 이름이나 CV 번호로 검색해 동점 CV에서 빠진 필수 근거가 어떻게 다른지 비교할 수 있습니다. 실패 파일은 근거 누락 수에서 제외합니다. 시각 표시와 함께 기준 이름과 상태 텍스트를 보여줍니다.

## 4. 판정 검토와 정정 · US3

```text
CV-002 · B.pdf                       Provisional 4 / 7 points · 57.1
Missing required evidence    HTML

[-] Django · Required · 3 points             Automatically credited
    JD    Required: Django, HTML. Preferred: Python.
    CV    "Used Django and Python."               Page 1, line 1
    [Find similar evidence]     [Select a source line]
    ( ) Unreviewed     ( ) Verified     (x) Follow up
    Notes   Verify project context
                                                       [Save review]
[+] HTML     0 / 3
[+] Python   1 / 1
```

검토를 저장하기 전까지는 이전 점수 57.1을 계속 보여줍니다. Django를 추가 확인으로 저장하면 B는 7점 중 1점, 14.3점이 되어 4위로 내려갑니다. C와 D의 점수는 그대로이고 D는 3위가 됩니다. 재정렬 후에도 B의 CV 번호와 이력에 접근할 수 있게 합니다. 미검토를 선택하면 자동 판정이 복원됩니다.

## 5. 상태 전환과 접근성 확인 제안 · US4

| 상태 | 동작과 메시지 |
|---|---|
| CV 없음 | “No CVs have been added yet”와 Add CV 버튼을 보여줍니다. |
| 근거 없음 | “No supporting evidence found”를 보여주고 원문 직접 선택을 허용합니다. 긴 CV에서 선택한 구절만 평가했다면 알려줍니다. |
| 정정 사유 없음 | Notes 옆에 “Explain why you changed the decision or evidence”를 표시하고 입력 내용을 유지합니다. |
| 과거 버전 | 선택한 버전과 최신 버전을 표시합니다. 편집, 업로드, 삭제를 숨깁니다. |
| 버전 충돌 | “The rubric has changed. Check the latest version”과 다시 불러오기를 보여줍니다. |
| 삭제 | 모든 버전에서 원본, 평가, 메모가 삭제된다고 설명합니다. 초기 포커스는 Cancel에 둡니다. |
| 좁은 화면 | CV 번호, 점수, 상태를 우선합니다. 기준 상세는 펼치는 영역에 둡니다. |

행을 여는 것부터 검토 저장까지 전체 흐름을 키보드만으로 테스트합니다. 닫으면 원래 행으로 포커스를 돌립니다. 진행 상황과 오류는 보조 기술에 알립니다. 화면 언어가 바뀌어도 JD, 인용, 메모는 원래 언어를 유지합니다.
