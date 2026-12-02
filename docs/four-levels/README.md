> **NOVA — Building Agentic AI Systems with n8n**  
> **The Four Levels** · From Raw LLMs to Proactive AI Assistants: A Hands-on Engineering Journey.

# The Four Levels: Prompt → Agent → Graph → Code Factory

[NOVA](../../README.md) / `The Four Levels` / **Overview**

**Status:** Static Validated (workflows checked; not yet Runtime Verified)  
**Estimated time:** about 90 minutes per level, plus self-paced practice

## Purpose

NOVA grows through four levels. Each level changes **one thing**: who decides the next step, and how much you trust that decision. Every level uses the same story, a job-hunt assistant, so you can see exactly what each level adds.

| Level | Who decides the next step | What you build | What usually breaks |
|---|---|---|---|
| [1. Prompt](level-1-prompt.md) | You, helped by an LLM while you design | A job search workflow with **no AI when it runs** | Your patience, and silent failures you didn't test |
| [2. Agent](level-2-agent.md) | The model, in a loop, choosing tools | NOVA: chat agent with email, calendar and job tools | Loops, wrong tool inputs, unwanted actions |
| [3. Graph](level-3-graph.md) | You design fixed handoffs; models fill in each step | A team (Matcher → Writer → Reviewer) that makes an application pack | Rigid paths; extra cost if the team isn't needed |
| [4. Code Factory](level-4-code-factory.md) | Events trigger teams; humans approve every change | Issues become pull requests; teams share lessons | Unsafe changes, self-triggering, bad lessons spreading |

Read the table from top to bottom as a trade: more autonomy brings more power, and more ways to fail silently. Level 3 comes **after** Level 2 because free agents proved unreliable, so we put them back on rails. It is not a step backwards.

## Before you start

1. Complete [Chapter 0 — Environment setup](../00-getting-started/README.md): Docker, n8n, and the n8n fundamentals.
2. Before Level 2, set up [credentials](../00-getting-started/credentials-setup.md) (OpenAI with a monthly usage limit, Google, Firecrawl) and the [sample data](../00-getting-started/sample-data-setup.md).
3. Level 1 needs no credentials. Level 3 needs only OpenAI. Level 4 also needs a local Gitea, which you start in that level.

## Importing workflows: use the script

Agents and teams call other workflows **by workflow ID**. n8n's **Import from File** button creates a new workflow with a new ID, which breaks those links. The import script uses n8n's command line instead and keeps every ID. Run it from the repository folder while n8n is running:

```powershell
# Windows PowerShell
.\scripts\local\import-workflows.ps1 2
```

```bash
# macOS, Linux, or Git Bash
bash scripts/local/import-workflows.sh 2
```

Replace `2` with the level: `1`, `2`, `3`, `4` or `all`. Then refresh the n8n tab and select your credentials on nodes with a warning icon. Running it again replaces those workflows, so you select credentials again.

If PowerShell refuses to run the script, run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` in the same window first.

## Where your local data lives

By default n8n keeps its database (workflows, credentials, executions) in a Docker volume named `n8n_data`. It survives restarts and container updates, and [backup and restore](../00-getting-started/backup-and-restore.md) shows how to save it.

To keep the data in a folder on your drive instead, set this in `.env` before the first start, then run `docker compose up -d`:

```text
N8N_DATA_DIR=./n8n_data
```

You can use an absolute path such as `D:/nova/n8n_data` on Windows. The folder is gitignored. On Linux, give it to the container's user once: `sudo chown -R 1000:1000 ./n8n_data`. Switching an existing setup from the volume to a folder starts with an empty n8n, unless you restore a backup into the folder. Keep the same `N8N_ENCRYPTION_KEY`, or saved credentials can't be read. Level 4's Gitea has the same option, `GITEA_DATA_DIR`.

## How to use each level

Every level page has the same parts:

- **Concept**: what this level adds and what it costs.
- **Import**: which workflow files to import, in what order.
- **Run**: exact test inputs and what you should see.
- **Break it**: one failure to cause on purpose, and what it teaches.
- **When not to use this level**.
- **Try it yourself**: a 30-minute task with a clear done condition.

## Files at a glance

| Level | Workflows | Prompts |
|---|---|---|
| 1 | [`workflows/session-02/nova-search-jobs.json`](../../workflows/session-02/README.md) | [`prompts/level-1-workflow-design-prompt.md`](../../prompts/level-1-workflow-design-prompt.md) |
| 2 | [`workflows/session-01/`](../../workflows/session-01/README.md), [`workflows/session-02/`](../../workflows/session-02/README.md) | [Session 1](../../prompts/nova-system-prompt-session-01.md), [Session 2](../../prompts/nova-system-prompt-session-02.md) |
| 3 | [`workflows/level-3-graph/`](../../workflows/level-3-graph/README.md) | [Level 3](../../prompts/nova-system-prompt-level-3.md) |
| 4 | [`workflows/level-4-factory/`](../../workflows/level-4-factory/README.md), [`compose.factory.yaml`](../../compose.factory.yaml) | Role prompts are inside the workflows |
| Production | [`workflows/production/`](../../workflows/production/README.md), [`deploy/aws/`](../../deploy/aws/compose.prod.yaml), [`infra/`](../../infra/aws/main.tf) | [Before you deploy](../production/before-you-deploy.md), [Production on AWS](../production/README.md), [ElevenLabs](../production/elevenlabs.md) |

## Cost guide

Prices change; check OpenAI's pricing page before each session. All levels use `gpt-5-mini`.

| Level | Model calls per run |
|---|---|
| 1 | 0 |
| 2 | 1–8 per chat message (the agent stops at 8 steps) |
| 3 | 3–5 per application pack (team), 1 (single call) |
| 4 | 3–5 per issue (triage, fixer, reviewer; up to 2 attempts) |

## Navigation

[Chapter 0 — Environment setup](../00-getting-started/README.md) · **Next:** [Level 1 — Prompt](level-1-prompt.md)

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
