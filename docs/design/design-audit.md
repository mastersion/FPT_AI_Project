# Requirements and design audit · DA-FPT3-01

2026-12-30 · Draft for team review · **Gate result: FAIL**

| Item | Value |
|---|---|
| Audited | `docs/` at commit `7f5b368` |
| Checklists | [minhtrantrong/SDLC-Prompt-Checklist](https://github.com/minhtrantrong/SDLC-Prompt-Checklist) at `6996dae`; method adapted from `design/Design_Audit_Prompt.md` v2.0 |
| Auditor | Claude (AI assistant). A team member needs to review these judgments. |
| Not done | No software was run, because none exists in this repository. Activity diagram checklist not applied (the flowchart is a data-flow view). |

The requirement chain (BR → FR → design → test) is mostly in place. The gate fails because the blueprint is missing, the requirements are not yet approved, and the documents describe unbuilt software as implemented.

## 1. Findings

Owners are proposed from the roles in BRD §2. Due dates are TBD until the team meets.

| ID | Severity | Finding | Recommendation | Proposed owner |
|---|---|---|---|---|
| DA-001 | Critical | `blueprint.md` is missing. It is a required design input. | Write it from the SAD and diagrams. | TBD |
| DA-002 | Critical | BRD and SRS are not approved (`checkpoint.md`, approval log). | Hold the CP1 and CP2 reviews. | YONGWOOK |
| DA-003 | High | SRS, SAD, API and diagrams say "Supported" or "Current implementation", contradicting the repository status note. | Reword as planned behavior. | QUAN |
| DA-004 | High | Weights conflict: FR5 requires 3:1; SRS FR5 notes, SAD D2 and UI §1 use a 2:1 default. | Decide one default and apply it everywhere. | QUAN |
| DA-005 | High | SAD D4 runs model inference inside the write transaction. The model timeout (180 s) exceeds the lock timeout (60 s), so other writes can fail. | Run inference first, then check the version and save in a short transaction. | SION |
| DA-006 | Medium | Links point to files that are not here (`backend/`, `frontend/`, `tests/`, `validation/`, `fulljd-report.md`, `fulljd-results.json`). SAD also points to run instructions that the README lacks. | Remove the links or add the material. | QUAN |
| DA-007 | Medium | API status values are Korean strings in an English-language project. | Use English codes such as `unreviewed`. | SION |
| DA-008 | Medium | US5 (compare AI with human judgment) has no screen or stated offline procedure in the UI design. | State that it is done outside the app, or add a view. | QUAN |
| DA-009 | Medium | No measurable performance target (time per CV, response time). | Set targets at CP2. | QUAN |
| DA-010 | Medium | No record of rejected alternatives for the model, database or framework, and no hardware requirement. | Add short decision records and minimum RAM and disk. | GOHO, SION |
| DA-011 | Medium | Use case, class, component and deployment diagrams are missing. `openapi.yaml`, `data/model.md` and `.drawio` sources are also absent (Markdown and Mermaid are used). | Ask the reviewer whether the current formats are accepted; add the missing views. | TBD |
| DA-012 | Low | Text inherited from an earlier prototype (legacy rubrics, Korean logistics demo) has no basis in this repository. | Remove it. | QUAN |

## 2. Scores

| Artifact | Checklist | Pass | Partial | Fail | N/A | Rows |
|---|---|---:|---:|---:|---:|---:|
| BRD | BRD_IEEE_29148 | 4 | 10 | 5 | 1 | 20 |
| SRS | PRD_IEEE_29148 | 3 | 11 | 4 | 2 | 20 |
| SAD | SAD_IEEE_1016 | 7 | 7 | 2 | 0 | 16 |
| API | API_Design_IEEE-1016-2009 | 4 | 3 | 6 | 8 | 21 |
| UI/UX | UI_UX_Design_IEEE-1016-2009 | 5 | 5 | 8 | 4 | 22 |
| Data model | Database_Design | 2 | 8 | 6 | 9 | 25 |
| Sequence diagram | Sequence_Diagram_UML2.0 | 12 | 1 | 2 | 7 | 22 |
| Blueprint | BluePrint_Design | not scored: document missing | | | | |

N/A reasons: the demo is a single-user local application, so scaling, replication, authentication, rate limiting and similar rows do not apply. The team should confirm this.

## 3. Row results

Rows are named as in each checklist.

### BRD
- **Pass:** Business purpose (§1); Scope (§4); To-be workflow (§2); Operational scenario (§1, §2).
- **Partial:** Objectives and metrics (§5, targets pending); Stakeholders (§2, no sponsor or applicants); User personas (§2); Constraints (§4, no time or budget); As-is workflow (§1, problem only); Singularity (§3, not "shall" statements); Implementation-free (§4 names local AI); Rationale (§3, IDs without rationale); Feasibility (nothing built yet); Security policy (BR5 only).
- **Fail:** Vision statement; Compliance and privacy; Assumptions; Dependencies; Risks.
- **N/A:** Business continuity.

### SRS
- **Pass:** Business context (link to BRD); Verifiable (tests T1–T9); Traceable and numbered.
- **Partial:** Purpose and scope (no scope section); User characteristics (§1); Operating environment (NFR1 only); Singular (FR3, FR6 combine behaviors); Implementation-free (§5 names Python); Security (§6, out of scope); Reliability (EX3, no recovery target); UI (spread across FRs); Software interfaces (§6, Ollama not listed); Design constraints (NFR1–NFR3); Unambiguous ("some numeric limits").
- **Fail:** Performance; Communication interfaces; Dependencies; Consistent (DA-004).
- **N/A:** Scalability; Hardware interfaces.

### SAD
- **Pass:** Scope and boundary (§1); Context view (§1, diagrams §1); Composition (§2); Interaction (diagrams §2); State (diagrams §3); Information (diagrams §4, API §4); Physical mapping (§1).
- **Partial:** Drivers (NFRs not named as drivers); Constraints (§1); Logical view (data entities only); Dependency (diagrams §1); Interface (no Ollama contract); Decisions (D1–D4, stack choices missing); Traceability (decisions not all linked to requirements).
- **Fail:** Resource view; Rejected alternatives.

### API
- **Pass:** Protocol; Statelessness; Status codes (§5); Input validation (§2).
- **Partial:** Resource naming (`/draft`, `/llm/draft`); JSON standards (Korean values); Error envelope (§5, string or structured).
- **Fail:** Idempotency (§5); Pluralization (`/jobs` and `/{job}`); Nesting depth; Pagination; Versioning; Machine-readable documentation.
- **N/A:** Filtering and sorting; Partial updates; Correlation IDs; Deprecation; Authentication; Authorization; Rate limiting; HATEOAS.

### UI/UX
- **Pass:** Task flows (§1–§4); Keyboard navigation (§5); Error prevention (§5); System status (§2); Empty states (§5).
- **Partial:** Personas; Information architecture; Breakpoints (narrow screen only); Visual hierarchy; State documentation (screen states, not components).
- **Fail:** Grid; Design system; Color; Typography; Iconography; Contrast; Micro-interactions; Specs for developers.
- **N/A:** Touch targets; Chart clarity; Data density; Asset export.

### Data model
- **Pass:** ER modeling; Primary keys (diagrams §4).
- **Partial:** Consistency (D4); Normalization and Denormalization (JSON columns, no stated strategy); Constraints (no CHECK, UNIQUE, NOT NULL); Data types; Semi-structured data; Primary indexes (no DDL); Audit logging (review history only).
- **Fail:** Workload; Data volume; Read/write ratio; Latency; Foreign key indexes; Backup and recovery.
- **N/A:** Vector data; Time series; Specialized indexes; Covering indexes; Partitioning; Sharding; Replication; RBAC; Encryption (fictional data only).

### Sequence diagram
- **Pass:** Name; Time axis; Lifelines; Actor distinction; Synchronous, return and self messages; Frames; alt; loop; No dangling messages; Readability.
- **Partial:** Message signatures.
- **Fail:** `object : Class` naming; Activation boxes.
- **N/A:** Asynchronous; Create/destroy; Overlapping activations; opt; par; ref; State invariants.

## 4. Conditions to re-run the gate

1. Resolve DA-001 and DA-002.
2. Resolve DA-003, DA-004 and DA-005, or record owners and dates.
3. Re-score the changed artifacts and record the new commit.
