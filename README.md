# AI Purchase Approval & Fraud Detection (Make.com)

> Purchase requests are classified by AI and routed automatically to **Auto-Approve, Manager, Finance or Fraud Review**. Each path notifies the right people and updates the request log.

![Workflow](workflow.png)

---

## The problem

In many companies, purchase requests arrive by form or email and wait in someone's inbox. Small requests get delayed for no reason, large ones skip the right approver, and suspicious requests can slip through unnoticed. There's no single record of who approved what.

## The solution

A Make.com scenario that:

1. **Watches a Google Form** for new purchase requests.
2. **Finds the request row** in Google Sheets.
3. **Marks it as "processing"** so it's never handled twice.
4. **Classifies the request with Google Gemini AI**, deciding which approval path it needs and flagging high-risk or suspicious requests.
5. **Parses the AI response** into structured JSON.
6. **Routes the request** to one of four paths.

## Approval routes

| Route | Slack | Email | Google Sheets |
|---|---|---|---|
| ✅ **Auto Approval** (low-risk requests) | Team notified | Requester informed | Status updated |
| 👔 **Manager Approval** | Manager alerted | Approval email | Status updated |
| 💰 **Finance Approval** | Finance alerted | Approval email | Status updated |
| 🚨 **Fraud / High Risk** | Fraud alert | Escalation email | Flagged in log |

## Workflow architecture

```text
Google Forms (Watch Responses)
   │
   ▼
Google Sheets (Find row) ──► Google Sheets (Mark processing)
   │
   ▼
Google Gemini AI (Classify request)
   │
   ▼
Parse JSON
   │
   ▼
Route Type (Router)
   ├── AUTO     ──► Slack ──► Gmail ──► Sheets update
   ├── MANAGER  ──► Slack ──► Gmail ──► Sheets update
   ├── FINANCE  ──► Slack ──► Gmail ──► Sheets update
   └── FRAUD    ──► Slack ──► Gmail ──► Sheets update
```

## Key features

- AI-based request classification and risk flagging
- 4-way approval routing with filters
- "Processing" lock to prevent duplicate handling
- Slack and email notifications on every path
- Full audit trail in Google Sheets

## Tools used

| Tool | Role |
|---|---|
| Make.com | Scenario orchestration, router and filters |
| Google Forms | Purchase request intake |
| Google Sheets | Request log and status tracking |
| Google Gemini AI | Classification and fraud-risk detection |
| Slack | Team, manager, finance and fraud alerts |
| Gmail | Approval and status emails |

## Business value

- Low-risk requests are approved instantly instead of waiting in a queue.
- Large or unusual requests always reach the right approver.
- Suspicious requests are flagged before money moves.
- Every decision is recorded in one place.

## Setup notes

1. Connect your own Google Forms, Google Sheets, Gemini, Slack and Gmail accounts.
2. Edit the Gemini prompt and router filters to match your approval limits and policies.
3. Test with sample requests for each route, then turn scheduling on.

To rebuild it, recreate the modules shown in the screenshot and architecture diagram above, in the same order.

> No API keys or credentials are stored in this repository. AI classification should support human approvers, not replace them for high-value decisions.

---

Built by **Muhammad**, Automation Specialist (Make.com · Zapier · n8n · GoHighLevel)
[GitHub](https://github.com/Muhammad6730) · [LinkedIn](https://www.linkedin.com/in/muhammad-5a3428333/)
