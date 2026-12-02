> **NOVA — Building Agentic AI Systems with n8n**  
> **Session 0 · Milestone 0.2 — Understanding n8n Fundamentals** · From Raw LLMs to Proactive AI Assistants: A Hands-on Engineering Journey.

# Build and Debug Your First n8n Data Flow

[NOVA](../../README.md) / [Session 0](README.md) / **Milestone 0.2**

**Status:** Runtime Verified  
**Verified documentation date:** 2026-11-26 · **Target n8n:** `2.49.5`  
**Estimated time:** 35–45 minutes

## Purpose

This milestone teaches the execution model NOVA will use in every later session: nodes receive items, read JSON fields, transform data with expressions, choose branches deterministically, and expose inspectable outputs. It uses no credentials, external API, AI model, or Code node.

## Learning outcomes

- Explain workflows, nodes, connections, items, and executions.
- Distinguish Fixed values from Expression values.
- Read the current item with `$json` and inspect each node's input and output.
- Route an item through true and false outputs of an If node.
- Debug from the first node whose actual output differs from the expected contract.

## Prerequisites

- [Milestone 0.1](README.md) is Runtime Verified.
- n8n is healthy at <http://127.0.0.1:5678>.
- No credential is required.

## Architecture

![Milestone 0.2 data flow](../../assets/diagrams/00-setup/n8n-fundamentals.svg)

- Pink nodes create and transform one JSON item.
- The amber If node evaluates the deterministic Boolean field `passed`.
- Green and red terminal nodes make both outcomes explicit and independently testable.

## Input and output contract

| Contract | Fields |
|---|---|
| Input item | `learner_name` string, `topic` string, `score` number, `threshold` number |
| Derived item | Input fields plus `normalized_name`, `passed`, and `summary` |
| Pass output | `status = PASS`, message, score, threshold |
| Review output | `status = REVIEW`, message, score, threshold |

## Option A: import the verified template

In n8n, select **Create workflow → Import from File** and choose `workflows/session-00/nova-n8n-fundamentals.json`. The export is inactive, contains no credential, and has no pinned data.

## Option B: build node by node

### 1. Manual Trigger

**Purpose:** start an intentional learner-controlled execution.

| Setting | Value |
|---|---|
| Node type | `n8n-nodes-base.manualTrigger` |
| Suggested name | `Manual Trigger` |
| Credentials | None |
| Connection | To `Create Sample Item` |

![Manual Trigger placeholder](../../assets/screenshots/00-getting-started/fundamentals-01-manual-trigger.svg)

### 2. Create Sample Item

**Purpose:** create one known JSON item so later outputs are predictable.

| Setting | Value |
|---|---|
| Node type | `n8n-nodes-base.set` — Edit Fields |
| Suggested name | `Create Sample Item` |
| Mode | JSON Output |
| Value mode | Fixed |
| Credentials | None |
| Connection | From `Manual Trigger`; to `Transform with Expressions` |

```json
{
  "learner_name": "NOVA Learner",
  "topic": "n8n fundamentals",
  "score": 82,
  "threshold": 70
}
```

Expected output is the same four-field object.

### 3. Transform with Expressions

**Purpose:** demonstrate current-item references, type conversion, comparison, and string interpolation.

| Setting | Value |
|---|---|
| Node type | `n8n-nodes-base.set` — Edit Fields |
| Suggested name | `Transform with Expressions` |
| Mode | JSON Output |
| Value mode | Expression |
| Credentials | None |
| Connection | From `Create Sample Item`; to `Score Meets Threshold` |

```javascript
={{ ({
  learner_name: $json.learner_name,
  topic: $json.topic,
  score: Number($json.score),
  threshold: Number($json.threshold),
  normalized_name: String($json.learner_name).toUpperCase(),
  passed: Number($json.score) >= Number($json.threshold),
  summary: `${$json.learner_name} scored ${$json.score}/${$json.threshold}`
}) }}
```

Expected additions are `normalized_name = NOVA LEARNER`, `passed = true`, and `summary = NOVA Learner scored 82/70`.

![Expression placeholder](../../assets/screenshots/00-getting-started/fundamentals-02-expression.svg)

### 4. Score Meets Threshold

**Purpose:** route the item without an LLM when the rule is deterministic.

| Setting | Value |
|---|---|
| Node type | `n8n-nodes-base.if` |
| Suggested name | `Score Meets Threshold` |
| Condition type | Boolean |
| Left value | Expression: `={{ $json.passed }}` |
| Operator | is true |
| True connection | `Return Pass Result` |
| False connection | `Return Review Result` |

### 5. Return Pass Result

**Purpose:** provide a small stable success contract.

| Setting | Value |
|---|---|
| Node type | `n8n-nodes-base.set` — Edit Fields |
| Mode | JSON Output · Expression |
| Connection | True output of `Score Meets Threshold` |

```javascript
={{ ({
  status: 'PASS',
  message: `${$json.normalized_name} completed ${$json.topic}.`,
  score: $json.score,
  threshold: $json.threshold
}) }}
```

### 6. Return Review Result

**Purpose:** make the false path observable rather than silently dropping the item.

| Setting | Value |
|---|---|
| Node type | `n8n-nodes-base.set` — Edit Fields |
| Mode | JSON Output · Expression |
| Connection | False output of `Score Meets Threshold` |

```javascript
={{ ({
  status: 'REVIEW',
  message: `${$json.normalized_name} should review ${$json.topic}.`,
  score: $json.score,
  threshold: $json.threshold
}) }}
```

![Execution placeholder](../../assets/screenshots/00-getting-started/fundamentals-03-execution.svg)

## Independent testing

1. Save the workflow and select **Execute workflow**.
2. Inspect every node from left to right. Confirm each receives one item.
3. With `score = 82`, confirm only `Return Pass Result` runs and returns `status = PASS`.
4. Change the Fixed input to `score = 65`, execute again, and confirm only `Return Review Result` runs with `status = REVIEW`.
5. Change `learner_name` to an empty string and observe that the workflow still runs. This is deliberate: validation is introduced when a workflow contract requires it.
6. Restore the canonical input (`NOVA Learner`, `82`, `70`) before exporting.

This workflow has no external API, so an API-failure test is not applicable.

## Debugging method

Start at the trigger and move right. At each node compare its actual output with the contract above. Fix the first mismatch; downstream errors are often consequences. Confirm numbers remain numbers and Boolean `passed` is not the string `"true"`.

## Common errors

| Symptom | Likely cause | Fix |
|---|---|---|
| Expression appears as text | Field is in Fixed mode | Switch JSON Output to Expression mode and retain the leading `=` |
| Both branches appear confusing | Reading old execution data | Execute again and inspect the latest execution |
| Review branch never runs | Score was not changed below threshold | Set Fixed `score` to `65`, save, and execute |
| Comparison behaves unexpectedly | Score or threshold is a string | Preserve the `Number(...)` conversions |
| Import creates a duplicate | Workflow already exists | Keep one canonical `CH00 - n8n Fundamentals` workflow; do not delete evidence workflows without approval |

## Security and failure handling

- Use fictional inputs only; execution data can be retained by n8n.
- Do not add credentials, webhooks, external requests, or real personal data.
- The workflow is inactive and manual by design, so it cannot run unexpectedly.
- Both logical outcomes terminate with explicit output contracts.

## Verification

Results are recorded in the [Milestone 0.2 verification checklist](../../tests/session-00-fundamentals-verification.md) and [dated runtime evidence](../../tests/evidence/milestone-00.2-fundamentals-verification-2026-11-26.md).

## Official sources

- [How n8n structures data](https://docs.n8n.io/data/data-structure/)
- [Referencing data in the UI](https://docs.n8n.io/data/data-mapping/data-mapping-ui/)
- [Edit Fields node](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.set/)
- [If node](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.if/)
- [Executions](https://docs.n8n.io/workflows/executions/all-executions/)

Official documentation checked 2026-11-26 for the installed n8n `2.49.5` environment.

## Navigation

[← Milestone 0.1](README.md) · [Session 0 index](README.md) · [Next: Milestone 0.3 credentials setup →](credentials-setup.md)

---

<p align="center"><img src="../../assets/diagrams/SkillUpWithSanjay.png" alt="SkillUp with Sanjay logo" width="60"></p>
<p align="center"><strong>#SkillUpWithSanjay</strong></p>
<p align="center"><strong>Sanjay Negi — Senior Principal Software Engineer | Gen-AI Architect</strong><br><a href="https://www.sanjaynegi.in">Website</a> · <a href="https://www.linkedin.com/in/sanjay-negi-ai/">LinkedIn</a> · <a href="../../LICENSE">MIT License</a></p>
