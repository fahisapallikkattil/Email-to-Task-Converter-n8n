# Smart Email-to-Task Converter

An n8n automation that monitors a Gmail inbox for actionable emails and automatically creates tracked tasks in Notion — reducing manual triage of incoming requests.

## Overview

Instead of manually scanning an inbox for important messages, this workflow watches incoming Gmail messages, checks the subject line for urgency keywords (e.g. "urgent"), and — only when a match is found — creates a new task in a Notion database with the sender, subject, and a preview of the message.

## How It Works

1. **Gmail Trigger** — polls the inbox every minute for new incoming messages
2. **IF Node** — checks whether the email subject contains a keyword (e.g. "urgent"); routes matching emails down a "true" path and everything else down a "false" path (ignored)
3. **Notion Node** — for matching emails, creates a new page in a Notion "Tasks" database with:
   - **Task Name** — the email subject
   - **Status** — set to "To do"
   - **Email From** — the sender's name and address
   - **Notes** — a snippet/preview of the email body

## Tools Used

- **n8n** (Cloud) — workflow orchestration
- **Gmail** — trigger source (via OAuth)
- **Notion API** — task database (via internal integration)

## Workflow Diagram

```
Gmail Trigger → IF (subject contains keyword?) → [true] → Notion (Create Database Page)
                                                → [false] → (ignored, no action)
```

## Key Skills Demonstrated

- Trigger-based automation (event-driven, not manual)
- Conditional logic / branching with the IF node
- Third-party API integration (Notion)
- Dynamic field mapping using n8n expressions (`{{ $json.Subject }}`, `{{ $json.From }}`, `{{ $json.snippet }}`)

## Real-World Use Cases

- Customer support triage — only urgent/complaint emails become tracked tickets
- Sales follow-up tracking — pricing/quote request emails become follow-up tasks
- Executive/assistant workflows — filters inbox noise down to action-required items
- Freelance/agency client request tracking

## Setup Notes

- Requires a connected Gmail account (OAuth) and a Notion integration with access granted to the target database
- Notion database must include: Task Name (title), Status (select), Email From (text), Notes (text)
- Keyword condition can be extended with additional OR conditions (e.g. "action required", "follow up") for broader coverage

## Author

Fahisa — built as part of a self-directed n8n automation skills roadmap.
