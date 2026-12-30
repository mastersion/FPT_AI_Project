# AI Recruitment Screening Assistant · Software Development Plan

FPT TEAM 3 · 2026-12-30 · v0.2 · Draft for review

[Work breakdown](WBS.md) · [Task cards](task-cards.md) · [Checkpoints](../checkpoint.md) · [Review history](review.md) · [Implementation checksums](source-manifest.sha256) · [Combined PDF](../../output/pdf/FPT-Team3-Plan.pdf)

## 1. Stage 1 demonstration

**A recruiter should be able to explain why two applicants tied for second place need different follow-up questions.** The score measures how much of the job description (JD) the CV supports. The recruiter decides who advances.

### Acceptance scenario

Upload English PDFs A through E in order. This example assigns three points each to Django and HTML and one to Python. The full JD2 test also accepts alternative web frameworks.

| CV | Evidence found | Follow-up | Points | Score | Rank |
|---|---|---|---|---|---|
| A | Django, HTML | None | 6/7 | 85.7 | 1 |
| B | Django, Python | Ask about HTML | 4/7 | 57.1 | 2 |
| C | HTML, Python | Ask about Django | 4/7 | 57.1 | 2 |
| D | Django | Ask about HTML | 3/7 | 42.9 | 4 |
| E | Blank PDF | Request a text PDF | None | None | None |

Mark Django for B as **Follow up** and save a reason. B drops to fourth with 14.3 points. D moves to third with 42.9. Restore **Unreviewed** to return B to joint second. Both changes must remain in the review history.

### Scope and deliverables

- **Stage 1** covers English JD entry, rubric approval, sequential PDF uploads, local AI assessment, comparison, corrections, late submissions and reassessment. Compare keyword and AI results with the same independent human judgments.
- **Acceptance package** includes a local build, five rubrics, fictional PDFs, screen and API evidence, independent assessments, comparison results and the review decision, grouped by run ID.
- **Stage 2** covers questions about evidence. The team still needs to decide which questions to support and whether delivery is mandatory. Keep the Korean logistics demo, DOCX and direct entry for regression tests. Exclude OCR, cover letters, real applicants and recruitment system integrations.

> Proposed schedule · 10 working days for 15 Stage 1 tasks, totaling 110 person-hours. Adjust the dates after checking team availability and timing the first sample.

## 2. Implementation baseline and remaining work

### Current implementation and proposed acceptance policy

| Area | Current behavior | Planned work |
|---|---|---|
| Rubric | Drafts default to 2:1. AI approval can mark items as interview-only. | P03 compares both saved rubrics at 3:1. Retain historical weights. |
| Results | The server calculates points and ranks. The UI shows individual findings. | P06–P08 show raw points, strengths and gaps together. Keep the selected CV after a correction. |
| Evidence | rag-v3 retrieves passages and verifies source positions. | P05 and P08 check candidate scope, citations and multiline context. |
| Recovery | Each file saves separately. A lost response can lead to duplicate uploads. | P04, P09 and P10 test retries, historical versions, reassessment and offline recovery. |
| Tests | 59 regression tests passed. All four live tests passed separately. | P11–P15 need fresh, independently judged English PDFs at 3:1. |

### Runtime and data flow

React calls FastAPI on port 8123. Qwen3 4B runs on local Ollama at port 11434. AI drafting uses a company-scoped glossary. Scoring requires BM25 and cached E5 retrieval within each CV. Only manual similarity search can fall back to TF-IDF. SQLite stores versions, originals, findings and reviews.

Proposed CP2 policy follows the server. Keep interview-only items visible. Exclude them from earned points, available points and missing required counts even after review. Apply 3:1 to scored criteria only. Reassess the whole job in a new version after shared changes.

### Responsibilities and reviews

- YONGWOOK coordinates schedules and reviews. QUAN owns requirements, scoring and screen acceptance. shin builds the screens, SION handles files, scoring and storage, and GOHO develops JD analysis and AI assessment.
- Assign blockers at a daily 15-minute check-in. Review evidence on Fridays. Keep scenario authors and answer keys separate from the two assessors assigned to each CV.

### Regression tests and build

From the project root, run the four suites without live Ollama. Record live P05 and offline P10 results separately.

```sh
FPT_LIVE=0 HF_HUB_OFFLINE=1 .venv/bin/python -m pytest -q tests/test_{prototype,local_ai,evidence,rag}.py
npm run build --prefix frontend
```

## 3. Decisions, acceptance and risk

### Decisions to record on Day 1

| Checkpoint | Proposed reviewers | Decision and fallback |
|---|---|---|
| CP1 · Scope | QUAN, YONGWOOK | Manually confirm scored weights at 3:1. Enforcement and chatbot delivery remain open. |
| CP2 · Evidence | QUAN, GOHO, QA | Decide scored scope, alternatives and multiline evidence before freezing rubrics. |
| CP2 · Metrics | QUAN, QA | Select two assessors. Set separate score, rank, time, throughput and latency targets before results are visible. |
| CP3 · Design | SION, shin, GOHO, QUAN | Check raw points, stale snapshots, retrieval and model failures, and deletion across versions. |

### Acceptance and change control

1. **Plan review.** YONGWOOK and task owners check scope, dependencies and availability in P01. Record CP1–CP3 approval dates and evidence separately. This plan is a draft.
2. **Functional tests.** Compare expected and actual results for T1–T7. Proposed targets are 100% traceability for credited criteria and 100% agreement on recalculated scores and ranks. Report an empty denominator as unavailable.
3. **Performance.** Use the same CVs per role for all three methods. Reopen failed tasks. The 2:1 RAG study improved criterion matches from 356 to 372 of 400 while exact ranks fell from 44 to 37 of 60. T8 needs fresh evidence.
4. **CP4 review.** The team reviews the results. YONGWOOK records the decision, reviewers, date and evidence location. Defer approval if required tests are missing, thresholds remain open or results cannot be reproduced.

### Risks and responses

- **Write delays.** Inference precedes the write lock. SION checks the latest version and CV set after conflicts and verifies saved IDs before any retry.
- **Missed evidence.** GOHO distinguishes retrieval misses from judgment errors. Reopen CP2 for sample or rubric changes.
- **Data exposure.** The local demo lacks authentication. Use only public or fictional data. Review changes to inference, storage or screens at CP3 and repeat affected tests with a new run ID.

### References

[Team charter](https://app.notion.com/p/4447ef9fcc5f80f09165ec7503063ff8) · [Requirements](https://app.notion.com/p/4457ef9fcc5f81129346f3fddfca59d8) · [Five sample JDs](https://app.notion.com/p/4457ef9fcc5f8149af5fd57254ca1e9b) · [Project intent](../intend.md) · [BRD](../BRD.md) · [SRS](../SRS.md) · [User stories](../user-stories.md)

[Architecture](../design/SAD.md) · [Diagrams](../design/diagrams.md) · [API and data](../design/api-data.md) · [UI/UX](../design/ui-ux.md) · [Verification](../verification.md) · [RAG study](../rag-report.md) · [Setup](../../README.md)
