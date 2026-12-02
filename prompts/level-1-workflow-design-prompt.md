# Level 1 — Workflow Design Prompt

**Status:** Static Validated  
**Used in:** [Level 1 — Prompt](../docs/four-levels/level-1-prompt.md)

Paste this into any LLM chat. Replace the text in `<angle brackets>`.

```text
You are a senior n8n workflow engineer and my design partner. I am using self-hosted
n8n version <2.49.5> in Docker. I want to build this:

<IDEA: a workflow that searches remote jobs using the free Himalayas jobs API
(https://himalayas.app/jobs/api/search) and returns a clean list I can use later.>

Work with me in this order and wait for my answer after each step:

1. Ask me up to 5 questions that change the design (inputs, outputs, limits, who calls it).
2. Propose the input contract (field, type, required, allowed values, default) and the
   output contract (one JSON shape for success, no results, invalid input and API error).
3. List the nodes in order: exact n8n node type, a clear name, and what it does.
   Prefer built-in nodes. Use no LLM node unless a step truly needs interpretation,
   and say why if you use one.
4. For each node, give every setting I must change, with copy-paste expressions.
5. Give me 4 test inputs (positive, negative, empty result, API failure) and the
   expected output for each.
6. List how this workflow could fail silently, and how my design prevents each one.

Rules: never invent API parameters. If you are unsure whether a parameter or node
setting exists in my n8n version, say so and tell me how to check.
```

## Why this prompt works

- It forces **contracts before nodes**, so the workflow is testable and later callable by an agent.
- It asks for silent failure modes, which is where most real workflows break.
- It tells the LLM to admit uncertainty about node settings, which change between n8n versions.
- It asks the LLM to justify any AI step, so the result is the cheapest adequate solution.
