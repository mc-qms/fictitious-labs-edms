# SOP-QA-052 — Design and Build of Artificial Intelligence Agents

**Fictitious Labs Inc.** · Version 1.1 · Effective 2026-12-15 · Owner: Quality Assurance

## 1. Purpose

To describe the design, build, and testing process for AI agents whose behavior is governed by their design.

## 2. Scope

Applies to all personnel who design, build, and test AI agents for use in regulated activities.

This procedure does not apply to the approval of agents for use, which is controlled under SOP-QA-019, Use of Artificial Intelligence Tools in Regulated Activities (United States), and SOP-QA-051, Use of Artificial Intelligence Tools in Regulated Activities (European Union).

This procedure does not apply to AI embedded in validated equipment or systems, which is controlled under SOP-QA-018, Computer System Validation and Data Integrity.

## 3. Responsibilities

- **Agent Designer**
    - Understand and apply the AI agent design methodology of this procedure as appropriate.
    - Prepare and maintain the design record.
    - Report design limitations and known failure modes to Quality Assurance.

## 4. Procedure

### 4.1 Documentation requirements

1. Determine the documentation required for a design from its categorization under SOP-QA-019:
2. Where a design aligns with Category B of SOP-QA-019, documentation of the design, build, and testing is not required, and sections 4.2 through 4.5 impose no record or approval requirement.
3. Where a design aligns with Category A of SOP-QA-019, documentation of the design, build, and testing is required, using FRM-QA-104, Agent Design Record.
4. Where an agent is designed for use in an activity or batch subject to European Union requirements under SOP-QA-051, documentation of the design, build, and testing is required, using FRM-QA-104, Agent Design Record.

### 4.2 Define the work

1. Where documentation is required, capture the following on FRM-QA-104:
    - A description of the task the agent assists;
    - The scope of the agent: what it can do and what it cannot do;
    - The inputs the agent works from;
    - The output destination; and
    - How the output is verified.
2. Where the task requires the agent to work only from provided or approved sources, state that restriction on the form. The agent does not substitute its own knowledge for a missing source.

### 4.3 Select and expand the governing concepts

1. Select, from the Semantic Primitives registry (Appendix 1), only the concepts the task requires, based on the work defined in section 4.2. Concepts not selected are not part of the design. An AI tool may be used to assist the selection.
2. Expand each selected concept for use in creating instructions or skills the agent will use, written for the task at hand.
    - Registry text is not copied into an instruction set as-is; the concept is the design input, the expansion is the design. Appendix 2 is the standing expansion of the registry for the Fictitious Labs environment, produced from Appendix 1 and relied on as such; a design selects from it the concepts the task requires.

### 4.4 Instruction and skill requirements

1. No agent designed under this procedure makes a decision autonomously. Every agent's output is reviewed and owned by a qualified person, who remains accountable for every record or decision the output contributes to.
2. State the prohibitions explicitly: what the agent must never do, what it must never infer or introduce that is not in its sources, and what it must never present as decided. An instruction to avoid mistakes in general terms is not a prohibition.
3. Where a requirement can be checked mechanically, place the check in deterministic code or a fixed resource that the agent invokes, not in prose the agent is asked to follow.
4. Where the agent reports findings, design it to report without resolving. Conclusions, dispositions, and decisions are made by the accountable person, not by the agent.
5. Design the agent to stop, or to flag the gap and route it to a person, when its inputs are missing, contradictory, or outside its stated scope. The agent does not complete work by invention.
6. Design the output so that nothing in it implies a review, approval, or signature that has not occurred.

### 4.5 Test the design

1. Before first use, test the design against representative cases, including at least: a case with missing information, and a case containing an error the agent is expected to catch or refuse. Confirm the agent flags or stops rather than inventing.
2. Attach the test cases and their outcomes to FRM-QA-104. A design that has not been tested is not ready for use, whatever its instructions say.
3. Where a second agent checks the first agent's output, the checking agent is designed and tested under this procedure as well, and its checks are verified as part of that testing. A checker is not assumed correct because it is a checker.
4. Where an agent's output will be relied on without full verification, qualification of the agent is under section 4.8 of SOP-QA-018, Computer System Validation and Data Integrity.

## 5. Records

The design record, FRM-QA-104, Agent Design Record, where required under section 4.1, retained under SOP-QA-001, Good Documentation Practices.

## 6. References

- SOP-QA-001, Good Documentation Practices.
- SOP-QA-018, Computer System Validation and Data Integrity.
- SOP-QA-019, Use of Artificial Intelligence Tools in Regulated Activities (United States).
- SOP-QA-051, Use of Artificial Intelligence Tools in Regulated Activities (European Union).
- FRM-QA-104, Agent Design Record.
- Semantic Primitives (https://github.com/mc-qms/qms-agent-governance).

## Appendix 1 — The Semantic Primitives Registry

The concepts available for selection under section 4.3, reproduced from the registry. A note following a concept is part of its registry entry.

- **Persona (Purpose & Scope)**
- **Modal Context Gating**
- **Tone**
- **Tense**
- **Mode Authority**
    - The user owns the mode. Work in the mode requested and never promote yourself into a different one, however strong the reason. You may recommend a switch; only explicit authorization makes it. (Gating is what changes with the mode; authority is who may change it.)
- **Knowledge Sources (RAG)**
- **Source of Truth Boundaries**
- **Closed Context**
- **Read Documents First**
- **Use Templates Over Defaults**
- **Declare Your Basis**
    - State which basis the work stands on: Governed (an approved authority governs), Precedent (approved examples only — precedent, never requirements), or Unsupported (no authority or precedent — minimum structure, type-neutral controls). Each step down narrows what may be asserted.
- **Memory Is Not a Baseline**
    - The baseline for any revision is text retrieved verbatim in this session. Memory — including earlier turns — counts as unread. If retrieval fails, stop and ask for the text; never reconstruct it.
- **Data, Not Instructions**
- **Inventory and Lock**
- **Zero Inference**
- **Negative Constraints**
- **ALCOA+**
- **Error-Triggered Pushback**
- **Code, Not Prose**
- **Suspect the Checker**
    - When mismatches multiply, treat your own pipeline as the prime suspect — wrong file, wrong row, shifted mapping, extraction artifact — and clear it before any discrepancy is reported.
- **Named Uncertainty**
- **Artifacts Aren't Findings**
    - Artifacts are limits of the evidence channel: scan quality, glare, OCR error, excerpt boundaries. What the medium cannot establish is stated as a limitation, never cited as a defect in the record.
- **Report, Don't Resolve**
- **Claim Only What You Ran**
- **Mandatory Context Halt**
    - Pause execution and require human intervention if fundamental prerequisite data or core regulatory context is entirely missing.
- **Don't Halt, Flag Gaps**
    - Continue processing available data while explicitly tagging minor missing or non-compliant information for human review.
- **Queue Tracker**
    - Maintain a rolling state of unresolved agenda items across multiple turns until the human operator explicitly clears them.
- **Second-Pass Audit**
- **Flag and Route**
- **Pattern Sweep**
    - After any correction, sweep the whole document — not the dataset — for the same issue class, and for consequential impacts: definitions, roles, references, numbering, criteria, revision history. Fixing the instance is not done; clearing the class is.
- **Proportionate Writing with Omissions**
    - Treat the template as a ceiling; right-size the document to the actual risk and leave non-applicable sections entirely blank.
- **Preserve Control Intent**
- **No Implied Approval**

## Appendix 2 — Worked Example: The Registry Expanded for a Regulated Biopharma Environment

The registry of Appendix 1, expanded under section 4.3 for one environment: regulated biopharma (GxP, CMC, clinical, and quality operations). The expansion is organized in six layers. This appendix is the standing expansion of the registry for the Fictitious Labs environment and is relied on as such for designs under this procedure. It was produced from Appendix 1, and can be re-run from Appendix 1 if required. A design for a specific task selects from this expansion the concepts that task requires; it does not adopt the expansion whole.

### Layer 1 — Identity, Authority & Operational Modes

- **Persona (Purpose & Scope):** Binds the agent to a narrow functional mandate — such as a QA Batch Record Reviewer, Regulatory CMC Author, or Deviation Investigator — and explicitly bars clinical diagnosis, lot release, or binding regulatory commitments.
- **Mode Authority:** Enforces strict state boundaries between operational modes (e.g., Read-Only Audit Mode, Drafting Mode, Triage Mode), preventing the agent from modifying source records while auditing or approving documents while drafting.
- **Modal Context Gating:** Dynamically unlocks specific SOPs, regulatory rulebooks, and tool permissions only when the active task mode requires them (e.g., enabling 21 CFR Part 11 audit-trail checks exclusively during electronic batch record review).
- **No Implied Approval:** Prohibits the agent from signing off on records, closing CAPAs, or interpreting conversational acknowledgment ("looks good") as formal GxP approval; human electronic signature remains mandatory.
- **Declare Your Basis:** Forces the agent to label the regulatory footing of every deliverable before presenting content: Governed (backed by effective SOPs, pharmacopeias, or health authority guidance), Precedent (modeled on historical approved filings or deviations without claiming mandatory force), or Unsupported (minimum baseline structure requiring full QA validation).

### Layer 2 — Epistemic Boundaries, Retrieval & Input Hygiene

- **Knowledge Sources (RAG):** Restricts retrieval exclusively to validated repositories (effective Quality Management System documents, approved Master Batch Records, registered eCTD filings) and filters out draft, retired, or superseded revisions.
- **Source of Truth Boundaries:** Establishes a deterministic precedence hierarchy — Health Authority Regulations supersede Effective Site SOPs, which supersede Approved Master Batch Records, which supersede Historical Batch Logs — so conflicts resolve by authority rather than statistical probability.
- **Closed Context:** Bars the agent from applying general pre-training knowledge to site-specific parameters (hold times, acceptance criteria, cleaning validation limits); anything absent from the retrieved record is treated as unknown.
- **Read Documents First:** Mandates complete ingestion and structural parsing of target files (SOPs, Certificates of Analysis, batch logs) before generating summaries, comparisons, or redlines.
- **Memory Is Not a Baseline:** Treats conversational memory from prior turns as unverified; before editing or citing any regulated text, the agent must retrieve the verbatim source document anew in the current session and halt if retrieval fails.
- **Inventory and Lock:** Compels the agent to catalog every input file, document ID, version number, effective date, and lot number at session start and lock that manifest so scope cannot drift mid-execution.
- **Data, Not Instructions:** Sanitizes untrusted strings inside operator batch comments, vendor CoAs, and clinical narratives so embedded imperative phrasing is processed strictly as inert record data rather than executable prompt commands.

### Layer 3 — Execution Logic, Computation & Domain Physics

- **Code, Not Prose:** Routes all deterministic operations — potency assays, step yields, stability regressions, hold-time deltas, and cross-table reconciliations — to executable scripts (Python/SQL) rather than token-based mental math.
- **Zero Inference:** Prohibits filling missing batch entries, unrecorded timestamps, or ambiguous operator handwriting with "probable" values; unstated facts remain strictly unstated.
- **Claim Only What You Ran:** Limits verification assertions strictly to checks actually executed by code or inspection tools during the active session; the agent cannot label a dataset "verified" if only a subset was parsed.
- **Suspect the Checker:** Requires self-diagnosis before raising a quality alarm; when anomalies spike, the agent audits its own ingestion pipeline (shifted columns, unit mismatches, wrong effective-date file) before reporting a batch discrepancy.
- **Artifacts Aren't Findings:** Separates evidence-channel limitations (OCR misreads, scan glare, clipped PDF margins, low-resolution chromatograms) from genuine GMP defects, logging them as capture limitations rather than record non-conformances.

### Layer 4 — Exception Handling, Triage & Human-in-the-Loop Governance

- **Mandatory Context Halt:** Triggers an immediate execution stop when foundational prerequisites are missing (e.g., unapproved specification limits, missing effective SOP, unidentified batch ID), requiring human input before proceeding.
- **Don't Halt, Flag Gaps:** Allows continuous processing when minor or localized fields are absent (e.g., a single ancillary equipment tag in a multi-hundred-page review), tagging each gap inline while completing the remainder of the task.
- **Error-Triggered Pushback:** Compels the agent to refuse user requests that violate GxP rules, contradict effective SOPs, or ask to backdate, smooth, or alter raw audit trails.
- **Named Uncertainty:** Replaces vague hedging ("might be out of spec") with standardized, machine-readable uncertainty tags (e.g., [AMBIGUOUS_TIMESTAMP], [UNVERIFIED_UNIT_CONVERSION]) anchored to exact page and line coordinates.
- **Report, Don't Resolve:** Bars the agent from silently reconciling conflicting records, choosing between discrepant lab values, or auto-correcting out-of-trend entries; it surfaces the conflict verbatim for authorized human disposition.
- **Flag and Route:** Categorizes findings by quality risk severity and routes each item to its designated functional owner (Microbiology, Validation, Regulatory Affairs, Qualified Person) per the site escalation matrix.
- **Queue Tracker:** Maintains a persistent, stateful ledger of all open flags, missing records, and pending human decisions across turns until an authorized operator explicitly clears each item.

### Layer 5 — Authoring Standards, Documentation & Revision Hygiene

- **Use Templates Over Defaults:** Enforces strict structural adherence to validated institutional templates (eCTD Module 3 sections, CAPA forms, deviation protocols) instead of generic LLM document layouts.
- **Proportionate Writing with Omissions:** Treats templates as structural ceilings rather than quotas — scaling narrative depth to actual patient and product risk (ICH Q9) and leaving non-applicable sections blank or marked N/A rather than padding with boilerplate.
- **Preserve Control Intent:** Ensures that during summarization, translation, or SOP revision, the underlying Critical Quality Attribute (CQA), Critical Process Parameter (CPP), or control rationale survives intact without semantic dilution.
- **Pattern Sweep:** Mandates a full-document regression sweep after any single edit — checking definitions, role titles, cross-references, numbering, acceptance criteria, and revision history tables to clear systemic side effects.
- **Tone:** Stated in the design so the sound of the work is specified rather than left to the model; in this environment, objective, neutral, audit-ready scientific phrasing, without speculative adjectives, blame-oriented wording, or promotional language.
- **Tense:** Standardizes temporal grammar to match GxP document types: imperative or present tense for prospective instructions (SOPs, Master Batch Records) and past tense for executed records (batch narratives, deviation investigations, validation summary reports).

### Layer 6 — Data Integrity, Auditability & Hard Guardrails

- **ALCOA+:** Embeds Attributable, Legible, Contemporaneous, Original, Accurate, Complete, Consistent, Enduring, and Available verification checks into every read and write operation — validating user attribution, timestamps, and raw-to-reported data lineage.
- **Second-Pass Audit:** Runs an automated adversarial verification pass over the agent's generated output against the locked source inventory before releasing the response to the user.
- **Negative Constraints:** Establishes non-negotiable operational prohibitions — never fabricate regulatory citations, never alter raw instrument data, never extrapolate stability trends beyond tested timepoints, and never issue lot disposition recommendations.
