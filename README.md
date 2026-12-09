# AI Demand Letter Automation

An AI-assisted demand-letter workflow built with **n8n**, Groq, Tally, Google Docs, Google Drive and Gmail.

The creator has deployed and activated a live version of this workflow. This public repository contains a **sanitised, configurable template** for buyers and implementers; it is not a hosted service and is not a one-click deployment.

> **Legal safeguard:** This is technical automation software, not legal advice. A qualified advocate must independently verify all facts, evidence, amounts, legal grounds, deadlines and final wording, and approve every letter before issue.

## What it does

1. **Intake:** Receives matter details from a Tally form through an n8n webhook.
2. **Normalisation:** Converts submitted fields into a consistent intake object and separates supporting-evidence references from the claim narrative.
3. **AI drafting:** Uses a Groq chat model to prepare a first draft in a configurable formal legal style.
4. **Document preparation:** Creates a Google Docs draft using the buyer's own letterhead template.
5. **Human review:** Sends the draft to an authorised lawyer for approval or revision instructions.
6. **Revision loop:** Routes requested changes back through drafting and asks for clarification when revision notes are missing.
7. **Approval and finalisation:** After approval, prepares the approved text in a separate signed-template document. Signature checks are validation guards only; they do not create or authorise a signature.
8. **Formatting and delivery:** Applies Google Docs formatting, exports a PDF through Google Drive and emails the configured recipient.

## Technology stack

- **n8n** — workflow orchestration, branching and integrations
- **Tally** — structured intake form
- **Groq** — language-model inference
- **Google Docs API** — document creation and formatting
- **Google Drive** — template copying and PDF export
- **Gmail** — lawyer review and email delivery

## Repository contents

- `workflow.json` — sanitised n8n workflow export intended as a configurable starting point.
- `workflow-architecture.webp` — visual overview of the workflow.

## Buyer setup

1. Import `workflow.json` into your own n8n instance.
2. Create and assign your own credentials for Groq, Google Docs, Google Drive and Gmail.
3. Create your own unsigned letterhead and signed-template Google Docs files.
4. Replace all template-ID placeholders with IDs of documents you own and control.
5. Configure the Tally webhook URL and map your own form fields.
6. Configure authorised lawyer-review and final-delivery email addresses.
7. Configure webhook authentication before accepting public submissions. Tally supports signed webhook requests (Tally-Signature) and custom HTTP headers; verify requests at the receiving endpoint.
8. Review the AI drafting prompt with a qualified lawyer and adapt it to the applicable jurisdiction.
9. Restrict n8n editor access, credentials, Tally submissions and generated Drive documents to authorised users. Enable MFA on connected accounts.
10. Configure execution-data retention and avoid storing unnecessary client matter content in logs.
11. Run controlled end-to-end tests with fictional data, including approval, revisions, missing revision notes, malformed intake and rejected drafts, before processing real matters.

## Security and privacy

The public repository intentionally excludes live credentials, OAuth tokens, private Google document IDs, actual letterhead files, scanned signatures, stamps, client information and real correspondence.

- Never commit credentials, API keys, webhook secrets, client data or production exports.
- Use HTTPS and authenticated or cryptographically verified webhook requests.
- Use environment-specific credentials and least-privilege Google access.
- Enable MFA and restrict n8n editor and Tally access.
- Keep generated documents in access-controlled Drive folders; do not create public sharing links for client matters.
- Set execution-data retention and deletion rules appropriate to the firm's privacy obligations.
- Back up workflow definitions separately from credentials and client data.
- Establish an incident-response process for accidental disclosure or unauthorised access.

## Important implementation notes

- Human lawyer approval is required before the final-document branch.
- The signature-image check is a validation guard; it does not create or authorise a signature.
- A firm stamp must only be applied with the advocate's express authority.
- WhatsApp delivery is not included in this template.
- The workflow must be tested against the exact Tally payload, Google Docs templates and Gmail configuration used in the buyer's deployment.
- AI-generated content may be inaccurate or incomplete. The lawyer remains responsible for verifying facts, legal grounds, demands, deadlines and final wording.
- n8n, Tally, Groq, Google and other third-party services remain subject to their own terms, pricing and service availability.

## Licence and support

The product's client-services licence permits use, modification, white-labelling and deployment as part of services delivered to the buyer's own clients. It does **not** permit standalone redistribution, sublicensing or resale of the workflow source package.

The seller provides free initial configuration and ongoing reasonable product/setup support within the published support scope. Hosting, API fees, legal review, custom development, bespoke integrations and 24/7 operations are excluded.

## Status

**Creator deployment:** The creator's n8n workflow is deployed and active. Its Tally webhook still requires authentication remediation and verification before it should accept public client submissions.

**Public template:** Updated from the deployed workflow and sanitised for buyer configuration. It contains no live credentials or private document IDs. Buyers must provide their own credentials, document templates, webhook security settings and jurisdiction-specific legal review before production use.
