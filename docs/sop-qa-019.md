# SOP-QA-019 — Use of Artificial Intelligence Tools in Regulated Activities (United States)

**Fictitious Labs Inc.** · Version 2.12 · Effective 2026-12-11 · Owner: Quality Assurance

## 1. Purpose

Establish the requirements for the use of artificial intelligence tools in regulated activities subject to United States Food and Drug Administration requirements, with controls proportionate to each tool's context of use and to the risk of its output.

## 2. Scope

Applies to all personnel at Fictitious Labs Inc., a US-based biologics organization manufacturing monoclonal antibody drug substance in the United States, who use, evaluate, approve, or oversee artificial intelligence tools that draft, check, summarize, or analyze content used in regulated records, submissions, or quality decisions, where the activity is governed by United States requirements.

Does not apply to artificial intelligence embedded in validated manufacturing or laboratory equipment, or analytical or predictive models whose output cannot be verified in full against primary source records. Such models are controlled under SOP-QA-018, Computer System Validation and Data Integrity.

Where an activity or a batch is also subject to European Union requirements, SOP-QA-051, Use of Artificial Intelligence Tools in Regulated Activities (European Union), takes precedence over this procedure.

FDA requirements govern the records and decisions these tools contribute to; they do not govern drafting or workflow assistance. The controls this procedure places on Category B tools are company policy, limited to the protection of data and the accountability of the person who verifies the output.

Each tool is assigned one of two categories by its context of use:

- **Category B — workflow assistance.** The tool drafts, formats, summarizes, or organizes content that a qualified person verifies in full against its sources before use, and the output does not itself determine a decision. Examples: drafting a deviation narrative from the facts provided; summarizing a record for review; reformatting content into a controlled template.
- **Category A — decision-affecting use.** The tool's output contributes to a quality or regulatory decision, or to record content that is relied on without full independent verification against its sources. Examples: a record check whose result is relied on in place of a full second-person verification; an analysis supporting a disposition or shelf-life decision; content prepared for a regulatory submission that will not be verified in full against its sources.

## 3. Responsibilities

- **Requester**
    - Request a Category A tool for a defined intended use.
    - Use a Category A tool only within its approved intended use.
    - Report out-of-scope use of a Category A tool to Quality Assurance.

- **Reviewer**
    - Review AI-assisted output before it contributes to a record or decision.
    - Be qualified on the underlying task under SOP-QA-005, Training and Qualification, including the competence to catch the tool's failure modes for that task.
    - Remain accountable for every record or decision the reviewed output contributes to.

- **System Owner**
    - Own the risk assessment, configuration, user support, and monitoring for each Category A tool.
    - Maintain its entry in the AI tool register.
    - Maintain the use log for each Category A tool (section 4.3).
    - Own the categorization of each tool under section 2.

- **Quality Assurance**
    - Oversee AI tool use under this procedure.
    - Approve each Category A tool for its intended use before use.
    - Accept residual risk for Category A tools.

- **Quality Assurance Manager**
    - The role defined in SOP-QA-006, Batch Record Review and Product Release. Accept any residual risk rated high (section 4.3).
    - Review monitoring outcomes.
    - Decide escalations.
    - May determine that a use is Category A.

## 4. Procedure

### 4.1 General requirements

1. Do not send GMP or confidential data to a service that has not been approved for that data.
2. An AI tool never makes a GMP decision autonomously.
3. Before AI-assisted output contributes to a record or decision, the Reviewer reviews the output.
4. The Reviewer must be qualified on the underlying task under SOP-QA-005, Training and Qualification — competent to catch the tool's failure modes for that task — and that qualification is documented in the training record.
5. The Reviewer remains accountable for every record or decision the output contributes to.

### 4.2 Category B — Workflow assistance

A Category B tool is not registered, individually risk-assessed, or approved before use, and no use log or source retention beyond SOP-QA-001 is required for its use.

1. A use that does not meet the Category B definition in section 2 is Category A.
2. The Reviewer works from the sources directly and remains accountable for the verified content under section 4.1.

### 4.3 Category A — Decision-affecting use

1. Select the tool for a defined regulated use. Selection considers:
    - Fit for the defined task;
    - Data handling — no GMP or confidential data is sent to a service not approved for it;
    - Sufficient transparency about the model and its limitations for the risk involved; and
    - Whether the tool's output can be verified by a qualified reviewer.
2. The Requester submits the proposed tool and intended use to Quality Assurance.
3. Before use, identify the intended use and the regulated records, submissions, or quality decisions the tool may affect.
4. The intended use, the permitted use, and the tool's category are documented in the tool's entry in the AI tool register in FL-EDMS, which is how users determine what a tool is approved for.
5. Use the tool only within its approved intended use, as recorded in the AI tool register.
6. A user who identifies a need outside the approved use stops.
7. A user who identifies a need outside the approved use reports the out-of-scope use or need to Quality Assurance the same business day.
8. Assess risks to product quality and patient protection using the quality risk management process of SOP-QA-009, Quality Risk Management, which identifies hazards, analyzes and evaluates associated risks, and considers risk controls.
9. Base the assessment on scientific knowledge and available evidence.
10. Make the level of effort, formality, and documentation proportionate to the risk, uncertainty, importance, and complexity of the decision.
11. Consider the strength and limitations of the information used in the assessment. Address the AI-specific assessment factors:
    - The tool's autonomy (what it does without human direction);
    - The sensitivity of the data it receives or produces;
    - The criticality of the output to a record or decision; and
    - How detectable the tool's failure modes are by a qualified reviewer.
12. Record relevant assumptions and uncertainty in the assessment record in FL-EDMS.
13. Evaluate proposed controls to determine whether they reduce risk to an acceptable level. Consider whether a control could introduce new risks or increase existing risks.
14. Reassess the risk with the controls in place, repeating steps 8 to 13.
15. Quality Assurance evaluates and accepts the residual risk against the acceptance criteria of SOP-QA-009; a residual risk rated high also requires QA Manager acceptance.
16. Do not use the tool for regulated work until it has been approved for its intended use.
17. Quality Assurance approves the tool for the assessed intended use when the assessment shows the residual risk is acceptable and the use controls of this procedure can be met.
18. The approval, the tool and its version, the System Owner, the permitted use, and the category are recorded in the AI tool register.
19. A change to the tool, its version, its intended use, or its category is made through SOP-QA-004, Change Control, and may require reassessment.
20. Ensure every AI-assisted record is traceable to the sources used to produce it.
21. The System Owner maintains a use log recording the tool, its version, the user, the date, and each record the output contributed to, sufficient to identify every record a given tool version has touched.
22. The register and the use log are maintained in FL-EDMS under SOP-QA-018, Computer System Validation and Data Integrity.
23. The sources used to produce the output are retained and linked to the record in FL-EDMS or the record's own system, under the retention requirements of SOP-QA-001, Good Documentation Practices.
24. If AI-assisted output is found in a record in error, the record is handled under SOP-QA-010, Handling of Deviations.
25. Quality Assurance reviews the tool at least annually — more often where the assessed risk is higher — and on a trigger: a model or version change, an error trend, an incident involving AI-assisted output, or a proposed new use.

### 4.4 Monitoring outcomes

1. The System Owner monitors each Category A tool's performance and errors in routine use.
2. Monitoring outcomes, including any reassessment and its conclusions, are documented in the tool's register entry and communicated to the tool's users.
3. Issues are escalated to Quality Assurance, and significant issues are inputs to management review under SOP-QA-008.

## 5. Records

AI use records, including the AI tool register, intended-use requests, Category A risk assessments (numbered and retained as quality risk assessment records under SOP-QA-009, Quality Risk Management) and residual-risk acceptances, approvals, use logs, reviewer qualification records, and monitoring and review records, retained in FL-EDMS under the retention requirements of SOP-QA-001, Good Documentation Practices.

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
