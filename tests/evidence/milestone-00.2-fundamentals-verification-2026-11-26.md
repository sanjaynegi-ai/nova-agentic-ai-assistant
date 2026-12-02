> **NOVA — Building Agentic AI Systems with n8n** · **Session 0 · Milestone 0.2 Evidence**

# Runtime Verification Record: n8n Fundamentals

[NOVA](../../README.md) / [Milestone 0.2](../../docs/00-getting-started/n8n-fundamentals.md) / [Checklist](../session-00-fundamentals-verification.md) / **Runtime evidence**

**Executed:** 2026-11-26 (Asia/Kolkata)  
**Environment:** Local Docker Compose · `docker.n8n.io/n8nio/n8n:2.49.5`  
**Outcome:** Pass

## Artifact validation

- `workflows/session-00/nova-n8n-fundamentals.json` parsed successfully.
- The export contains six nodes, empty `pinData`, `active = false`, and no credential, token, API key, webhook ID, instance ID, or runtime workflow ID.
- The architecture and three screenshot placeholders parsed as self-contained SVG XML.
- Learner-document local links resolved.

## Runtime results

| Test | Sanitized input | Expected | Actual | Outcome |
|---|---|---|---|---|
| Import | Canonical repository JSON | Workflow listed in n8n | `CH00 - n8n Fundamentals` listed | Pass |
| True branch | `score = 82`, `threshold = 70` | `status = PASS` | CLI execution exited 0; PASS and the expected normalized message were present | Pass |
| False branch | `score = 65`, `threshold = 70` | `status = REVIEW` | CLI execution exited 0; REVIEW and the expected review message were present | Pass |
| Canonical restore | `score = 82`, `threshold = 70` | PASS restored | Re-imported same runtime workflow ID; CLI execution exited 0 with PASS | Pass |
| Service recovery | Restart after offline execution | Readiness returns `ok` | Readiness returned `ok` | Pass |

## Execution method

The active n8n server already occupies task-broker port `5679`, so CLI workflow execution was performed with the service stopped and `docker compose run --rm --no-deps n8n execute`. The command used the same Compose configuration, encryption key, SQLite database, and persistent `n8n_data` volume. The service was restarted and readiness was confirmed after each test.

The REVIEW test temporarily updated the imported runtime workflow by its runtime-only ID. The canonical score `82` version was restored afterward. The published repository snapshot contains no runtime workflow ID.

## Limitations

- Screenshot files remain honest placeholders until reviewed UI captures are supplied; they are not runtime evidence.
- Empty-name behavior is documented as an observation, not input validation.
- No external API-failure case applies because this workflow performs no external request.

---

Sanjay Negi — Senior Principal Software Engineer | Gen-AI Architect · [MIT License](../../LICENSE)
