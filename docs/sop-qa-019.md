# SOP-QA-019 — Use of Artificial Intelligence Tools in Regulated Activities (United States)

**Fictitious Labs Inc.** · Version 2.5 · Effective 2026-12-10 · Owner: Quality Assurance

## 1. Purpose

Establish the requirements for the selection, assessment, approval, use, and monitoring of artificial intelligence tools in regulated activities subject to United States Food and Drug Administration requirements, with controls proportionate to each tool's context of use and to the risk of its output.

## 2. Scope

Applies to all personnel at Fictitious Labs Inc., a US-based biologics organization manufacturing monoclonal antibody drug substance in the United States, who use, evaluate, approve, or oversee artificial intelligence tools that draft, check, summarize, or analyze content used in regulated records, submissions, or quality decisions, where the activity is governed by United States requirements, in the following functions: Quality Assurance, Quality Control laboratory.

Does not cover artificial intelligence embedded in validated manufacturing or laboratory equipment, or analytical or predictive models whose output cannot be verified in full against primary source records. Such models are controlled under SOP-QA-018, Computer System Validation and Data Integrity. Does not cover software features that do not touch regulated records or decisions.

Where an activity or a batch is also subject to European Union requirements, SOP-QA-051, Use of Artificial Intelligence Tools in Regulated Activities (European Union), takes precedence over this procedure for that activity or batch.

Each tool is assigned one of two categories by its context of use:

- **Category B — workflow assistance.** The tool drafts, formats, summarizes, or organizes content that a qualified person verifies in full against its sources before use, and the output does not itself determine a decision.
- **Category A — decision-affecting use.** The tool's output contributes to a quality or regulatory decision, or to record content that is relied on without full independent verification against its sources.

## 3. Responsibilities

- **Requester**
  - Request an AI tool for a defined intended use.
  - Use approved tools only within their approved intended use.
  - Report out-of-scope use or tool errors to Quality Assurance.

- **System Owner**
  - Own the tool's risk assessment, configuration, user support, and monitoring for each approved tool.
  - Maintain its entry in the AI tool register.
  - Maintain the use log for each Category A tool (section 4.4).
  - Assign the tool's category under section 2 and record the basis for the assignment.

- **Quality Assurance**
  - Oversee AI tool use under this procedure.
  - Approve each Category A tool for its intended use before use.
  - Accept residual risk for Category A tools.

- **Quality Assurance Manager**
  - The role defined in SOP-QA-006, Batch Record Review and Product Release. Accept any residual risk rated high (section 4.4).
  - Review monitoring outcomes.
  - Decide escalations.
  - May reclassify any Category B tool to Category A.

## 4. Procedure

### 4.1 Selection

1. Select an AI tool for a defined regulated use. Selection considers:
   - Fit for the defined task;
   - Data handling — no GMP or confidential data is sent to a service not approved for it;
   - Sufficient transparency about the model and its limitations for the risk involved; and
   - Whether the tool's output can be verified by a qualified reviewer.
2. The Requester submits the proposed tool and intended use to Quality Assurance.
3. Before use, identify the intended use and the regulated records, submissions, or quality decisions the tool may affect.
4. The intended use, the permitted use, and the tool's category are documented in the tool's entry in the AI tool register in FL-EDMS, which is how users determine what a tool is approved for.

### 4.2 General requirements

1. Use an approved AI tool only within its approved intended use, as recorded in the AI tool register.
2. A user who identifies a need outside the approved use stops.
3. A user who identifies a need outside the approved use reports the out-of-scope use or need to Quality Assurance the same business day.
4. If an AI-assisted output has already entered a record outside the approved use, the record is handled under SOP-QA-010, Handling of Deviations.
5. An AI tool never makes a GMP decision autonomously. Before AI-assisted output contributes to a record or decision, a person whose qualification to review AI-assisted output has been established reviews the output. The reviewer must be qualified on the underlying task under SOP-QA-005, Training and Qualification — competent to catch the tool's failure modes for that task — and that qualification is documented in the training record. The reviewer remains accountable for every record or decision the output contributes to.
6. A change to the tool, its version, its intended use, or its category is made through SOP-QA-004, Change Control, and may require reassessment.

### 4.3 Category B — Workflow assistance

1. For a Category B tool, no individual documented risk assessment is required. The System Owner confirms that the use meets the Category B definition in section 2 and records the basis in the register entry. A use that does not meet the Category B definition is Category A.
2. A Category B tool is recorded in the AI tool register by the System Owner before use; individual Quality Assurance approval is not required.
3. For a Category B tool, no use log and no source retention beyond SOP-QA-001 is required. The person who verifies the output works from the sources directly and remains accountable for the verified content under section 4.2.
4. A Category B tool is reviewed on a trigger: a model or version change, an error trend, an incident involving AI-assisted output, or a proposed new use. No periodic review is required.

### 4.4 Category A — Decision-affecting use

1. For a Category A tool, assess risks to product quality and patient protection using the quality risk management process of SOP-QA-009, Quality Risk Management, which identifies hazards, analyzes and evaluates associated risks, and considers risk controls. Base the assessment on scientific knowledge and available evidence. Make the level of effort, formality, and documentation proportionate to the risk, uncertainty, importance, and complexity of the decision.
2. Address the AI-specific assessment factors: the tool's autonomy (what it does without human direction); the sensitivity of the data it receives or produces; the criticality of the output to a record or decision; and how detectable the tool's failure modes are by a qualified reviewer. Consider the strength and limitations of the information used in the assessment.
3. Record relevant assumptions and uncertainty in the assessment record in FL-EDMS.
4. Evaluate proposed controls to determine whether they reduce risk to an acceptable level. Consider whether a control could introduce new risks or increase existing risks.
5. Reassess the risk when controls may change it.
6. Quality Assurance evaluates and accepts the residual risk against the acceptance criteria of SOP-QA-009; a residual risk rated high also requires QA Manager acceptance.
7. Do not use a Category A tool for regulated work until it has been approved for its intended use.
8. Quality Assurance approves the Category A tool for the assessed intended use when the assessment shows the residual risk is acceptable and the use controls of this procedure can be met.
9. The approval, the tool and its version, the System Owner, the permitted use, and the category are recorded in the AI tool register.
10. For a Category A tool, ensure every AI-assisted record is traceable to the sources used to produce it. The System Owner maintains a use log recording the tool, its version, the user, the date, and each record the output contributed to, sufficient to identify every record a given tool version has touched. The register and the use log are maintained in FL-EDMS under SOP-QA-018, Computer System Validation and Data Integrity. The sources used to produce the output are retained and linked to the record in FL-EDMS or the record's own system, under the retention requirements of SOP-QA-001, Good Documentation Practices.
11. Quality Assurance reviews each Category A tool at least annually — more often where the assessed risk is higher — and on a trigger: a model or version change, an error trend, an incident involving AI-assisted output, or a proposed new use.

### 4.5 Monitoring outcomes

1. The System Owner monitors each tool's performance and errors in routine use.
2. Monitoring outcomes, including any reassessment and its conclusions, are documented in the tool's register entry.
3. Monitoring outcomes, including any reassessment and its conclusions, are communicated to the tool's users.
4. Issues are escalated to Quality Assurance, and significant issues are inputs to management review under SOP-QA-008.

## 5. Records

AI use records, including the AI tool register, intended-use requests, category assignments, Category A risk assessments and residual-risk acceptances, approvals, use logs, reviewer qualification records, and monitoring and review records, retained in FL-EDMS under the retention requirements of SOP-QA-001, Good Documentation Practices.

## 6. References

- SOP-QA-001, Good Documentation Practices.
- SOP-QA-004, Change Control.
- SOP-QA-005, Training and Qualification.
- SOP-QA-006, Batch Record Review and Product Release.
- SOP-QA-008, Management Review.
- SOP-QA-009, Quality Risk Management.
- SOP-QA-010, Handling of Deviations.
- SOP-QA-018, Computer System Validation and Data Integrity.
- SOP-QA-051, Use of Artificial Intelligence Tools in Regulated Activities (European Union).
