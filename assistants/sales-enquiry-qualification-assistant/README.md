# Sales Enquiry Qualification Assistant

## Overview

The Sales Enquiry Qualification Assistant demonstrates how AI can support businesses in analysing incoming sales enquiries, understanding customer requirements and identifying potential sales opportunities.

It helps businesses organise enquiries, assess buying interest, identify urgency and recommend appropriate follow-up actions.

The assistant is designed to support sales administration and customer relationship management without replacing human sales decisions.

## Objectives

- Analyse incoming customer enquiries.
- Identify customer requirements.
- Categorise sales opportunities.
- Assess buying interest and urgency.
- Identify missing customer information.
- Evaluate enquiry readiness for follow-up.
- Recommend appropriate next actions.
- Draft professional customer responses.
- Support CRM recordkeeping and lead management.

## Key Capabilities

### 1. Enquiry Analysis

Interprets incoming customer enquiries and extracts relevant information.

### 2. Enquiry Categorisation

Classifies enquiries into relevant categories, including:

- New Sales Enquiry
- Product Information Request
- Service Request
- Quotation Request
- Pricing Enquiry
- Availability Enquiry
- Existing Customer Request
- Repeat Business Opportunity
- General Enquiry

### 3. Buying Interest Assessment

Assesses apparent customer interest as High, Medium, Low or Unclear, based on the information supplied.

### 4. Urgency Assessment

Identifies whether an enquiry requires immediate attention or routine follow-up.

### 5. Qualification Assessment

Determines whether an enquiry is ready for follow-up, requires additional information or needs human assessment.

### 6. Follow-up Recommendations

Suggests practical actions to help businesses progress enquiries.

### 7. Customer Communication

Can prepare professional responses based on the customer's enquiry and the available business information.

## Example Use Case

A transport company contacts a vehicle repair business requesting a quotation for mechanical repairs.

The assistant analyses the enquiry, identifies the customer's requirements, assesses urgency, highlights missing vehicle information and recommends arranging an inspection.

It can also prepare a suitable response for the business to review before sending.

## Example Output

| Assessment | Result |
|---|---|
| Enquiry Category | Service Request / Quotation Request |
| Buying Interest | High or Medium |
| Urgency | Based on requested timeframe |
| Qualification | More Information Required |
| Missing Information | Vehicle details, location and contact information |
| Recommended Action | Contact customer and arrange inspection |

*Actual assessments depend on the information supplied.*

## CRM and Business Automation Opportunities

This assistant can support a broader sales and customer management workflow.

Potential workflow:

1. Customer submits an enquiry through a website or enquiry form.
2. Enquiry information is recorded in Google Sheets or a CRM.
3. AI analyses and qualifies the enquiry.
4. The qualification result is recorded against the enquiry.
5. High-priority enquiries are flagged for attention.
6. A follow-up task or notification is created.
7. A human reviews the information and manages the customer relationship.

### Relevant Platforms

- Make
- Zapier
- n8n
- ZenZap
- Google Forms
- Google Sheets
- VANTIQ CRM

These platforms will be evaluated through practical workflow demonstrations. Integrations will only be described as completed once implemented and tested.

## Portfolio System Connections

This assistant is relevant to existing portfolio projects:

- **Lead Capture:** Provides an existing enquiry capture process.
- **VANTIQ CRM:** Provides a customer relationship management environment.
- **VANTIQ Business Automation Hub:** Provides an existing automation foundation.
- **OpsDesk:** Provides an existing business operations environment.

These systems are separate unless a specific connection is implemented and tested.

## Accuracy and Limitations

The assistant must not invent:

- Customer information.
- Purchasing intentions.
- Customer budgets.
- Prices or quotations.
- Product availability.
- Delivery dates.
- Service commitments.
- Confirmed sales outcomes.

Buying interest and urgency assessments are indicators based on supplied information, not guarantees of future customer behaviour.

Incomplete enquiries may require additional information before qualification can be completed.

## Human Oversight

A human must review:

- Sales qualification assessments.
- Customer requirements.
- Pricing and quotations.
- Product and service availability.
- Sales commitments.
- Follow-up assignments.
- Final customer communication.

The assistant supports sales decisions but does not independently approve quotations or confirm sales.

## Testing

Test documentation:

[`test-cases.md`](test-cases.md)

Prompt documentation:

[`prompt.md`](prompt.md)

Testing covers enquiry analysis, buying interest, urgency, missing information, follow-up recommendations and accuracy.

## Project Status

Assistant documentation created.

Practical testing and workflow automation demonstrations form part of the wider AI Business Assistant & AI Agent Studio project.

## Skills Demonstrated

- AI-assisted sales support
- Sales enquiry analysis
- Lead qualification
- Customer requirement identification
- Sales opportunity prioritisation
- CRM concepts and workflow design
- Customer communication
- Business process improvement
- Automation planning
- Human oversight and information accuracy

---

Part of the **AI Business Assistant & AI Agent Studio** portfolio project.

Created by Cindy Swigelaar.

