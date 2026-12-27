# B2B Lead Generation & Outreach Agent

An AI-powered sales automation portfolio demo built with n8n, Google Gemini, Google Sheets and Gmail. It qualifies fictional prospects against an ideal customer profile, prepares personalized outreach and maintains a structured CRM.

## Key features

- Prospect filtering by industry, location and ideal customer profile (ICP).
- AI lead scoring from 0–100: Hot (75–100), Warm (50–74), Cold (0–49).
- Personalized email drafts for qualified leads.
- Gmail draft creation and manual approval before each email send.
- CRM records added or updated using email as the matching key.
- Follow-up, response and appointment status tracking.
- On-demand conversion reports, including response and appointment rates when data is available.

## Workflow

1. Collect target industry, location and ICP.
2. Read fictional prospect records from Google Sheets.
3. Filter, score and classify prospects.
4. Prepare outreach drafts for review.
5. Store qualified leads in the CRM and track reported outcomes.
6. Generate conversion reports on request.

## Technology stack

| Component | Technology |
| --- | --- |
| Agent platform | n8n |
| AI model | Google Gemini (`google/gemini-3.8-flash`, as configured in the export) |
| Data storage | Google Sheets |
| Email | Gmail |
| Demo interface | n8n Chat |

## Agent tools

| Tool | Purpose |
| --- | --- |
| `read_prospects` | Read fictional prospect records |
| `read_crm` | Retrieve CRM records and reporting data |
| `save_lead_to_crm` | Append or update leads by email |
| `create_email_draft` | Save a Gmail draft without sending |
| `send_email` | Send an individually approved email |

## Setup

1. Import the JSON into a compatible n8n agent environment that supports this agent export format.
2. Connect your own model, Google Sheets and Gmail credentials.
3. Create a spreadsheet with `Prospects` and `Qualified Leads` tabs. Replace the spreadsheet ID placeholder and reselect the tabs in the Google Sheets tools.
4. Populate Prospects with fictional company, contact, email, industry, location, size, budget, role, needs and engagement data as available.
5. Set up Qualified Leads with the following headers:

`Company`, `Contact Name`, `Email`, `Industry`, `Location`, `Score`, `Classification`, `Lead Status`, `Follow-up Status`, `Last Follow-up Date`, `Response Status`, `Appointment Status`, `Notes`, `Last Updated`.

6. Test in n8n Chat using fictional records only. Review drafts without sending real emails.

## Example demo prompt

> Analyze fictional software companies in the US with 10–50 employees that need CRM automation. Score matching prospects and prepare outreach drafts for qualified leads.

## Security and limitations

- This is a portfolio demo, not a live prospect discovery or scraping system.
- The agent uses fictional records only; it does not research or contact real people or companies.
- Email sending requires explicit approval for each message; keep this safeguard enabled.
- Private spreadsheet identifiers and credential references were removed from the public export. Reconfiguration is required.
- Reporting depends on CRM data. Follow-up and appointment tracking relies on user-reported updates, not automatic monitoring or calendar integration.
- The sanitized export has not been live-tested. Model availability and import compatibility must be verified in the target n8n environment.
