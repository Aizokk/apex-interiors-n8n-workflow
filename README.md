# Apex Interiors Kenya — AI-Powered Enquiry & Follow-Up Automation

A portfolio demonstration of an end-to-end lead intake and follow-up workflow built with **n8n**, **Tally**, **Google Gemini**, **Google Sheets**, and **Gmail**.

The workflow receives an interior-design project enquiry, normalises the submitted fields, asks Gemini to produce a structured summary, and routes the lead according to its estimated budget.

## Business problem

Enquiries arriving through a form can be missed, handled inconsistently, or followed up late. This automation captures each enquiry, creates a consistent summary, applies a simple priority rule, records the lead, and sends an appropriate email response.

## Workflow architecture

```mermaid
flowchart TD
    A[Tally Enquiry Form] --> B[n8n Webhook]
    B --> C[Normalize Form Fields]
    C --> D[Google Gemini: Structured Summary]
    D --> E[Parse JSON and Validate Budget]
    E --> F{Budget > KES 50,000?}
    F -->|Yes| G[Immediate Priority Email]
    G --> H[Append to High-Budget Leads]
    F -->|No: <= KES 50,000| I[Append to Standard Leads]
    I --> J[Wait 2 Hours]
    J --> K[Send Follow-Up Email]
```

## What it does

1. **Captures enquiries:** receives a Tally form submission through an n8n webhook.
2. **Normalises data:** extracts name, email, phone, project type, estimated budget, description, and submission date.
3. **Summarises with AI:** Gemini returns a concise structured JSON summary for the consultant.
4. **Parses and validates:** a Code node parses the model response and converts the budget to a numeric KES value.
5. **Routes by budget:**
   - **Priority:** budget strictly greater than **KES 50,000**. Sends an immediate acknowledgement email, then records the lead in the `High-Budget Leads` sheet tab.
   - **Standard:** budget equal to or below **KES 50,000**. Records the lead in the `Standard Leads` tab, waits **2 hours**, then sends a follow-up email.

> A budget of exactly KES 50,000 follows the standard branch because the condition is `greater than 50,000`, not `greater than or equal to 50,000`.

## Technology stack

- **n8n** — workflow orchestration and conditional routing
- **Tally** — enquiry form and webhook source
- **Google Gemini** — structured enquiry summarisation
- **Google Sheets** — lead logging
- **Gmail** — automated customer email responses

## Execution evidence

The screenshots below document the workflow canvas, lead logging, and email outcomes. Personal details in the evidence images should be anonymised before public display.

### Workflow execution
![Workflow execution](workflow-test-execution.png)

### High-budget lead logged
![High-budget sheet test](sheet-test-high-budget-85000.png)

### Standard lead logged
![Standard sheet test](sheet-test-standard-budget-35000.png)

### Priority email
![High-budget email test](email-test-high-budget-85000.png)

### Standard follow-up email
![Standard follow-up email test](email-test-standard-budget-35000.png)

## Import and configure

This is a **sanitised portfolio template**, not a one-click deployment.

1. Import the JSON workflow into your n8n instance.
2. Add your own Google Gemini, Gmail, and Google Sheets credentials to the relevant nodes.
3. Create a Tally form with fields matching the mapping in the `Edit Fields` node, or adjust those expressions to match your form's field IDs/order.
4. Configure the Google Sheets nodes to use your own spreadsheet and create the two tabs: `High-Budget Leads` and `Standard Leads`.
5. Replace the webhook path placeholder with a path of your choice, then configure the matching webhook URL in Tally.
6. Test both routes using fictional data:
   - KES 85,000 to test the priority route.
   - KES 35,000 to test the standard route and delayed follow-up.
7. Confirm the emails, sheet rows, and execution history before activating the workflow.

## Security and privacy

- Credential objects and account-specific credential IDs have been removed from the export.
- The live webhook path and Google Sheets document ID have been replaced with setup placeholders.
- Connect your own accounts and use fictional or consented test data.
- Review screenshots for personal information before publishing or sharing this repository.

## Notes

- The workflow export is inactive by default.
- The standard branch includes a 2-hour Wait node. During testing, verify the wait/resume behaviour in your own n8n environment.
- The workflow uses Gemini output parsing; production deployments should add retries, error handling, input validation, and monitoring for model/API failures.
