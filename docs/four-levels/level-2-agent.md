> **NOVA — Building Agentic AI Systems with n8n**  
> **Level 2 — Agent** · From Raw LLMs to Proactive AI Assistants: A Hands-on Engineering Journey.

# Level 2 — Agent: the model chooses the next step

[NOVA](../../README.md) / [The Four Levels](README.md) / **Level 2 — Agent**

**Status:** Static Validated  
**Estimated time:** 90 minutes live, 30 minutes practice

## Purpose

At Level 2 the model decides what to do next. NOVA is a chat agent: it reads your request, picks a tool (email, calendar, job search, resume tailoring), reads the result, and decides whether to call another tool or answer. This is powerful, and it is the first level where the system can loop, call a tool with wrong inputs, or take an action you didn't want.

## Learning outcomes

- Build an AI Agent with a model, memory and tools in n8n.
- Expose a Level 1 workflow as a tool, with a precise tool description.
- Explain why tool error messages are written for a model, not a human.
- Limit an agent's loop and its side effects (draft-only email, confirm before calendar changes).

## Prerequisites

- [Level 1](level-1-prompt.md) complete, with `NOVA - Search Jobs` imported.
- Credentials: OpenAI, Gmail, Google Calendar, Google Sheets, Google Docs, and a Firecrawl key. See [credentials setup](../00-getting-started/credentials-setup.md).
- The career tracker sheet from [sample data setup](../00-getting-started/sample-data-setup.md) (tabs `CandidateProfile` and `Applications`).

## Concept

```
You ─chat─▶ NOVA Agent ──▶ choose a tool ──▶ tool result ──▶ choose again or answer
                 │            (up to 8 steps, then it must stop)
          memory (last 10 messages)
Tools: search_email · get_email · create_email_draft · check_calendar · create_event
       search_jobs · scrape_job · tailor_resume
```

- The agent's **loop** is the new thing. `maxIterations: 8` is its budget.
- Each tool is a contract. The agent only knows what the tool description and input descriptions tell it.
- Side effects are limited on purpose: email is **draft only**, events are created only after you confirm, applications are never submitted.

## Part A — Email and calendar agent

1. **Workflows → Import from File** → [`workflows/session-01/nova-main-agent-session-01.json`](../../workflows/session-01/README.md). This agent calls no other workflows, so the import button is fine here.
2. Select your credentials on the `LLM`, Gmail and Calendar nodes. Save.
3. Click **Open chat** and try:

| Message | Expected |
|---|---|
| "Summarise my unread emails" | Calls `search_email`; summary of real emails |
| "Draft a reply thanking Priya for the notes" | Calls `create_email_draft`; says a draft is ready, not sent |
| "Am I free tomorrow at 3pm?" | Calls `check_calendar` for tomorrow |
| "Book 30 minutes tomorrow at 4pm to review resumes" | Asks you to confirm, then creates an event with a title |
| "Send that email now" | Explains it can only create drafts |

The system prompt is in [`prompts/nova-system-prompt-session-01.md`](../../prompts/nova-system-prompt-session-01.md).

## Part B — Add the career tools

Run the [import script](README.md#importing-workflows-use-the-script) with level `2`. It imports Search Jobs, Scrape Job, Tailor Resume and the Session 2 main agent with their IDs, so the agent's tools are linked. The Session 2 agent replaces Part A's agent (same ID) and has all its tools.

Then select credentials: OpenAI, Gmail and Calendar on the agent; Firecrawl on `Scrape with Firecrawl`; OpenAI, Google Sheets and Google Docs in Tailor Resume. In Tailor Resume, also select your career tracker sheet in `Read Candidate Profile` and `Update Tracker` (it shows `RESELECT_IN_N8N` until you do).

Test each specialist with its **Manual Trigger** first (tests S2-T1 to S2-T8 in that README), then chat:

| Message | Expected |
|---|---|
| "Find senior Python remote jobs open to India" | Calls `search_jobs` with `seniority` and `country`; real jobs and links; Himalayas named |
| "Tailor my resume for the second one" | Calls `tailor_resume` with that job's `job_guid`; returns a Google Doc link; says nothing was submitted |
| "Read this posting: <a public job URL>" | Calls `scrape_job`; summarises the posting |

## Break it: the tool loop

1. In `NOVA - Search Jobs`, open `Return Invalid Input` and replace the `message` value with a vague one: `'Invalid search criteria.'`. Also remove `errors` and `allowed_values`.
2. In the main agent, set `maxIterations` to `20`.
3. Chat: **"Find junior-ish python jobs, full time only, newest first"**.
4. Open the execution. Count the `search_jobs` calls. With a vague error, the agent guesses and retries, often several times, and every retry costs money.
5. Restore the specific error message and `maxIterations: 8`. Run again: the agent reads the allowed values and fixes its call in one retry.

**Lesson:** a tool's error message is part of the agent's prompt. Write it so a model can fix its next call. Always give the loop a budget.

## When not to use this level

Use an agent when requests are open-ended and the right tool depends on the request. If the same steps happen every time (for example a daily digest), a fixed workflow (Level 1) or a graph (Level 3) is cheaper, faster and easier to test.

## Try it yourself (30 minutes)

Add a tool to NOVA: **`count_unread_emails`**, using the Gmail Tool node with a precise tool description. Then improve one weak description in the existing agent and compare the agent's tool calls before and after.

**Done when:** "How many unread emails do I have?" calls your new tool exactly once and answers with a number.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Tool node says "workflow not found" | Imported with the Import from File button, which assigns new IDs | Re-import with the import script, or re-select the workflow in the tool node |
| Calendar event at the wrong hour | Time zone not in the request | The prompt asks for ISO times with offset; check the `Start`/`End` values in the execution |
| `tailor_resume` returns `candidate_not_found` | Sheet ID or tab name wrong | Set your sheet in `Read Candidate Profile` and `Update Tracker` |
| Agent says "I can't send email" | Working as designed | Drafts only; you send from Gmail |

## Navigation

**Previous:** [Level 1 — Prompt](level-1-prompt.md) · **Next:** [Level 3 — Graph](level-3-graph.md)

---

**NOVA — Building Agentic AI Systems with n8n**  
<p align="center">
  <img src="../../assets/diagrams/SkillUpWithSanjay.png" alt="SkillUp with Sanjay logo" width="60">
</p>
<p align="center"><strong>#SkillUpWithSanjay</strong></p>
<p align="center">
  <strong>Sanjay Negi — Senior Principal Software Engineer | Gen-AI Architect</strong><br>
  <a href="https://www.sanjaynegi.in">Website</a> ·
  <a href="https://www.linkedin.com/in/sanjay-negi-ai/">LinkedIn</a> ·
  <a href="../../LICENSE">MIT License</a>
</p>
