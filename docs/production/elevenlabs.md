> **NOVA — Building Agentic AI Systems with n8n**  
> **Production** · From Raw LLMs to Proactive AI Assistants: A Hands-on Engineering Journey.

# Talk to NOVA: connect an ElevenLabs voice agent

[NOVA](../../README.md) / [Production on AWS](README.md) / **ElevenLabs voice agent**

**Status:** Draft (ElevenLabs settings described from its documentation; not yet tested end to end)  
**Estimated time:** 30 minutes

## Purpose

A voice agent handles the conversation: listening, speaking and deciding when to call a tool. NOVA on AWS does the work behind two webhook tools. This is the Level 2 pattern again, with a voice front end and production webhooks instead of a chat window.

```
You (voice) ─▶ ElevenLabs agent ──HTTPS + Bearer secret──▶ /webhook/nova-voice/search-jobs
                                                         ─▶ /webhook/nova-voice/application-pack
                                    ◀── { status, speech, jobs | match_score, gaps, cover_note }
```

## Prerequisites

- NOVA deployed and the voice gateway active, as described in [Production on AWS](README.md).
- Your gateway secret: `aws ssm get-parameter --with-decryption --name /nova/voice-gateway-secret --query Parameter.Value --output text` (Terraform generated it).
- An ElevenLabs account. Check its current plan limits and pricing.

## Create the agent

ElevenLabs' interface changes often; field names below follow its [webhook tools documentation](https://elevenlabs.io/docs/eleven-agents/customization/tools/webhook-tools).

1. Create a new agent in ElevenLabs Agents.
2. Paste this system prompt:

```text
You are NOVA, a friendly job-search assistant speaking with the user by voice.
Keep every answer short: two or three sentences.
Use search_jobs when the user wants job openings. Read the "speech" field from the result.
Remember each job's number and job_guid from the result.
Use application_pack only when the user picks one job by number. Pass that job's job_guid exactly.
Never invent jobs, scores or companies. If a tool returns an error, say so briefly.
Nothing is ever sent or submitted; say so if the user asks.
```

## Add tool 1: search_jobs

In the agent's **Agent** section choose **Add Tool**, **Tool Type: Webhook**:

| Field | Value |
|---|---|
| Name | `search_jobs` |
| Description | `Searches remote jobs on Himalayas. Use when the user asks for job openings.` |
| Method | `POST` |
| URL | `https://<your-domain>/webhook/nova-voice/search-jobs` |
| Headers | `Authorization`, type **Secret**, **Create New Secret** with value `Bearer <your secret>` |
| Content Type | JSON |

Body parameters (type string, value from the LLM):

| Identifier | Description |
|---|---|
| `q` | Job keywords, for example python developer |
| `country` | Optional. One country, for example India |
| `seniority` | Optional. One of Entry-level, Mid-level, Senior, Manager, Director, Executive |

## Add tool 2: application_pack

| Field | Value |
|---|---|
| Name | `application_pack` |
| Description | `Makes a reviewed application pack (match score, gaps, cover note) for one job the user picked.` |
| Method | `POST` |
| URL | `https://<your-domain>/webhook/nova-voice/application-pack` |
| Headers | Same secret as tool 1 |
| Body parameter | `job_guid` (string): `The job_guid of the job the user picked, exactly as returned by search_jobs` |

## Try it

Say: *"Find me Python developer jobs open to India."* Then: *"Make an application pack for number two."*

Expected: NOVA reads up to three jobs, then a match score, the main gap, and that the cover note is ready and nothing was sent. In n8n (through the tunnel), the executions of `NOVA - Voice Tools Gateway` show each call.

## Production notes

- **Latency:** the application pack runs a 3–5 step team and can take 20–40 seconds. Voice tools may time out on long calls; check ElevenLabs' current tool timeout. If it's too short, make the pack asynchronous: reply "I'm working on it" at once, then email the result.
- **Security:** the secret protects your OpenAI budget. Anyone with it can call your tools. To rotate it, destroy and redeploy (Terraform generates a new secret), then update the secret in ElevenLabs.
- **Privacy:** the candidate profile is fixed to the fictional `C001` in the gateway. A caller can never choose whose data is used.
- **Prompt injection:** job descriptions are untrusted. The team graph already treats them as data, and the spoken answer comes from fixed templates in the gateway, not from free model text.

## Navigation

**Previous:** [Production on AWS](README.md) · **Back to:** [The Four Levels](../four-levels/README.md)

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
