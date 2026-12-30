# AI Recruitment Screening Assistant · Project intent

> **Repository status (2026-12-30):** Implementation has not started in this repository. Descriptions of a prototype, supported behavior, test results and experiments below refer to material that is not included here. They cannot be reproduced from this repository; treat the behavior as planned until it is implemented and verified.

FPT TEAM 3 · 2026-12-30 · Review draft 0.1

Recruiters need to **apply the same criteria to every CV for a job and trace each awarded point to the applicant’s own words**. Missing evidence leaves a question for the recruiter. It does not establish that an applicant lacks a skill. The recruiter decides who moves forward.

## Scope and sources

| Source | How it informs this draft |
|---|---|
| [Team Charter and task board](https://app.notion.com/p/4447ef9fcc5f80f09165ec7503063ff8) | Compare CVs against each job description (JD) across industries. Process CVs only and leave hiring decisions to people. |
| [Requirements · Draft v0, December 29](https://app.notion.com/p/4457ef9fcc5f81129346f3fddfca59d8) | Use confirmed requirements as team objectives. FR1–FR8 belong to Stage 1 and FR9 to Stage 2. Where open questions conflict with the table, use the stage and status in the table. |
| [Sample JDs](https://app.notion.com/p/4457ef9fcc5f8149af5fd57254ca1e9b) | Design tests around five English summaries of closed postings. JD1 and JD2 came from FPT sites. JD3–JD5 came from aggregators. |
| [Original project intent](../intend.md) · [Run instructions](../README.md) | Account for rubric approval, versioning, later submissions, reviewer corrections and local use by one person. |
| [Backend](../backend/app.py) · [User interface](../frontend/src/main.tsx) · [Earlier experiment](fulljd-report.md) | Check what the prototype implements and what the earlier experiment measured. Record its sample and weights separately. |
| SDLC workflow in the supplied photograph | Identify each stage’s inputs, deliverables, review questions and proposed approvers. The documentation covers intake through design. |

## Demonstration

1. Paste an English JD and check the proposed required and preferred criteria against the source text. Approve **3 points per required criterion and 1 per preferred criterion**.
2. Upload several public or fictional English CVs as PDFs. Open two applicants with the same score and identify the different requirements that need follow-up.
3. Change one automatic finding to **Follow up**. Check the revised score, ranking and review history.
4. Compare the original keyword and local AI results against independent human judgments using the same rubric. Use the results recorded before reviewer corrections.

The team acceptance test uses English PDFs. Reviewers can use the Korean interface. The Korean logistics demo, DOCX uploads and direct text entry provide additional regression coverage. Live applicant data, cover letters, automatic rejection and external inference APIs are outside scope.

## Reading order

[Business requirements](BRD.md) → [Software requirements and user stories](SRS.md) → [Software architecture](design/SAD.md) → [Diagrams](design/diagrams.md) · [API and data](design/api-data.md) · [UI/UX](design/ui-ux.md)

Use the [checkpoints](checkpoint.md) to see which decisions still need team approval. The [verification record](verification.md) links requirements to expected and observed results.
