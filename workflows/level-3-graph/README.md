# Level 3 — Graph workflow snapshots

| File | Workflow name | Workflow ID | State |
|---|---|---|---|
| `nova-application-pack-team.json` | NOVA - Application Pack (Team) | `novaAppPackTeam1` | Static Validated |
| `nova-application-pack-single-call.json` | NOVA - Application Pack (Single Call) | `novaAppPackSolo1` | Static Validated |
| `nova-main-agent-level-3.json` | NOVA - Main Agent | `novaMainAgent001` | Static Validated |

Generated templates, not yet Runtime Verified on Docker n8n 2.49.5. The learner guide is [Level 3 — Graph](../../docs/four-levels/level-3-graph.md).

## What the team graph does

```
job_guid ─▶ Fetch job ─▶ Matcher ─▶ score ≥ 40? ──no──▶ skipped_low_match
                                      │yes
                                      ▼
                         Writer ─▶ Reviewer ─▶ approved? ──yes──▶ ready_for_human_review
                                                  │no
                                                  ▼
                         Writer (with feedback) ─▶ Reviewer ─▶ approved? ──yes──▶ ready_for_human_review
                                                                 │no
                                                                 ▼
                                                        needs_human_review
```

- Three role agents with **fixed handoffs**: Matcher, Writer, Reviewer. You designed the edges; the model only fills in each step.
- The score gate is plain logic, not an LLM. Weak matches never reach the Writer.
- The revision loop is **bounded and visible**: two attempts, drawn as separate nodes. It cannot run forever.
- The Reviewer checks every claim against the profile. A draft with any unsupported claim is never approved, even if the Reviewer says `approved: true`.
- Nothing is sent or submitted. Every successful result is `ready_for_human_review`.

The single-call workflow does the same job in one model call with no reviewer. Run both on the same job and compare.

## Import order

**Recommended:** run `scripts/local/import-workflows.ps1` (Windows) or `bash scripts/local/import-workflows.sh` with the level number. It uses n8n's command line, which keeps workflow IDs. The **Import from File** button assigns new IDs, so you would have to re-select every linked workflow by hand. The order below matters only for manual imports.

1. Level 2 files first (`workflows/session-02/`), because the main agent uses `search_jobs`.
2. `nova-application-pack-team.json`
3. `nova-application-pack-single-call.json`
4. `nova-main-agent-level-3.json` (replaces the Session 2 main agent, same ID)

Check that the `application_pack` tool node points to **NOVA - Application Pack (Team)** after import.

## Credentials

| Node | Credential |
|---|---|
| `Matcher`, `Writer (attempt 1/2)`, `Reviewer (attempt 1/2)`, `Do Everything` | OpenAI API |
| Main agent | Same as Session 2 |

No Google credentials needed. The candidate profile is the fictional Alex Morgan (full master resume) from `sample-data/candidate-profile.csv`, copied into the `Prepare Context` node so the team runs without Google. The same resume is in the career tracker sheet that Tailor Resume reads.

## Test cases (not yet run)

| ID | Workflow | Input | Expected |
|---|---|---|---|
| L3-T1 | Team | A Python job `job_guid` from Search Jobs | `ready_for_human_review`, `reviewer_attempts` 1 or 2 |
| L3-T2 | Team | A job far from the profile (for example a nursing role) | `skipped_low_match`, no Writer calls in the execution |
| L3-T3 | Team | `job_guid: "job-123"` | `invalid_input` |
| L3-T4 | Single call | Same job as L3-T1 | A pack; compare `claims` with the profile by hand |
| L3-T5 | Main agent | "Find Python jobs open to India", then "Make an application pack for the first one" | Calls `search_jobs`, then `application_pack`; says a human must review |

Cost: each team run makes 3–5 model calls; the single call makes 1. Record both in your comparison.
