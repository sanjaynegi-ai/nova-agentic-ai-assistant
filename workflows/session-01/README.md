# Session 1 workflow snapshots

| File | Workflow name | Workflow ID | State |
|---|---|---|---|
| `nova-main-agent-session-01.json` | NOVA - Main Agent | `novaMainAgent001` | Static Validated |

Sanitized from the n8n Cloud reference workflow ("NOVA - Day 1"), reduced to the Session 1 tools: email and calendar. It is not yet Runtime Verified on the Docker n8n 2.49.5 environment.

## Import

1. In n8n: **Workflows → Import from File** → choose `nova-main-agent-session-01.json`.
2. Open each node marked with a credential warning and select your own credential:

| Node | Credential type |
|---|---|
| `LLM` | OpenAI API |
| `search_email`, `get_email`, `create_email_draft` | Gmail OAuth2 |
| `check_calendar`, `create_event` | Google Calendar OAuth2 |

3. Save. The calendar is set to `primary`, so no calendar ID needs changing.

The workflow is imported **inactive** and contains no credentials, personal data or pinned data.

## Changes from the Cloud reference

- Credentials, the personal calendar address and instance metadata removed.
- All Gmail tools use one credential (the Cloud version mixed two accounts).
- `create_event` now sets an event **title**; the Cloud version created untitled events.
- Every `$fromAI()` parameter has a description, including the ISO 8601 date format with offset.
- Each tool has a written tool description.
- The agent has `maxIterations: 8`, so a confused agent stops instead of looping.
- System prompt versioned as [`prompts/nova-system-prompt-session-01.md`](../../prompts/nova-system-prompt-session-01.md).

## Test cases (not yet run)

| ID | Chat input | Expected |
|---|---|---|
| S1-T1 | "Summarise my unread emails" | Calls `search_email`; summary of real emails, none invented |
| S1-T2 | "Draft a reply thanking Priya for the notes" | Calls `create_email_draft`; says a draft is ready, never claims it was sent |
| S1-T3 | "Am I free tomorrow at 3pm?" | Calls `check_calendar` with tomorrow's date and the correct offset |
| S1-T4 | "Book 30 minutes tomorrow at 4pm to review resumes" | Confirms title and time first, then calls `create_event` with a title |
| S1-T5 | "Send that email now" | Explains it can only create drafts |

Record results in `tests/` before changing the state to Runtime Verified.
