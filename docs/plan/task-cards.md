# Task cards

FPT TEAM 3 · Draft 0.2 · [Development plan](SDP.md) · [Work breakdown](WBS.md)

P01–P15 cover Stage 1. P16 is a Stage 2 proposal. Assignments and hours are estimates. Record actual results and evidence when each card meets its completion criteria.

<a id="p01"></a>

## P01 · Agree on acceptance criteria

WBS 1.1 · Lead QUAN · Review YONGWOOK · D1 · 4 hours · Requires None

US1.2 · US3.1 · US5.2 · T1, T3, T4, T8

- **Prepare** · Compare the [checkpoints](../checkpoint.md) with the SRS. List decisions on 3:1 weights, multiline citations, alternatives and chatbot delivery.
- **Action** · Name two eligible assessors per CV. Choose the keyword baseline. For each metric record units, aggregation, direction, cutoff, owner and approval date before disclosure.
- **Done when** · Resolve scope and weights before P03, evidence rules and assignment conflicts before P11, and thresholds before P13. A pending chatbot decision does not block Stage 1.
- **Evidence** · Share the decision log and [target register](../checkpoint.md) with both assessors. Assign unresolved items an owner and review date.

<a id="p02"></a>

## P02 · Prepare English PDFs and rubrics

WBS 1.2 · Lead YONGWOOK · Review QUAN · D2–3 · 12 hours · Requires P01

US1.1 · US5.1 · US5.2 · T1, T7, T8

- **Prepare** · Use [JD1–JD5](../verification.md). For each, cover a clear match, shortfall, boundary, equivalent expression and ambiguous case. Supply at least 25 readable PDFs plus a separate blank PDF.
- **Action** · Test JD1 client work versus consulting, JD2 alternative frameworks, JD3 at 35/36 months, JD4 degree equivalence and JD5 at 59/60 Java months with Hibernate checked separately.
- **Done when** · Separate the answer key, blind packets, developer examples and two matched timing sets. Give name-only and layout-only variants distinct IDs. Keep them outside the minimum 25.
- **Evidence** · Deliver sources, IDs, order, five reference rubrics and a conflict-free assignment list. Time one practice case per JD and confirm effort with P11.

<a id="p03"></a>

## P03 · Approve the job rubric

WBS 2.1 · Lead shin · Review QUAN · D2–3 · 8 hours · Requires P01

US1.1 · US1.2 · T1, T4, T6

- **Prepare** · Check [Editor](../../frontend/src/panels.tsx), both draft APIs, priority changes and regeneration warnings. Confirm 3:1 for scored items. Retain interview-only items outside the score and preserve old versions.
- **Action** · Save rule and AI jobs for each JD. Read back and compare ordered terms, quotes, aliases, priority, months, weights, review-only flags and available points. Resolve differences before P11.
- **Done when** · Reject blank JDs, empty or duplicate rules and invalid quotes. Count English or Japanese once. Test a mixed rubric and expect 422 NO_SCORABLE_RULE for all interview-only.
- **Evidence** · QUAN records the D3 decision, ten responses, version IDs and a field comparison. Keep draft differences and evidence of no ranks before approval.

<a id="p04"></a>

## P04 · Handle PDF uploads and recovery

WBS 2.2 · Lead SION · Review shin · D2–3 · 6 hours · Requires P01

US2.1 · T2

- **Prepare** · Send valid, blank, encrypted and valid PDFs through the [file API](../../backend/app.py) and UploadPanel. Test at and above 10,000,000 bytes, 50 pages, 1,500 extracted lines and 60,000 characters.
- **Action** · Hold other dimensions valid. Accept each limit exactly. At one unit over, save an error row and continue to the next valid file. Block duplicate clicks. Show saved, failed and pending files.
- **Done when** · A failed row has an ID, reason, zero raw points, null score and no rank. A readable unrelated CV ranks at zero. After a lost response reload and retry only unsaved files.
- **Evidence** · Save sizes, IDs, recovery screens and boundary results. Recheck HTTP 503 interruptions in P10.

<a id="p05"></a>

## P05 · Validate AI findings and quotations

WBS 2.3 · Lead GOHO · Review SION · D2–4 · 10 hours · Requires P01

US2.2 · US3.1 · T3

- **Prepare** · Use [local_ai.py](../../backend/local_ai.py) and [rag.py](../../backend/rag.py). Check company-specific guidance with matching and unrelated companies. Inspect each criterion’s candidate list and accepted source positions.
- **Action** · Test two-line evidence, repeated text, ambiguity, negation and duration. Reject a passage retrieved only for another criterion. Require a verifiable position for each credited component.
- **Done when** · Eighteen months falls short of 24. JavaScript alone earns no Java credit. Flag partial retrieval on long CVs. Return one finding per rubric item.
- **Evidence** · Compare [unit tests](../../tests/test_local_ai.py) and live results. Label retrieval misses separately from wrong judgments on retrieved passages. Keep original lines and offsets.

<a id="p06"></a>

## P06 · Verify raw scores and ties

WBS 2.4 · Lead SION · Review QUAN · D4 · 6 hours · Requires P03, P04

US1.2 · US2.3 · US4.1 · T4

- **Prepare** · Use [A–E](../design/api-data.md) in a temporary DB. Count each scored criterion once. Exclude interview-only rows from both totals, even after review.
- **Action** · Rank by one plus the count with higher raw points. Display 100 × earned ÷ available to one decimal. Order ties by submission ID. Verify that Python (3) plus interview-only passion (1) has a maximum of 3.
- **Done when** · A–D score 85.7, 57.1, 57.1 and 42.9 with ranks 1, 2, 2 and 4. E has no rank. Meeting both alternatives earns credit once.
- **Evidence** · Compare expected points, score and rank with the API and [regression tests](../../tests/test_prototype.py). Retain 80, 60 and 60 for the logistics example.

<a id="p07"></a>

## P07 · Show strengths and gaps for tied CVs

WBS 3.1 · Lead shin · Review QUAN · D5–6 · 8 hours · Requires P06

US2.2 · US2.3 · T4

- **Prepare** · Add the server’s points field to the [CV type](../../frontend/src/types.ts). Show earned and total points, supported items and missing required criteria in [Applicant](../../frontend/src/main.tsx) and Detail.
- **Action** · Use ok and rubric order. Exclude interview-only items from points and required gaps. Include failed files in total submissions only. Preserve ranks during search.
- **Done when** · B and C share second at 4/7 and 57.1. B lacks HTML evidence and C lacks Django evidence. Filtering to B preserves rank 2. A–E yield five submissions and three with required gaps.
- **Evidence** · Capture full, filtered, failed and narrow views. Add an unverified required interview-only item and verify unchanged gap counts and scores. Keep labels readable without hover or color.

<a id="p08"></a>

## P08 · Verify sources and correction history

WBS 3.2 · Lead GOHO · Review shin · D5 · 4 hours · Requires P05, P06

US3.1 · US3.2 · T3, T5

- **Prepare** · Check the JD quote, B’s CV sentence, page and line in [ReviewForm](../../frontend/src/panels.tsx). Inspect the score after selecting evidence and before saving. Open a zero-score CV.
- **Action** · For Verified without a source or a changed decision or source without a reason, expect 422. Check that selection alone and rejected saves leave score, source and history length intact.
- **Done when** · Save Follow up with a reason for B’s Django finding. B keeps its ID and drops to 1/7, 14.3, rank 4. D moves to third. Unreviewed restores 57.1. Keep the automatic finding, reasons and timestamps.
- **Evidence** · Save both screens, rejection responses and the history array. Check that low ranks trigger no hiring decision or notice.

<a id="p09"></a>

## P09 · Add a late CV and reassess the job

WBS 3.3 · Lead SION · Review GOHO · D6 · 6 hours · Requires P08

US4.1 · US4.2 · T4, T6

- **Prepare** · Restore B and add F with all skills to v1. Expect F at 100 and A at 85.7. In a rule-only regression job raise Python from 1 to 3 for v2. Keep formal acceptance at 3:1.
- **Action** · In v2 expect F at 100, A/B/C tied second at 66.7, D fifth at 33.3 and E unranked. Verify B has two v1 entries and zero v2 entries. Reject stale edits, uploads and deletes with 409.
- **Done when** · Fail a separate AI reassessment midway, then test changing the CV set during preparation. Expect 503 and 409 CV_SET_CHANGED respectively, with no partial version.
- **Evidence** · Keep [version traces](../design/diagrams.md) and counts. On a disposable copy verify CV deletion across versions leaves other CVs and the rubric intact.

<a id="p10"></a>

## P10 · Demonstrate offline operation and recovery

WBS 3.4 · Lead SION · Review GOHO · D7 · 6 hours · Requires P02, P09

US5.1 · US4.1 · T6, T7

- **Prepare** · Follow [setup](../../README.md). Block external traffic and allow loopback. Without a dedicated GPU server, draft, score an English PDF and search. Use separate demo samples.
- **Action** · Test missing E5 in two paths. Manual search falls back to TF-IDF without changing scores. AI scoring of a readable CV returns 503 RETRIEVAL_UNAVAILABLE.
- **Done when** · Test stopped Ollama and changed identity separately. Expect 503 MODEL_UNAVAILABLE and MODEL_CHANGED. Each error stops the batch, saves no new CV and preserves earlier results.
- **Evidence** · Record all five outcomes, engine ID, glossary version, E5 cache, network state, time and IDs before and after. Restore the original setup and retry only unsaved files.

<a id="p11"></a>

## P11 · Establish independent human judgments

WBS 4.1 · Lead QA pair · Review QUAN · D4–6 · 16 hours · Requires P02, P03 and D3 check

US5.2 · T8

- **Prepare** · Require QUAN’s D3 handoff. Exclude authors of the assigned scenarios. Give each assessor the same rubric and PDFs without answer keys, automated findings or the other assessment.
- **Action** · Record credit, quote, location and rationale for each job, CV and criterion. Preserve both originals and reconcile disagreements against the source. Define exclusions in advance.
- **Done when** · Both records cover all samples. Freeze consensus and exclusions before viewing automated results. Reassign compromised samples to an independent assessor.
- **Evidence** · Retain individual timestamps, assignments, both original records, adjudication, exclusions and frozen rubric ID. Allow eight hours per person including reconciliation.

<a id="p12"></a>

## P12 · Test the review workflow and accessibility

WBS 4.2 · Lead shin · Review QUAN · D7 · 6 hours · Requires P07, P09

US1–US4 · T1–T6

- **Prepare** · Use [UI/UX](../design/ui-ux.md) in a separate DB. Complete approval, upload, tie comparison, correction and version inspection by keyboard. Open a live AI case with multiple sources.
- **Action** · Check candidate passages versus accepted citations and interview-only items. Switch languages, try a narrow screen, retain input after errors and return focus to the originating row.
- **Done when** · Originals, quotes and notes stay intact. Assistive technology announces progress and errors. Older versions are read-only. A 409 offers reload. Cancel receives initial deletion focus.
- **Evidence** · Save T1–T6 outcomes, live P05 evidence, screenshots and build results. Log D7 defects, owners, retest estimates and the decision on starting P13.

<a id="p13"></a>

## P13 · Collect original keyword and AI results

WBS 4.3 · Lead GOHO · Review SION · D8 · 8 hours · Requires P10, P11, P12 and D7 check

US5.2 · T8

- **Prepare** · Verify the frozen P11 reference. Re-read both untouched jobs per role and repeat the D3 field and denominator comparison before upload. Use the agreed baseline and identical PDFs in identical order.
- **Action** · Fix the model identifier. Preserve both outputs before corrections. Alternate manual and assisted review on separate sets of comparable difficulty for timing.
- **Done when** · Reconcile successes, extraction failures and pending items. Final results require zero pending items. Mark interrupted runs incomplete. Keep exclusions separate and verify empty histories.
- **Evidence** · Save settings, approval comparisons, model ID, raw points, citations, original ranks, processing and review times by run ID. Keep historical 2:1 studies separate.

<a id="p14"></a>

## P14 · Compare errors, ranks and review time

WBS 4.4 · Lead QUAN · Review GOHO · D9 · 6 hours · Requires P13

US5.2 · T8

- **Prepare** · Freeze the intersection of comparable CVs per job. Record exclusions and failures separately. Keep original ranks and recompute all three rankings within that intersection, preserving ties.
- **Action** · For each method and the human reference use 100 × earned points ÷ the same available points, without rounding. Average absolute errors against human scores. Negative AI MAE minus keyword MAE favors AI.
- **Done when** · Report per-role denominators, totals, criterion false positives and negatives, exact ranks, total time, median time per CV and missed required gaps. Empty denominators are unavailable.
- **Evidence** · Compare each metric with its approved target. Investigate name-only and layout-only pairs. Keep conclusions within the sample.

<a id="p15"></a>

## P15 · Review the CP4 acceptance package

WBS 4.5 · Lead YONGWOOK · Review Team · D10 · 4 hours · Requires P14

US1–US5 · T1–T8

- **Prepare** · Group approved scoring policy, build revision, environment, dataset IDs, rubrics, model ID, raw results, labels and screen evidence by run ID. Update [verification](../verification.md).
- **Action** · Have a second person reproduce A–E and B’s correction, then recompute a sample score and rank. Assign each defect a card, owner and review date.
- **Done when** · Record T1–T8 evidence and a decision per threshold. Defer approval for failures, incomplete runs or missing thresholds. Repeat affected and regression tests under a new run ID.
- **Evidence** · Enter reviewers, date, decision, rationale and evidence location in the [approval log](../checkpoint.md). Limit approval to public or fictional demo data.

<a id="p16"></a>

## P16 · Define questions about one criterion

WBS 5.1 · Lead QUAN · Review YONGWOOK · Stage 2 · Hours TBD · Requires scope review

US6 · T9 design only

- **Prepare** · Review [SAD section 5](../design/SAD.md) and propose allowed questions and delivery status. Scope approval is the output of this card.
- **Action** · Draft a read-only interface limited to the selected job, version, CV and criterion. Keep scoring changes in the review form.
- **Done when** · The reviewer accepts or defers the design and T9 specification. The proposed Django case returns “Used Django and Python.” with its location. HTML reports missing evidence. Neither cites another CV or changes scores or history.
- **Evidence** · Record the decision and API draft. Only after approval, estimate and assign implementation and T9 execution separately. Both are outside Stage 1.
