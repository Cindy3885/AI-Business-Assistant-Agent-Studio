
# AI Business Assistant Studio & Workflow Automation

## Project Overview

This project demonstrates how specialised AI assistants can support business operations, customer service, administration, complaint handling and business decision-making.

The project combines an AI Assistant Studio with a backend powered by Google Apps Script and GroqCloud, alongside Make workflow automation and Google Sheets for structured business information management.

The objective is to demonstrate how AI assistants can work alongside existing business systems, helping organisations improve processes, organise information and support more consistent decision-making.

**Live application:**  
https://cindy3885.github.io/AI-Business-Assistant-Agent-Studio/studio/

**GitHub repository:**  
https://github.com/Cindy3885/AI-Business-Assistant-Agent-Studio

---

## 1. Project Architecture

The project consists of several components:

| Component | Purpose |
|---|---|
| AI Assistant Studio | Provides access to specialised business assistants |
| GitHub Pages | Hosts the Studio frontend |
| Google Apps Script | Handles backend requests and connects the Studio to the AI model |
| GroqCloud | Provides AI-generated responses using `openai/gpt-oss-20b` |
| Make | Handles AI-assisted complaint processing and workflow automation |
| Google Sheets | Stores complaint information and AI-generated analysis |
| Zapier | Planned secondary integration demonstration |
| Zenzap | Planned team communication integration |

The existing VANTIQ Business Automation Hub spreadsheet was reused rather than creating another separate spreadsheet.

---

## 2. AI Assistant Studio

The Studio contains ten specialised business assistants, each designed around a different business function.

The assistants use individual instruction prompts to guide their responses.

The ten assistants cover:

1. Business Operations
2. Customer Service
3. Customer Complaint Categorisation
4. Email & Document Drafting
5. Supplier Communication
6. Meeting & Task Summary
7. Business Problem Identification
8. Business Procedure & Policy
9. Sales Enquiry Qualification
10. Business Information & Knowledge

The Studio retrieves the relevant assistant instructions from the GitHub repository and sends the request to the backend for AI processing.

### Screenshots

**AI Assistant Studio — Ten Specialised Assistants**

![Ten AI Assistants](10_ai_assistants.png)

**Example AI Assistant Response**

![AI Assistant Response](ai_assistant_response.png)

---

## 3. Backend Development — Google Apps Script & GroqCloud

The original Studio backend was developed using Google Apps Script and the Google Gemini API.

However, repeated Gemini API HTTP 503 errors prevented reliable testing and interrupted development.

Rather than abandoning the project or rebuilding the Studio, an alternative AI provider was investigated.

The backend was subsequently migrated from Gemini to GroqCloud.

### Updated backend configuration

- Backend: Google Apps Script
- AI provider: GroqCloud
- Model: `openai/gpt-oss-20b`
- API integration: Groq Chat Completions API
- Assistant instructions: Retrieved from GitHub
- Response handling: JSON response returned to the Studio

The existing backend functionality was retained, including assistant prompt retrieval, request validation and usage limits.

Following the migration, the Studio successfully generated responses using the new backend.

### Development decision

This migration demonstrates practical troubleshooting, evaluating alternative technology providers and adapting an existing integration without rebuilding the application.

---

## 4. Make — AI-Assisted Complaint Workflow

A separate Make scenario was developed to demonstrate how AI can be incorporated into a business complaint-handling process.

The workflow receives complaint information through a custom webhook, records the original information, sends the complaint to GroqCloud for analysis, processes the structured response and updates the original Google Sheets record.

### Workflow configuration

The scenario consists of six modules:

1. Custom Webhook — receives complaint information.
2. Google Sheets — Add a Row — creates the initial complaint record.
3. GroqCloud — Generate a Response — analyses the complaint.
4. Google Sheets — Update a Row — updates the original record with the AI response.
5. JSON — Parse JSON — extracts the structured AI-generated fields.
6. Google Sheets — Update a Row — writes the processed information into the complaint register.

**AI model:** `openai/gpt-oss-20b`

### AI analysis fields

The AI is instructed to return structured information containing:

- Complaint category
- Urgency
- AI summary
- Suggested customer response
- Recommended next action

The workflow also maintains review and resolution statuses so that AI-generated recommendations can be reviewed by a person.

### Make workflow screenshot

![Make Scenario](make_scenario.png)

---

## 5. Google Sheets — AI Complaint Register

The existing VANTIQ Business Automation Hub spreadsheet was reused.

A separate worksheet named `AI Complaint Register` was created to store complaint information and the resulting AI analysis.

### Register fields

- Date Received
- Customer Name
- Email Address
- Complaint Details
- Complaint Category
- Urgency
- AI Summary
- Suggested Response
- Review Status
- Resolution Status

The workflow retains the original complaint information and adds the AI-generated analysis to the corresponding record.

### Human review

The AI-generated response is a recommendation rather than an automatically approved customer communication.

The register includes:

- Review Status: `Pending Review`
- Resolution Status: `Open`

This demonstrates a human-review approach to AI-assisted business processes.

### Screenshots

**AI Complaint Register — Original Complaint Information**

![AI Complaint Register 1](ai_complaint_register_1.png)

**AI Complaint Register — AI-Generated Analysis**

![AI Complaint Register 2](ai_complaint_register_2.png)

---

## 6. Gemini Troubleshooting & Technology Migration

An important part of this project was identifying and resolving an integration problem.

During development, the Gemini API repeatedly returned HTTP 503 errors in both the AI Assistant Studio and Make.

The errors prevented reliable AI response generation and stopped the complaint workflow from completing its intended process.

### Initial issue

The Make Gemini module returned:

`HTTP 503 — Couldn't connect. This module is currently experiencing higher demand.`

Similar errors were experienced when testing the Gemini-powered Studio backend.

The initial Google Sheets webhook and complaint-recording functionality worked, but the AI processing stage could not be reliably completed.

### Troubleshooting evidence

The following screenshots document the original Gemini integration errors.

**Original Gemini testing — Screenshot 1**

![Gemini Troubleshooting 1](1.png)

**Original Gemini testing — Screenshot 2**

![Gemini Troubleshooting 2](2.png)

### Alternative solution

Instead of abandoning the project, an alternative AI provider was investigated.

The decision was made to migrate the AI integrations to GroqCloud using the `openai/gpt-oss-20b` model.

The migration involved:

1. Replacing the Gemini API integration in Google Apps Script.
2. Updating the backend to use the GroqCloud Chat Completions API.
3. Updating the Make AI module to use GroqCloud.
4. Retaining the existing complaint webhook and Google Sheets structure.
5. Testing the new AI processing and structured JSON output.
6. Confirming that the AI-generated information was successfully written back to the complaint register.

### Outcome

The alternative integration worked.

The Studio successfully generated responses through its updated backend, and the Make complaint workflow successfully processed a test complaint and populated the Google Sheets register.

This demonstrates the ability to troubleshoot integration failures, evaluate alternative providers and adapt an existing technical solution.

---

## 7. Testing & Development Results

| Component | Result |
|---|---|
| AI Assistant Studio | Working |
| Ten specialised assistant configurations | Created |
| Google Apps Script backend | Migrated to GroqCloud |
| GroqCloud Studio integration | Successfully tested |
| Customer Service Assistant | Successfully tested |
| Business Operations Assistant | Successfully tested |
| Supplier Communication Assistant | Successfully tested |
| Make custom webhook | Successfully tested |
| GroqCloud in Make | Successfully tested |
| JSON response processing | Successfully tested |
| Google Sheets complaint register | Successfully tested |
| AI-generated complaint analysis | Successfully recorded |
| Human review status | Recorded as Pending Review |
| Complete complaint workflow | Successfully tested |
| Studio-to-Google Sheets activity logging | Not yet implemented |
| Zapier integration | Planned |
| Zenzap integration | Planned |

---

## 8. Current Project Status

**Status: Core AI Assistant Studio and AI Complaint Workflow operational. Further integration work outstanding.**

The project has progressed beyond the original Gemini integration difficulties.

Two working demonstrations are now available:

**1. AI Assistant Studio**

A published application containing ten specialised business assistants, connected to a Google Apps Script backend and GroqCloud.

**2. AI-Assisted Complaint Workflow**

A Make automation that receives customer complaints, processes them using GroqCloud, structures the results and records the analysis in Google Sheets.

These are separate working components at present. Studio conversations are not yet automatically written to the Google Sheets complaint register.

---

## 9. Outstanding Development

The next development milestones are:

1. Connect the AI Assistant Studio to an activity register in the existing VANTIQ Business Automation Hub spreadsheet.
2. Capture assistant selection, user requests, generated responses and review status.
3. Explore Make automation triggered by new assistant activity records.
4. Demonstrate a secondary integration using Zapier.
5. Explore Zenzap for team communication and workflow notifications.
6. Complete testing of the remaining specialised assistants.
7. Capture final integration evidence and document the completed architecture.

### Development decisions

- Keep the project free-first wherever possible.
- Reuse existing applications, spreadsheets and infrastructure.
- Make remains the primary workflow automation platform.
- Zapier remains a secondary integration demonstration.
- GroqCloud is the current AI provider.
- Avoid rebuilding working components unnecessarily.
- Maintain human review of AI-generated business recommendations.
- Zendesk is excluded from Project 4 and is reserved for the separate Project 5 mini-project.

---

## 10. Skills Demonstrated

- AI assistant design and configuration
- Prompt engineering and specialised assistant instructions
- AI API integration
- Google Apps Script backend development
- GitHub Pages application deployment
- Make workflow automation
- Webhook configuration and testing
- GroqCloud integration
- JSON response processing
- Google Sheets integration and data management
- Business complaint categorisation
- AI-assisted customer service
- Human-in-the-loop workflow design
- API troubleshooting and provider migration
- Technology evaluation and problem-solving

---

**Last development update: 7 December 2026**
