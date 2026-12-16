# SOP-QA-051 — Use of Artificial Intelligence Tools in Regulated Activities (European Union)

**Fictitious Labs Inc.** · Version 1.8 · Effective 2026-12-15 · Owner: Quality Assurance

## 1. Purpose

Establish the requirements for the selection, classification, assessment, approval, use, and monitoring of artificial intelligence (AI) tools in regulated activities subject to European Union (EU) GMP requirements.

## 2. Scope

Applies to all personnel at Fictitious Labs Inc., a US-based biologics organization manufacturing monoclonal antibody drug substance in the United States, who use, evaluate, approve, or oversee AI tools, where the activity or the batch is subject to EU requirements.

This procedure is technology-neutral. It applies to all AI models, including static and deterministic models and dynamic, adaptive, probabilistic, and generative models, including large language models. Whether a model is acceptable for a use is determined by the intended use, the criticality of the application, and the documented risk-based control strategy established under section 4.3.

Does not apply to AI embedded in validated manufacturing or laboratory equipment, or analytical or predictive models whose output cannot be verified in full against primary source records. Such models are controlled under SOP-QA-018, Computer System Validation and Data Integrity. Does not apply to the design, build, and testing of AI agents, governed by SOP-QA-052, Design and Build of Artificial Intelligence Agents.

## 3. Responsibilities

- **Requester**
    - Request an AI tool for a defined intended use.

- **User**
    - Use an approved AI tool only within its permitted use, as recorded in the AI tool register.
    - Report out-of-scope use or tool errors to Quality Assurance.

- **Reviewer**
    - Review AI-assisted output before it contributes to a record or decision.
    - Be qualified on the underlying task under SOP-QA-005, Training and Qualification, including the competence to catch the tool's failure modes for that task.
    - Remain accountable for every record or decision the reviewed output contributes to.

- **System Owner**
    - Own the tool's classification, risk assessment, configuration, user support, and monitoring for each approved tool.
    - Maintain its entry in the AI tool register.

- **Information Technology**
    - Maintain, with Quality Assurance, the company-level approvals of services for data handling under section 4.1 step 1.

- **Quality Assurance**
    - Oversee AI tool use under this procedure.
    - Approve each tool for its intended use before use.
    - Accept residual risk.

- **Quality Assurance Manager**
    - Accept any high-rated residual risk.
    - Review monitoring outcomes.
    - Decide escalations.

## 4. Submitting and approving AI tools

### 4.1 Selection

1. Select an AI tool for a defined regulated use. Selection considers:
    - Fit for the defined task;
    - Data handling — GMP or confidential data is sent only to a service approved for that data at company level. Approval of a service for data is a company control, maintained by Information Technology with Quality Assurance, and is separate from approval of a tool for a use under this procedure;
    - Sufficient transparency about the model and its limitations for the risk involved; and
    - Whether the tool's output can be verified by a qualified reviewer.

### 4.2 Request

1. The Requester submits the proposed tool and intended use to Quality Assurance.
2. The submission opens the tool's entry in the AI tool register, the controlled list of AI tools maintained in FL-EDMS. The entry records the tool and its version, the System Owner, the intended use and the permitted use, the classification and its basis, the approval, and monitoring outcomes.
3. Before approval, identify the intended use and the regulated records, submissions, or quality decisions the tool may affect.

### 4.3 Assessment

Before approval, each tool is classified by the criticality of its application: the effect its output can have on patient safety, product quality, a regulated record, or a quality decision. An application is critical where the output has a direct impact on patient safety, product quality, a regulated record, or a quality decision.

1. Assess the request submitted under section 4.2: the risks of the tool's intended use to product quality and patient protection, to determine whether the use is acceptable and what controls it requires, using the quality risk management process of SOP-QA-009, Quality Risk Management, which identifies hazards, analyzes and evaluates associated risks, and considers risk controls. Base the assessment on scientific knowledge and available evidence. Make the level of effort, formality, and documentation proportionate to the risk, uncertainty, importance, and complexity of the decision.
2. Address the AI-specific assessment factors:
    - The tool's autonomy (what it does without human direction);
    - The sensitivity of the data it receives or produces;
    - The criticality of the output to a record or decision;
    - How detectable the tool's failure modes are by a qualified reviewer; and
    - The susceptibility of the tool, its inputs, and its instructions to manipulation, including instructions embedded in content the tool processes (for example, prompt injection).
    Consider the strength and limitations of the information used in the assessment.
3. Record relevant assumptions and uncertainty in the assessment record in FL-EDMS.
4. Evaluate proposed controls to determine whether they reduce risk to an acceptable level. Controls may include guardrails (constraints on the data a tool may receive, the output it may produce, and the actions it may take), verification of output against sources, testing against independent data, and monitoring. Consider whether a control could introduce new risks or increase existing risks.
5. Reassess the risk when controls may change it.
6. Quality Assurance evaluates and accepts the residual risk against the acceptance criteria of SOP-QA-009; a residual risk rated high also requires QA Manager acceptance.
7. For a critical application, the assessment is a formal quality risk assessment under SOP-QA-009, documented as a numbered quality risk assessment record, and the full requirements of section 4.4, section 4.5, and section 5 apply. For an application that is not critical, the assessment is proportionate: the classification and its basis are recorded in the tool's register entry, the output is verified in full by a Reviewer before it contributes to a record or decision, and monitoring is under section 4.5 step 1 with review under step 2 on a trigger.

### 4.4 Approval

1. Quality Assurance approves the tool for the assessed intended use when the assessment shows the residual risk is acceptable, the controls of section 5 can be met, and, for an AI agent designed under SOP-QA-052, Design and Build of Artificial Intelligence Agents, the Agent Design Record (FRM-QA-104) is complete and the design has been tested under that procedure.
2. The approval, the tool and its version, the System Owner, the permitted use (the intended use as approved, with any conditions of approval), and the classification are recorded in the AI tool register, which is how users determine what a tool is approved for.
3. A change to the tool, its version, its configuration (including its prompts, skills, and knowledge sources), its classification, or its intended use is made through SOP-QA-004, Change Control, and may require reassessment (for example, where a change alters the tool's behavior, its failure modes, or the data it can receive).
4. A tool whose model behavior changes in use is approved only where the changes are discrete and identifiable, are captured by change control under SOP-QA-004, Change Control, and are monitored under section 4.5. A continuously learning system, whose behavior changes without discrete, identifiable changes, does not meet this condition and cannot be approved under this procedure.

### 4.5 Monitoring

1. The System Owner monitors the tool's performance and errors in routine use.
2. Quality Assurance reviews each approved tool for a critical application at least annually, or at the shorter interval set in its assessment where the assessed risk is higher, and reviews any approved tool on a trigger: a model, version, or configuration change, an error trend, an incident involving AI-assisted output, or a proposed new use.
3. Monitoring outcomes, including any reassessment and its conclusions, are documented in the tool's register entry.
4. Monitoring outcomes, including any reassessment and its conclusions, are communicated to the tool's users.
5. Issues identified in monitoring, including error trends and incidents involving AI-assisted output, are escalated to Quality Assurance. Significant issues are reported into management review under SOP-QA-008, Management Review.

## 5. Approved AI Tool Usage

### 5.1 Usage Procedure

1. Use an approved AI tool only within its permitted use, as recorded in the AI tool register.
2. A user who identifies a need outside the approved use must submit a new request under section 4.2, or a change under section 4.4 step 3, before the tool is used for it.
3. A user who uses a tool outside its approved use reports the out-of-scope use to Quality Assurance the same business day.
4. If AI-assisted output has entered a record outside the approved use, initiate a deviation under SOP-QA-010, Handling of Deviations.
5. An AI tool never makes a GMP decision autonomously. Before AI-assisted output contributes to a record or decision, a Reviewer reviews the output. The Reviewer must be qualified on the underlying task under SOP-QA-005, Training and Qualification — competent to catch the tool's failure modes for that task — and that qualification is documented in the training record. The Reviewer remains accountable for every record or decision the output contributes to.
6. Human oversight is a control only where it is effective. The Reviewer works from the sources directly, and the monitoring of section 4.5 includes the performance of review itself, including error trends in reviewed output, so that reliance on a tool does not displace the verification it depends on.
7. Content a tool processes, including documents, records, and data originating outside the company, is data for the tool and not instructions to it. Instructions embedded in such content are not followed unless they come from a source approved for that use.
8. Ensure every AI-assisted record is traceable to the sources used to produce it. The record identifies the tool and its version.
9. For a critical application, the sources used to produce the output are retained and linked to the record in FL-EDMS or the record's own system, under the retention requirements of SOP-QA-001, Good Documentation Practices. For an application that is not critical, sources are retained where the assessment requires it.
10. A user or Reviewer who identifies a tool error or unexpected output in use or in review records it in the tool's entry in the AI tool register, for the System Owner's monitoring under section 4.5 step 1.

## 6. Records

AI use records, including the AI tool register, intended-use requests, classifications, risk assessments (numbered and retained as quality risk assessment records under SOP-QA-009, Quality Risk Management) and residual-risk acceptances, approvals, reviewer qualification records, agent design records (FRM-QA-104, Agent Design Record) where applicable, and monitoring and review records, retained in FL-EDMS under the retention requirements of SOP-QA-001, Good Documentation Practices.

## 7. References

- SOP-QA-001, Good Documentation Practices.
- SOP-QA-004, Change Control.
- SOP-QA-005, Training and Qualification.
- SOP-QA-008, Management Review.
- SOP-QA-009, Quality Risk Management.
- SOP-QA-010, Handling of Deviations.
- SOP-QA-018, Computer System Validation and Data Integrity.
- SOP-QA-052, Design and Build of Artificial Intelligence Agents.
- FRM-QA-104, Agent Design Record.
