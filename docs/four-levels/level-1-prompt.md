> **NOVA — Building Agentic AI Systems with n8n**  
> **Level 1 — Prompt** · From Raw LLMs to Proactive AI Assistants: A Hands-on Engineering Journey.

# Level 1 — Prompt: design with an LLM, run without one

[NOVA](../../README.md) / [The Four Levels](README.md) / **Level 1 — Prompt**

**Status:** Static Validated  
**Estimated time:** 90 minutes live, 30 minutes practice

## Purpose

If you have an idea, you can work with an LLM to get step-by-step instructions to build it. At this level **you** decide every step. The LLM helps at design time, not at run time. The result here, a job search workflow, uses no AI when it runs.

## Learning outcomes

- Turn an idea into a working n8n workflow by collaborating with an LLM.
- Define an input and output contract before building.
- Test a workflow with positive, negative, empty and failure cases.
- Explain why the cheapest adequate solution here needs **no AI at runtime**.

## Prerequisites

- [Chapter 0](../00-getting-started/README.md) complete. No credentials needed for this level.

## Concept

```
You ──idea──▶ LLM chat ──step-by-step design──▶ You build in n8n ──▶ Workflow runs (no LLM)
```

- The LLM is a design partner. It suggests nodes, expressions and test cases. You check them.
- The workflow is deterministic: same input, same output, no model cost, nothing to hallucinate.
- The risk moves to **you**: anything you didn't test can fail silently.

## Step 1 — Design with an LLM

Open any LLM chat and paste the prompt in [`prompts/level-1-workflow-design-prompt.md`](../../prompts/level-1-workflow-design-prompt.md). Answer its questions, then follow its steps in n8n. Try to build the workflow yourself before looking at the reference.

## Step 2 — Import the reference workflow

1. Run the [import script](README.md#importing-workflows-use-the-script) with level `1`: `.\scripts\local\import-workflows.ps1 1` (Windows) or `bash scripts/local/import-workflows.sh 1`. This one workflow calls no other workflow, so **Workflows → Import from File** with [`workflows/session-02/nova-search-jobs.json`](../../workflows/session-02/README.md) also works.
2. No credentials are needed. The Himalayas API works without a key.

The workflow, node by node:

| Node | What it does |
|---|---|
| `Manual Trigger` + `Test Input` | Lets you test without any other workflow |
| `Sub-workflow Trigger` | The entry point when an agent calls it later (Level 2) |
| `Normalize Input` | Trims text, accepts `senior` or `full-time`, applies defaults |
| `Check Input` | Lists every problem with the input, with allowed values |
| `Search Himalayas` | Calls the public jobs API; its error output is connected |
| `Return Jobs` | Removes duplicates and expired jobs, trims descriptions, adds Himalayas attribution |
| `Return Invalid Input`, `Return API Error` | Clear failure results instead of silence |

## Step 3 — Run the four test cases

Edit `Test Input`, click **Execute workflow**, and check the last node's output.

| Test | `Test Input` | Expected `status` |
|---|---|---|
| Positive | as shipped (`q: Python Developer`, `country: India`) | `success`, up to 5 jobs |
| Negative | add `"seniority": "junior"` | `invalid_input`, error lists allowed values |
| Empty | `"q": "zzqxv nonexistent"` | `no_results` |
| Failure | in `Search Himalayas`, change the URL host to `himalayas.invalid` | `api_error` with detail (change it back after) |

## Break it: the silent failure

In `Search Himalayas`, disconnect the red **error** output and run the Failure test again. The workflow ends with no output at all and no error message. Later an agent will call this workflow, receive nothing, and often make something up. **A workflow that looks like it handles errors but doesn't is worse than one that crashes.** Reconnect the output.

## When not to use this level

Use Level 1 whenever the steps are known and the input is structured. Move up only when the task needs interpretation (reading free text, choosing between tools), which is what Level 2 adds.

## Try it yourself (30 minutes)

Use the design prompt to build a second workflow: **"Fetch one job by its job_guid and return its title, company and whether it is still open."** Use Himalayas' single-job endpoint (`https://himalayas.app/jobs/api/companies/<company>/jobs/<slug>`; a 410 status means closed).

**Done when:** it returns `open`, `closed` or `invalid_input` for three test inputs, and every path returns something.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `429` in `api_error` | Rate limit without an API key | Wait a minute, or add a free Himalayas API key as `Authorization: Bearer <key>` |
| Jobs not open to India | No country filter | Set `"country": "India"`; worldwide roles open to India are still included |
| `invalid_input` for `max_results: 50` | Limit is 1–20 | Use 20 or less |

## Navigation

**Previous:** [The Four Levels](README.md) · **Next:** [Level 2 — Agent](level-2-agent.md)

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
