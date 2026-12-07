# AI Business Assistant & AI Agent Studio

A practical AI assistant studio designed to support everyday business operations, communication, administration and decision-making.

The project brings together a collection of specialised business assistants, each with its own instructions, capabilities and test cases. Users can select an assistant, submit a business-related request and receive an AI-generated response.

## Live Studio

**[Open the AI Business Assistant Studio](https://cindy3885.github.io/AI-Business-Assistant-Agent-Studio/studio/)**

The Studio provides a central interface for accessing and using the available business assistants.

## Project Overview

Small businesses often spend significant time handling repetitive administrative tasks, responding to enquiries, managing customer communication and organising information.

This project explores how AI assistants can help simplify these activities, improve consistency and support more efficient business processes.

Rather than relying on one general-purpose assistant, the Studio uses specialised assistants designed for different business functions.

## Available AI Assistants

The Studio currently includes ten specialised assistants:

1. **Business Operations Assistant** – Supports operational planning, process improvement and everyday business activities.
2. **Customer Service Response Assistant** – Helps prepare professional and appropriate customer responses.
3. **Customer Complaint Categorisation Assistant** – Identifies complaint categories, issues and appropriate next steps.
4. **Email & Document Drafting Assistant** – Helps draft and structure business correspondence and documents.
5. **Supplier Communication Assistant** – Supports supplier enquiries, follow-ups and professional communication.
6. **Meeting & Task Summary Assistant** – Organises meeting notes, actions, responsibilities and follow-ups.
7. **Business Problem Identification Assistant** – Helps identify operational problems and potential areas for improvement.
8. **Business Procedure & Policy Assistant** – Supports the drafting and organisation of business procedures and policies.
9. **Sales Enquiry Qualification Assistant** – Helps assess incoming sales enquiries and identify relevant information.
10. **Business Information & Knowledge Assistant** – Helps organise and interpret business information.

Each assistant has its own prompt and supporting documentation.

## How the Studio Works

1. The user opens the Studio.
2. The available assistants are loaded from the GitHub repository.
3. The user selects an assistant.
4. The Studio retrieves the corresponding assistant prompt.
5. The user submits a business-related request.
6. The request and prompt are sent to the backend.
7. The backend connects to Gemini to generate a response.
8. The generated response is displayed in the Studio and can be copied.

## Technology & Tools

- **HTML** – Studio interface and structure.
- **CSS** – Layout and styling.
- **JavaScript** – Application logic and interaction.
- **GitHub** – Source code, assistant documentation and version control.
- **GitHub Pages** – Hosting the Studio.
- **Google Apps Script** – Backend request handling.
- **Google Gemini** – AI response generation.

The project uses a lightweight web-based structure and free development and hosting tools.

## Repository Structure

```text
AI-Business-Assistant-Agent-Studio/
│
├── assistants/
│   ├── business-operations-assistants/
│   ├── customer-service-response-assistant/
│   ├── customer-complaint-categorisation-assistant/
│   ├── email-document-drafting-assistant/
│   ├── supplier-communication-assistant/
│   ├── meeting-task-summary-assistant/
│   ├── business-problem-identification-assistant/
│   ├── business-procedure-policy-assistant/
│   ├── sales-enquiry-qualification-assistant/
│   └── business-information-knowledge-assistant/
│
├── studio/
│   └── index.html
│
├── index.html
└── README.md
```

Individual assistant folders contain supporting files such as:

- `README.md` – Assistant overview and intended use.
- `prompt.md` – Instructions that define the assistant's behaviour.
- `test-cases.md` – Example scenarios used to test the assistant.

## Current Functionality

- Central assistant selection interface.
- Dynamic assistant discovery from the GitHub repository.
- Retrieval of individual assistant prompts.
- Assistant-specific documentation and test-case references.
- Connection to a Google Apps Script backend.
- Gemini-powered response generation.
- Display of generated responses.
- Copy response functionality.

## Development Focus

The project demonstrates practical exploration of AI-assisted business support, including:

- Business process support.
- Customer communication.
- Administrative assistance.
- Information organisation.
- Operational problem identification.
- Prompt design and testing.
- AI integration through a lightweight backend.

Further development can explore workflow automation, business application integrations, human-approved actions and more connected business processes.

## Responsible AI Use

AI-generated content should be reviewed before being used in real business situations.

The assistants are intended to support people with business tasks, not replace human judgement or assume responsibility for business decisions.

Users should avoid submitting confidential customer, employee or business information unless the system has been appropriately configured to handle it.

## Project Purpose

The purpose of this project is to demonstrate how specialised AI assistants can be designed, structured and integrated into a practical business-facing application.

It forms part of a broader portfolio exploring business operations, digital solutions, workflow improvement and practical AI implementation.

---

**Created by Cindy Swigelaar**

Independent Business Operations & Digital Solutions
