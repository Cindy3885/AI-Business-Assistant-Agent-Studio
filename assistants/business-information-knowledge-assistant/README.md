# Business Information & Knowledge Assistant

## Overview

The Business Information & Knowledge Assistant demonstrates how AI can help businesses organise, retrieve and understand internal information.

Businesses often store important information across policies, procedures, manuals, spreadsheets, FAQs and other documents.

Finding the correct information can be time-consuming, particularly when employees do not know where a document is stored or which version is current.

This assistant demonstrates how AI can make business knowledge easier to access while maintaining accuracy, source transparency and human oversight.

## Objectives

- Help employees find relevant business information.
- Answer questions using supplied company documents.
- Summarise policies and procedures.
- Explain internal business processes.
- Identify relevant document sections.
- Highlight missing information.
- Identify conflicting instructions.
- Flag potentially outdated documents.
- Recommend appropriate next steps.
- Support business knowledge management.

## Key Capabilities

### 1. Business Information Retrieval

Finds relevant information within supplied business documents and knowledge resources.

### 2. Question Answering

Answers employee questions using available and approved information.

### 3. Document Summarisation

Summarises procedures, policies, manuals and other business information.

### 4. Source Identification

Identifies the source document and relevant section or page where available.

### 5. Missing Information Detection

Recognises when the supplied information does not answer a question completely.

### 6. Conflict Identification

Highlights conflicting instructions across different documents.

### 7. Document Review Awareness

Identifies missing version information, absent review dates and potentially outdated documentation.

## Example Use Case

An employee in a vehicle repair business wants to know what to do when a supplier delivers an incorrect replacement part.

Instead of searching through several documents, the employee asks the assistant.

The assistant retrieves the relevant supplied procedure, summarises the required steps, identifies the source and highlights any information that still requires confirmation.

## Example Output

| Area | Example Result |
|---|---|
| Question | What happens when an incorrect part arrives? |
| Source | Vehicle Parts Receiving Procedure |
| Answer | Check the delivery, identify the discrepancy and notify the responsible person |
| Missing Information | Specific escalation contact not supplied |
| Recommended Action | Confirm the correct contact if necessary |
| Human Review | Required where instructions are unclear |

*Actual answers depend on the documents and information supplied.*

## Knowledge Management Opportunities

This assistant can support the development of a central business knowledge environment.

Potential applications include:

- Searchable company document libraries.
- Internal FAQ systems.
- Standard operating procedure libraries.
- Employee information resources.
- Supplier reference databases.
- Customer service knowledge bases.
- Training and onboarding resources.
- Document version management.

## Business Automation Opportunities

Knowledge management can also be supported through workflow automation.

Examples include:

1. An employee submits a new business document.
2. The document is added to a central information library.
3. Relevant information is categorised.
4. A responsible person receives an approval request.
5. Approved documents become available for reference.
6. Review reminders are generated when documents approach their review dates.

### Relevant Platforms

- Make
- Zapier
- n8n
- ZenZap
- Google Drive
- Google Sheets

These platforms will be explored through practical workflow demonstrations. Integrations will only be described as completed once implemented and tested.

## Accuracy and Limitations

The assistant relies on information that has been supplied and made available to it.

It cannot automatically access company documents, private systems or internal databases unless the relevant access or integration has been implemented.

It must not invent:

- Company policies.
- Internal procedures.
- Approval requirements.
- Employee responsibilities.
- Legal or regulatory requirements.
- Safety instructions.
- Document versions.
- Review dates.
- Source references.

If information cannot be found, the assistant must say so.

If documents conflict, it must identify the conflict rather than independently decide which instruction is correct.

## Human Oversight

Human review is required when:

- Documents contain conflicting instructions.
- Information is incomplete.
- Documents may be outdated.
- Policies require interpretation.
- Legal or regulatory matters are involved.
- Safety instructions require confirmation.
- Management approval is necessary.

## Testing

Test documentation:

[`test-cases.md`](test-cases.md)

Prompt documentation:

[`prompt.md`](prompt.md)

Testing covers information retrieval, source identification, missing information, conflicting documents and document accuracy.

## Project Status

Assistant documentation created.

Practical testing and workflow automation demonstrations form part of the wider AI Business Assistant & AI Agent Studio project.

## Skills Demonstrated

- AI-assisted knowledge management
- Business information retrieval
- Document analysis
- Procedure and policy interpretation
- Information organisation
- Source verification
- Accuracy and quality control
- Workflow design
- Business process improvement
- Automation planning
- Human oversight

---

Part of the **AI Business Assistant & AI Agent Studio** portfolio project.

Created by Cindy Swigelaar.
