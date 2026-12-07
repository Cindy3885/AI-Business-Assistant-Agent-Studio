## Project Status & Development Handover

**Current status:** Temporarily paused — 7 December 2026  
**Reason for pause:** Gemini API returned HTTP 503 errors in both the AI Assistant Studio and Make. This appears to be a temporary service-capacity issue. The project has not been abandoned.

### 1. Project Overview

Project 4 demonstrates how AI assistants can support business operations, customer service, administration, decision-making and workflow automation.

The project combines:
- AI Assistant Studio
- Google Apps Script backend
- Google Gemini API
- Make for workflow automation
- Zapier as a secondary integration demonstration
- Zenzap for team communication

The aim is to demonstrate how AI assistants can work alongside existing business systems rather than replacing them.

**Live application:**  
https://cindy3885.github.io/AI-Business-Assistant-Agent-Studio/studio/

**GitHub repository:**  
https://github.com/Cindy3885/AI-Business-Assistant-Agent-Studio

### 2. Completed Work

- AI Assistant Studio created and published using GitHub Pages.
- Specialised business assistants and their prompt/test-case files added.
- Google Apps Script backend connected to Gemini.
- Gemini API key configured in Apps Script properties.
- Make custom webhook created and tested successfully.
- Webhook successfully receives customer complaint information.
- Google Sheets connection established in Make.
- Existing VANTIQ Business Automation Hub spreadsheet reused.
- Separate worksheet named `AI Complaint Register` created.
- Complaint information successfully added to Google Sheets through Make.
- Gemini Generate a Response module configured in Make.
- System instructions created for AI complaint analysis.
- JSON output format defined for structured AI results.
- JSON Parse module added and configured.
- Final Google Sheets Update a Row module configured to write the AI results back into the complaint register.

### 3. Current Make Workflow

The current scenario is configured in this order:

1. Custom Webhook
2. Google Sheets — Add a Row
3. Google Gemini AI — Generate a Response
4. Google Sheets — Update a Row
5. JSON — Parse JSON
6. Google Sheets — Update a Row

The final Google Sheets Update a Row module is intended to populate the AI-generated information in the original complaint record.

### 4. AI Complaint Register

The separate Google Sheets worksheet contains these columns:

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

The intended process is to retain the original complaint information and add AI-generated analysis and a suggested response.

### 5. Testing Results

| Component | Status |
|---|---|
| Make custom webhook | Successfully tested |
| Webhook data received | Successful |
| Google Sheets — Add a Row | Successfully tested |
| Gemini API in Make | HTTP 503 error |
| JSON Parse module | Configured, not successfully tested |
| Final Google Sheets update | Configured, not successfully verified |
| Complete end-to-end workflow | Still needs testing |

**Important:** The first test successfully created a complaint record in Google Sheets, but the Gemini module returned:

`HTTP 503 — Couldn't connect. This module is currently experiencing higher demand.`

Similar Gemini errors were experienced in the AI Assistant Studio.

This prevented the remaining workflow from completing.

![](1.png)
![](2.png)

### 6. Outstanding Work

When development resumes:

1. Retest Gemini in Make without changing the existing configuration unnecessarily.
2. Confirm whether Gemini can generate a response successfully.
3. Test whether the JSON output is valid and can be parsed.
4. Confirm the final Google Sheets Update a Row module populates all AI-generated fields correctly.
5. Verify that Review Status defaults to `Pending Review`.
6. Verify that Resolution Status defaults to `Open`.
7. Add and test the Date Received field.
8. Run a complete end-to-end complaint submission.
9. Check that the original complaint and AI-generated information appear in the correct row.
10. Document the completed workflow with screenshots and a practical demonstration.

### 7. Important Development Decisions

- Project 4 is paused, not abandoned.
- Do not rebuild the existing Studio or Make scenario.
- Do not change Gemini providers or API configurations without first reviewing the existing setup.
- Keep the project free-first and avoid unnecessary paid services.
- Reuse existing VANTIQ systems wherever practical.
- Make remains the primary workflow automation platform.
- Zapier remains a secondary integration demonstration.
- Zenzap remains part of the planned ecosystem.
- Zendesk is excluded from Project 4 and reserved for the separate Project 5 mini-project.
- Prioritise working demonstrations over unnecessary complexity.

### 8. Next Development Milestone

**Goal:** Complete and demonstrate one working AI-assisted customer complaint workflow.

Expected result:

A customer complaint enters through a webhook, is recorded in Google Sheets, analysed by Gemini, converted into structured information, and written back to the complaint register with a suggested response awaiting human approval.

The workflow must be tested successfully before it is described as fully operational.

---

**Last development update: 7 December 2026**

Project 4 is on hold while Gemini availability is unreliable. Development will resume from the outstanding work listed above.
