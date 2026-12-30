# Software design description (blueprint) · CV screening support

> **Status:** Draft 0.1, planned design. No code exists in this repository. This draft was written before the BRD, SRS and SAD were approved and has to be checked again after CP2.

## Document control

| Item | Value |
|---|---|
| System | AI Recruitment Screening Assistant (FPT TEAM 3) |
| Version and date | 0.1 · 2026-12-30 |
| Owner / approvers | TBD (YONGWOOK to assign at CP3) |
| Prompt basis | `design/bluePrint_design_prompt.md` v2.0, drafted with an AI assistant |
| Inputs | [SRS](../SRS.md), [SAD](SAD.md), [diagrams](diagrams.md), [API and data](api-data.md) |

## 1. Context and subject

The system helps one recruiter apply the same approved criteria to every CV for a job and trace each awarded point to the applicant's words. It never decides who is hired (NFR4).

```mermaid
flowchart LR
    R["Recruiter"] <--> S["Screening application"]
    S <--> O["Ollama (local model)"]
    S <--> D[("SQLite file")]
```

| Boundary | Description |
|---|---|
| External systems | Ollama on `127.0.0.1:11434`. No external inference API (NFR1). |
| Actor | Recruiter (single user) |
| External interfaces | HTTP JSON and file upload between browser and server |
| Trust boundary | One computer. No authentication. CV text is untrusted input and may contain instructions aimed at the model. |
| Environment | Browser, FastAPI on `127.0.0.1:8123`, Python 3.12 |

| Type | Assumption or constraint |
|---|---|
| Technical | React and TypeScript, FastAPI, SQLite, Ollama with `qwen3:4b` (SAD §1, diagrams §1) |
| Data | Public or team-created English sample CVs only (NFR2, NFR3) |
| Limits | 10 MB, 50 pages, 1,500 lines and 60,000 characters per PDF (API §2) |
| Assumption | The demo processes one batch at a time (SAD D4) |

## 2. Stakeholders and concerns

| ID | Stakeholder | Concern | Priority | Acceptance | Views |
|---|---|---|---|---|---|
| C1 | Recruiter | Every point is traceable to CV text | High | Each credited criterion has a source line (BR4, FR7) | 3.2, 3.8 |
| C2 | Recruiter | Scores and ties are reproducible | High | Manual recalculation matches (BR3, FR5, FR8) | 3.8 |
| C3 | Recruiter | A failure does not lose or corrupt records | High | A model error leaves no partial result for that file (EX3) | 3.4, 3.7 |
| C4 | Developers | Scoring can be tested without the model | Medium | Scoring and rule matching run with Ollama stopped | 3.1, 3.3 |
| C5 | Evaluators | Both methods can be compared | Medium | Same rubric and files for rules and AI (NFR5) | 3.2, 3.6 |
| C6 | Operator | Runs offline on one computer | Medium | T7 passes with external network blocked (NFR1) | 3.3, 4 |

### Quality scenarios

| Attribute | Scenario and measure |
|---|---|
| Integrity | When the model fails during an upload, zero rows are written for that file. |
| Correctness | For any stored version, recalculated points and ranks equal the displayed values in 100% of rows. |
| Testability | Unit tests for scoring run with no model process and no network. |
| Performance | Time per CV: target TBD (QUAN, at CP2). |

### UX scenarios and constraints

| Attribute | Scenario | Verification |
|---|---|---|
| Accessibility | A recruiter opens a row and saves a review using only the keyboard | Manual test (UI §5) |
| Feedback | Upload shows processed and total counts while running | Manual test (UI §2) |
| Error recovery | A version conflict or missing note shows what to do next and keeps the typed input | Manual test (UI §5) |

Color, typography, contrast and screen sizes are not yet defined (OQ-005).

## 3. Design views

### 3.1 Composition

| Element | Parent | Responsibility | Depends on | Realizes |
|---|---|---|---|---|
| `frontend/src/main.tsx` (App, Applicant) | Frontend | Job and version selection, table, filters | `panels.tsx`, `types.ts` | FR6, FR8 |
| `frontend/src/panels.tsx` (Editor, UploadPanel, Detail, ReviewForm) | Frontend | Rubric editing, upload, evidence review | `types.ts`, API | FR1–FR3, FR7, EX2 |
| `frontend/src/types.ts` | Frontend | API data types | None | All UI requirements |
| `backend/app.py` | Backend | Routes, validation, transactions, scoring and ranking | `engine.py`, `local_ai.py`, SQLite | FR3, FR5, FR8, EX1–EX3 |
| `backend/engine.py` | Backend | Text extraction, rule matching, evidence search | PyMuPDF, python-docx, scikit-learn | FR3, FR7, NFR5 |
| `backend/local_ai.py` | Backend | Rubric draft, assessment, quotation checks, model identifier | httpx, Ollama | FR2, FR4, NFR1 |
| `validation/` | Tooling | Method comparison | `engine.py`, `local_ai.py` | NFR5 |

The Stage 2 chatbot (FR9) is not designed here.

### 3.2 Logical

| Type | Fields |
|---|---|
| `Job` | id, company, title, seq |
| `Version` | job, v, jd, rules[], engine, example |
| `Rule` | term, quote, required, weight, months, aliases |
| `CV` | job, num, name, lines[], original, error |
| `Line` | text, place |
| `Finding` | auto, reason, index, excerpt?, method, retrieved, history[] |
| `Review` | status, note, index, time (UTC) |

Relationships are shown in [diagrams §4](diagrams.md). `Finding` at position *i* belongs to `Rule` at position *i* of the same version.

### 3.3 Dependency

```mermaid
flowchart TD
    FE["frontend"] -->|HTTP| APP["app.py"]
    APP --> ENG["engine.py"]
    APP --> AI["local_ai.py"]
    APP --> DB[("SQLite")]
    AI --> OL["Ollama"]
```

Rules: `engine.py` and `local_ai.py` do not access the database. Only `local_ai.py` calls Ollama. The frontend does not compute scores or ranks.

### 3.4 Interaction

Main sequences are in [diagrams §2](diagrams.md). This blueprint proposes one change to file processing, so that inference does not hold the write lock (audit DA-005, OQ-001):

```mermaid
sequenceDiagram
    participant API as app.py
    participant AI as local_ai.py
    participant DB as SQLite
    API->>API: Extract text and check limits
    API->>DB: Read current version and rules
    API->>AI: Assess lines against rules
    alt Model error
        API-->>API: Return 503, write nothing
    else Findings ready
        API->>DB: BEGIN IMMEDIATE
        API->>DB: Re-read current version
        alt Version changed
            API->>DB: ROLLBACK and return 409
        else Same version
            API->>DB: Insert CV and findings, COMMIT
        end
    end
```

Creating a new version reassesses every CV. It follows the same pattern: assess first, then in one transaction confirm that the version and the set of CVs are unchanged and write all results. Otherwise return 409.

### 3.5 Information

| Table | Key | Constraints (proposed) |
|---|---|---|
| jobs | id | company and title NOT NULL |
| versions | job, v | FK to jobs; jd and rules NOT NULL |
| policies | job, v | FK to versions; engine NOT NULL, empty means rules |
| cvs | job, num | FK to jobs; lines NOT NULL |
| assessments | job, v, num | FK to versions and cvs; results NOT NULL |

`rules`, `lines` and `results` are JSON strings. Foreign keys must be switched on per SQLite connection (`PRAGMA foreign_keys = ON`).

### 3.6 Interface

External HTTP contracts are in [API and data](api-data.md). Proposed internal signatures:

| Module | Function | Returns |
|---|---|---|
| engine | `extract(filename, data) -> list[Line]` | Lines, or raises an extraction error |
| engine | `draft(jd) -> list[Rule]` | Rule-based rubric draft |
| engine | `match(rules, lines) -> list[Finding]` | One finding per rule |
| engine | `similar(rule, lines) -> list[int]` | Up to three line indices |
| local_ai | `identify() -> str` | Model name, digest and logic revision |
| local_ai | `draft(jd) -> (rules, engine, discarded)` | Validated draft |
| local_ai | `assess(rules, lines) -> list[Finding]` | One finding per rule, or raises a model error |
| app | `score(rules, findings) -> (points, score, ok[])` | Pure function |
| app | `rank(rows) -> rows` | Pure function |

`match` and `assess` return the same type so the two methods can be compared (C5).

### 3.7 State dynamics

Criterion states are in [diagrams §3](diagrams.md). CV status is derived, never stored:

| Condition | CV status |
|---|---|
| Extraction error | Failed |
| No criterion reviewed | Unreviewed |
| Some criteria reviewed | In review |
| All criteria reviewed | Reviewed |

Only the latest version accepts writes (EX1).

### 3.8 Algorithms

**Effective finding.** If the latest review is Verified, the criterion counts. If it is Follow up, it does not. Otherwise the automatic finding decides.

**Score.** `points` is the sum of weights of counted criteria. `score = round(100 * points / total_weight, 1)`. Default weights are 3 for required and 1 for preferred (FR5, OQ-002).

**Rank.** Within one version, `rank = 1 + number of CVs with more points`. Ties are listed by submission number. Failed CVs have no score and no rank.

**Automatic credit (AI).**
1. Remove lines that match personal-attribute or embedded-instruction patterns.
2. If the text exceeds about 7,500 characters, select passages with TF-IDF.
3. Send at most six criteria per request.
4. Credit a criterion only if the model reports support, the quotation matches a single candidate passage, and the negation, duration and language-level checks that apply all pass.
5. Otherwise give no credit and record the reason.

## 4. Resources, decisions and assumptions

| Element | Resource |
|---|---|
| Model | `qwen3:4b`, 2.5 GB download. Runtime memory: TBD (GOHO, at CP3). |
| Timeouts | Model request 180 s, database lock 60 s |

The reasons for comparing within one version, separating method from weights, separating retrieval from scoring and committing per file are in SAD §3 (D1–D4). Rejected alternatives have not been recorded (OQ-004).

## 5. Traceability

| Requirement | Design elements | Test |
|---|---|---|
| FR1, FR2 | Editor, `local_ai.draft`, `engine.draft` | T1 |
| FR3 | UploadPanel, `engine.extract` | T2 |
| FR4, FR7 | `local_ai.assess`, ReviewForm, Line | T3 |
| FR5, FR6, FR8 | `score`, `rank`, App | T4 |
| EX2, NFR4 | ReviewForm, Review | T5 |
| EX1, EX3 | `app.py` transactions | T6, T7 |
| NFR1, NFR3 | Local deployment | T7 |
| NFR2 | `extract`, quotation checks | T1, T2 |
| NFR5 | `match`, `assess`, `validation/` | T8 |
| FR9 | Not designed (Stage 2) | T9 |

## 6. Open questions

Due dates follow the checkpoints, which have no calendar dates yet.

| ID | Question | Owner | Due |
|---|---|---|---|
| OQ-001 | Accept inference outside the transaction and update SAD D4 and diagrams §2? | SION | CP3 |
| OQ-002 | Confirm 3:1 as the only default; update SAD D2 and UI §1. | QUAN | CP2 |
| OQ-003 | Replace Korean status strings in the API with `unreviewed`, `verified`, `follow_up`? | SION | CP3 |
| OQ-004 | Which alternatives were considered for the model, database and frameworks? | GOHO, SION | CP3 |
| OQ-005 | Define visual design, contrast and supported screen sizes. | QUAN, shin | CP3 |
| OQ-006 | Which coding conventions apply? None are approved. | YONGWOOK | CP3 |

## 7. Self-check

Scored by the drafting assistant against `BluePrint_Design_IEEE_1016_2009_Checklist`. This is not an independent review.

| Result | Rows |
|---|---|
| Pass (13) | Design subject scope (§1); Context view (§1); Stakeholders (§2); Composition (3.1); Logical (3.2); Dependency (3.3); Interaction (3.4); Information (3.5); State (3.7); Algorithm (3.8); Element attributes (3.1); Assumptions and constraints (§1); Traceability (§5) |
| Partial (5) | Design concerns (performance target TBD, QUAN, CP2); Interface (contracts not machine-readable, SION, CP3); Resource allocation (memory TBD, GOHO, CP3); Decision documentation (held in SAD, SION, CP3); Completeness (FR9 and visual design open, QUAN, CP3) |
| Fail (1) | Alternatives considered (OQ-004) |
