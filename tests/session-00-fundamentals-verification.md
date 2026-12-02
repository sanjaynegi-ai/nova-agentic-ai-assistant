> **NOVA — Building Agentic AI Systems with n8n** · **Session 0 · Milestone 0.2 Verification**

# Verification Checklist: n8n Fundamentals

[NOVA](../README.md) / [Milestone 0.2](../docs/00-getting-started/n8n-fundamentals.md) / **Verification**

**State:** Runtime Verified · 2026-11-26 (Asia/Kolkata)

| ID | Check | Expected | Result | Evidence |
|---|---|---|---|---|
| F0-01 | JSON export parses and contains no credentials or pinned data | Static checks pass | **Pass** | [Runtime record](evidence/milestone-00.2-fundamentals-verification-2026-11-26.md) |
| F0-02 | Import into local n8n `2.49.5` | Workflow listed | **Pass** | [Runtime record](evidence/milestone-00.2-fundamentals-verification-2026-11-26.md) |
| F0-03 | Execute canonical score `82` | `status = PASS` | **Pass** | [Runtime record](evidence/milestone-00.2-fundamentals-verification-2026-11-26.md) |
| F0-04 | Execute score `65` | `status = REVIEW` | **Pass** | [Runtime record](evidence/milestone-00.2-fundamentals-verification-2026-11-26.md) |
| F0-05 | Restore canonical input and export | Score `82`; inactive; sanitized | **Pass** | [Workflow snapshot](../workflows/session-00/nova-n8n-fundamentals.json) |
| F0-06 | Inspect execution data | One item follows only the expected branch | **Pass** | Sanitized CLI assertions in [runtime record](evidence/milestone-00.2-fundamentals-verification-2026-11-26.md) |

## Security review

- [x] No credentials, secrets, personal data, webhook, or external API.
- [x] `pinData` is empty.
- [x] Workflow is inactive.
- [x] Evidence contains no owner details or private execution data.

## Decision

Milestone 0.2 is **Runtime Verified** in the pinned local Docker environment. Milestone 0.3 remains out of scope.

---

Sanjay Negi — Senior Principal Software Engineer | Gen-AI Architect · [MIT License](../LICENSE)
