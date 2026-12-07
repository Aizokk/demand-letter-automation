# AI Demand Letter Automation

A portfolio demonstration of an AI-assisted demand-letter workflow built with **n8n**, Groq, Tally, Google Docs, Google Drive and Gmail.

The project demonstrates how structured intake can be converted into a formal draft, reviewed by a human lawyer, revised when necessary, and prepared for final document generation after approval.

> **Portfolio/demo project:** This repository contains a sanitised workflow template. It is not legal advice, does not replace a qualified advocate, and is not production-ready without configuration, security review and jurisdiction-specific legal validation.

## What it does

1. **Intake:** Receives matter details from a Tally form through an n8n webhook.
2. **Normalisation:** Converts submitted fields into a consistent intake object and separates supporting-evidence references from the claim narrative.
3. **AI drafting:** Uses a Groq chat model to draft a demand letter in a configurable formal legal style.
4. **Document preparation:** Copies a configured Google Docs letterhead template and inserts the draft.
5. **Human review:** Sends the draft to a designated lawyer for approval or revision instructions.
6. **Revision loop:** Routes requested changes back through the drafting step and asks for clarification when revision notes are missing.
7. **Approval and finalisation:** After approval, inserts the approved letter text into a separate signed-template document. A guard checks for the expected sign-off and signature image before continuing.
8. **Formatting and delivery:** Applies Google Docs formatting, exports a PDF through Google Drive and emails the test output.

## Workflow architecture

The screenshot below shows the n8n workflow canvas for the demand-letter automation. It is included as a visual overview; individual node labels may be small at this scale.

![Demand letter n8n workflow architecture](workflow-architecture.webp)

```mermaid
flowchart TD
    A[Tally Intake Webhook] --> B[Normalize Intake]
    B --> C[AI Draft Demand Letter]
    C --> D[Prepare Letterhead]
    D --> E[Create Draft Google Doc]
    E --> F[Lawyer Review]
    F --> G{Approved?}
    G -- Request revisions --> H[Collect Revision Notes]
    H --> C
    G -- Approved --> I[Validate Sign-off and Template]
    I --> J[Insert into Signed Template]
    J --> K[Apply Document Formatting]
    K --> L[Export PDF]
    L --> M[Email Test Output]
```

## Technology stack

- **n8n** — workflow orchestration, branching and integrations
- **Tally** — structured intake form
- **Groq** — language-model inference
- **Google Docs API** — document creation and formatting
- **Google Drive** — template copying and PDF export
- **Gmail** — lawyer review and email delivery

## Repository contents

- `workflow.json` — sanitised n8n workflow export intended as a starting-point template.

## Setup

1. Import `workflow.json` into your n8n instance.
2. Create and assign your own credentials for Groq, Google Docs, Google Drive and Gmail.
3. Create your own unsigned letterhead and signed-template Google Docs files.
4. Replace the template-ID placeholders in the Google Drive copy nodes with your own document IDs.
5. Configure the Tally webhook URL and map your own form fields.
6. Set the lawyer review and test-delivery email addresses to authorised recipients.
7. Review the AI drafting prompt with a qualified lawyer and adapt it to the applicable jurisdiction.
8. Run controlled test cases using fictional data and inspect the generated Google Docs and PDFs before enabling any live use.

## Security and privacy

This public repository intentionally excludes live credentials, OAuth tokens, private Google document IDs, actual letterhead files, scanned signatures, stamps, client information and real correspondence.

Use environment-specific credentials and restrict access to intake forms, generated documents and review emails. Do not commit client data, production exports, credentials, webhook secrets or signed legal documents.

## Important implementation notes

- Human lawyer approval is a required control before the signed-template branch.
- The signature-image check is a validation guard; it does not create or authorise a signature.
- A firm stamp is not included in this demonstration.
- WhatsApp delivery and production authentication are not implemented.
- The workflow must be tested against the exact Tally payload, Google Docs templates and Gmail configuration used in the deployment.
- A qualified lawyer must verify all facts, legal grounds, demands, deadlines and final wording before any letter is issued.

## Status

**Portfolio/testing stage.** The exported workflow is a sanitised starting point, not a verified one-click deployment.
