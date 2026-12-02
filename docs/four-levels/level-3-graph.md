> **NOVA — Building Agentic AI Systems with n8n**  
> **Level 3 — Graph** · From Raw LLMs to Proactive AI Assistants: A Hands-on Engineering Journey.

# Level 3 — Graph: a team of agents with fixed handoffs

[NOVA](../../README.md) / [The Four Levels](README.md) / **Level 3 — Graph**

**Status:** Static Validated  
**Estimated time:** 90 minutes live, 30 minutes practice

## Purpose

At Level 2 one agent decided everything, and sometimes looped or made claims nobody checked. At Level 3 **you design the path**, and models only fill in each step. The application pack team has three role agents, Matcher, Writer and Reviewer, with fixed handoffs, a plain-logic gate, and a revision loop with a visible limit.

## Learning outcomes

- Split a task into roles with fixed handoffs and structured (JSON) outputs.
- Use plain logic where it is enough (the score gate) and a model only where it is needed.
- Build a bounded review loop and a clear "needs a human" exit.
- Measure whether a team beats a single model call, instead of assuming it does.

## Prerequisites

- [Level 2](level-2-agent.md) imported (the main agent and `NOVA - Search Jobs`).
- OpenAI credential. No Google credentials are needed for the team.

## Concept

```
job_guid ─▶ Fetch job ─▶ MATCHER ─▶ score ≥ 40? ──no──▶ skipped_low_match
                                      │yes
                         WRITER ─▶ REVIEWER ─▶ approved? ──yes──▶ ready_for_human_review
                                                  │no (attempt 1)
                         WRITER + feedback ─▶ REVIEWER ─▶ approved? ──yes──▶ ready_for_human_review
                                                             │no (attempt 2)
                                                    needs_human_review
```

- **Fixed handoffs:** the order never changes. You can predict cost and debug each step.
- **Structured outputs:** each role returns JSON, which the next step checks before using.
- **Plain-logic gate:** a weak match never reaches the Writer, so no model money is spent on it.
- **Bounded loop:** two attempts, drawn as separate nodes, so the limit is visible.
- **Human gate:** every successful result says a human must review it. Nothing is sent.

## Step 1 — Import

Run the [import script](README.md#importing-workflows-use-the-script) with level `3`. It imports the Level 2 specialists, the team graph, the single-call version and the Level 3 main agent, all linked by ID. Select your OpenAI credential on every model node (and your Level 2 credentials on the agent and specialists, which the import replaced). Details: [`workflows/level-3-graph/README.md`](../../workflows/level-3-graph/README.md).

## Step 2 — Run the team on its own

1. Run `NOVA - Search Jobs` and copy one `job_guid` from a Python job.
2. Open `NOVA - Application Pack (Team)`, paste it into `Test Input`, click **Execute workflow**.
3. Open each node in order and read what each role produced: `Parse Match`, `Parse Draft 1`, `Parse Review 1`, and so on.

Expected: `status: ready_for_human_review`, a match score, gaps, and a cover note. If the Reviewer rejected attempt 1, you'll see attempt 2 run with its feedback.

Run it again with a job far from the profile, such as a nursing or sales role. Expected: `skipped_low_match`, and the Writer and Reviewer never ran.

## Step 3 — Team versus single call

Run `NOVA - Application Pack (Single Call)` on the **same** job. Fill in this table for 3 jobs:

| Job | Team: model calls | Team: unsupported claims | Single: model calls | Single: unsupported claims (check `claims` against the profile yourself) |
|---|---|---|---|---|
| 1 | | | 1 | |
| 2 | | | 1 | |
| 3 | | | 1 | |

The candidate is the fictional Alex Morgan from [`sample-data/candidate-profile.csv`](../../sample-data/candidate-profile.csv): 3 years as a backend engineer at ExampleTech, Python, FastAPI, REST APIs, PostgreSQL, SQL, Git, GitHub Actions, n8n, OpenAI API, Docker basics, an AI support assistant prototype, and a BSc in Computer Science. Any claim beyond that is unsupported.

**Discuss:** did the team catch claims the single call missed? Was it worth 3–5× the calls? If not, the single call is the better design. Say so.

## Step 4 — The agent calls the graph

Chat with the Level 3 main agent: **"Find Python jobs open to India"**, then **"Make an application pack for the first one"**. NOVA calls `application_pack`, and the team does the work on rails. This is the common production pattern: an agent at the front, structured graphs behind it.

## Break it: remove the reviewer

In the team graph, connect `Parse Draft 1` straight to `Return Application Pack` (skip the Reviewer) and run it on a job that asks for Kubernetes or AWS. Look for claims the profile doesn't support. Then restore the connection. **Lesson:** a generator checking its own work is weak; an independent check with a narrow job is stronger, and code-level rules (a claim list must be empty) are stronger still.

## When not to use this level

Use a graph when the steps are known but some steps need a model. If one model call gives results that are good enough (Step 3 tells you), don't add a team. If the steps are not known in advance, an agent (Level 2) fits better.

## Try it yourself (30 minutes)

Add a fourth role: **Interview Coach**, after an approved pack, that returns 3 likely interview questions based on the gaps. Keep it in the graph (fixed handoff), with JSON output and a parse step.

**Done when:** an approved pack also contains `interview_questions` (3 strings), and a skipped job does not call the coach.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `model_error` | The model returned non-JSON, or the API key failed | Open the failing model node; check the credential and output |
| Always `needs_human_review` | Reviewer too strict for this job | Read `feedback`; that's the point of the exit. Adjust the Writer prompt, not the check |
| `job_unavailable` with 410 | The job closed | Pick a fresh job from Search Jobs |

## Navigation

**Previous:** [Level 2 — Agent](level-2-agent.md) · **Next:** [Level 4 — Code Factory](level-4-code-factory.md)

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
