# Production workflow snapshots

| File | Workflow name | Workflow ID | State |
|---|---|---|---|
| `nova-voice-tools-gateway.json` | NOVA - Voice Tools Gateway | `novaVoiceGateway` | Static Validated |

Public entry point for NOVA on AWS. The guide is [Production on AWS](../../docs/production/README.md), and [ElevenLabs](../../docs/production/elevenlabs.md) shows how a voice agent uses it.

## Endpoints

Both require the header `Authorization: Bearer <secret>` (Header Auth credential `Voice gateway secret`).

| Path | Body | Calls | Returns |
|---|---|---|---|
| `POST /webhook/nova-voice/search-jobs` | `q`, optional `country`, `seniority`, `employment_type`, `sort`, `max_results` (1–5, default 3) | NOVA - Search Jobs | `status`, `speech`, `jobs[]` with `number`, `job_guid`, `title`, `company`, `application_link` |
| `POST /webhook/nova-voice/application-pack` | `job_guid` | NOVA - Application Pack (Team) | `status`, `speech`, `match_score`, `gaps`, `cover_note` |

## Design choices

- Spoken text (`speech`) comes from fixed templates, not from free model output, so it is short and predictable.
- `candidate_id` is fixed to `C001`; callers cannot choose a profile.
- Results are capped at 5 jobs for voice.
- Deployed together with Levels 1–3 by the **Deploy to AWS** workflow. Import order inside the bundle doesn't matter because IDs are fixed.

## Test cases (not yet run)

| ID | Request | Expected |
|---|---|---|
| P-T1 | search-jobs with `{"q":"python developer","country":"India"}` and the header | `success`, `speech` lists up to 3 jobs |
| P-T2 | Same without the header | 403 from n8n |
| P-T3 | application-pack with a `job_guid` from P-T1 | `ready_for_human_review` or `skipped_low_match`, with `speech` |
| P-T4 | `https://<domain>/rest/settings` | 404 "Only webhooks are public" from Caddy |
