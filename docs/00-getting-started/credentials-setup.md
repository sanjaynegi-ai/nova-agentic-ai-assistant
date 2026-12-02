> **NOVA — Building Agentic AI Systems with n8n** · **Session 0 — Environment Setup**

# Credential Setup

[NOVA](../../README.md) / [Chapter 0](README.md) / **Credentials**

**Status:** User action required · Secrets remain in provider consoles and n8n, never this repository.

## Credential plan

Create only credentials needed by the next session. OpenAI API use is paid. Other providers may impose changing free-tier, trial, quota, or account restrictions; verify current terms before setup.

| Credential | Needed by | Chapter 0 acceptance check |
|---|---|---|
| OpenAI API | Sessions 1–6 | n8n credential test passes; funded project and limits reviewed |
| Gmail OAuth2 | Sessions 1, 5 | Dedicated demo inbox connects with minimum scopes |
| Calendar OAuth2 | Sessions 1, 5 | Demo calendar connects with minimum scopes |
| Drive/Sheets/Docs OAuth2 | Sessions 2–4 | Demo resources are selectable; access limited to workshop artifacts |
| Firecrawl | Session 2 | Defer until Session 2; verify current auth and plan |
| Supabase | Session 3 | Defer until Session 3; service-role key stored only server-side |
| Tavily | Session 4 | Defer until Session 4; verify current auth and plan |
| Telegram | Session 5 | Defer until Session 5; intended demo chat verified |

## Credentials NOVA uses (Levels 1–4)

Create these in n8n (**Credentials → Add credential**). The names are suggestions; the **type** and **values** must match.

| Credential type in n8n | Suggested name | Values | Used by |
|---|---|---|---|
| OpenAI API | `OpenAI` | API key | Every AI node (agents, Matcher, Writer, Reviewer, Triage, Fixers) |
| Gmail OAuth2 API | `Gmail` | Google Client ID and Client secret, then **Sign in with Google** | `search_email`, `get_email`, `create_email_draft` |
| Google Calendar OAuth2 API | `Google Calendar` | Same Client ID and secret, sign in | `check_calendar`, `create_event` |
| Google Sheets OAuth2 API | `Google Sheets` | Same Client ID and secret, sign in | Tailor Resume: profile and tracker |
| Google Docs OAuth2 API | `Google Docs` | Same Client ID and secret, sign in | Tailor Resume: resume document |
| Header Auth | `Firecrawl API key` | Name `Authorization`, Value `Bearer <your Firecrawl key>` | Scrape Job |
| Header Auth (Level 4 only) | See [Level 4](../four-levels/level-4-code-factory.md#5-create-the-n8n-credentials) | Gitea tokens and webhook secret | Code factory |

Level 1 needs none. Level 3 needs only OpenAI. After importing workflows, open each node with a warning icon and select the matching credential.

## OpenAI

1. Create or select an OpenAI project, add billing or credits, and **set a monthly usage limit** before running anything.
2. Create a project API key. Paste it only into the n8n credential, never into `.env`, Markdown, screenshots, workflow fields or chat.
3. In n8n: **Credentials → Add credential → OpenAI API**, paste the key, save. The credential test should pass.

Pricing changes; review [official OpenAI API pricing](https://platform.openai.com/pricing/) on setup day.

## Google (Gmail, Calendar, Sheets, Docs)

You can use different Google accounts for different roles:

- **The account NOVA works with** ("assistant account"): whose mailbox, calendar, Sheets and Docs NOVA reads and writes. A separate account just for NOVA is a good idea while learning.
- **The account that owns the Google Cloud project**: can be the same account; that's simplest.

Your AWS, GitHub and OpenAI accounts don't need to match either of them.

### A. Google Cloud project and OAuth client (once)

In the [Google Cloud Console](https://console.cloud.google.com/):

1. **Create a project**, for example "NOVA".
2. **Enable APIs** (APIs & Services → Library): Gmail API, Google Calendar API, Google Sheets API, Google Docs API, **Google Drive API** (Docs and Sheets need Drive too).
3. **Google Auth Platform → Get started:** app name "NOVA", your support email, **Audience: External**. Internal only works inside a Google Workspace organisation; personal Gmail accounts need External.
4. **Audience → Test users:** add the assistant account.
5. **Clients → Create client → Web application.** Under **Authorized redirect URIs**, add the **OAuth Redirect URL** shown in the n8n credential window. For the local setup it is normally `http://localhost:5678/rest/oauth2-credential/callback`, but always copy the exact value n8n shows.
6. Copy the **Client ID** and **Client secret**.
7. **Audience → Publish app** (status **In production**). In Testing mode Google consent and tokens expire after seven days, so NOVA would lose access every week. After publishing, sign-in shows "Google hasn't verified this app": that's expected for your own app; choose **Advanced → Go to NOVA**. Unverified apps are limited to a small number of users, which is fine for personal use.

### B. Connect the four credentials in n8n

1. Create the Gmail, Google Calendar, Google Sheets and Google Docs credentials from the table above, all with the **same** Client ID and Client secret.
2. Click **Sign in with Google** in a browser profile or private window where **only the assistant account** is signed in. With several Google accounts signed in, it's easy to approve the wrong one: everything looks fine, against the wrong mailbox.
3. On Google's consent screen **tick every permission checkbox**. Google lets you untick some; the credential still saves, then fails later with a 403.
4. Check that each credential shows as connected.

Deploying to AWS later? You'll export these four credentials once; see [Before you deploy](../production/before-you-deploy.md).

## Firecrawl (Level 2: reading job posting URLs)

1. Create a Firecrawl account and API key; check its current free-tier limits.
2. In n8n: **Credentials → Add credential → Header Auth**. Name: `Authorization`. Value: `Bearer ` followed by your key.
3. Select it on the `Scrape with Firecrawl` node.

## Later providers

- Prefer each provider's dedicated n8n credential when available. Otherwise configure Header Auth exactly as current provider documentation requires; do not assume `Bearer` format.
- A Supabase service-role key bypasses Row Level Security. It must never appear in client content, screenshots, Git, or learner input.
- Telegram inbound webhooks to local-only n8n require deliberately configured public HTTPS; that is not part of Chapter 0.

Record only credential type, purpose, pass/fail, date, and scope notes in the [verification record](../../tests/session-00-environment-verification.md). Never record key fragments, tokens, secrets, credential IDs, or chat IDs.

## Common errors

| Symptom | Fix |
|---|---|
| OpenAI 401 | Replace/revoke the invalid project key |
| OpenAI quota/billing error | Review project billing and limits; do not repeatedly retry |
| Google `redirect_uri_mismatch` | Copy the exact n8n redirect URI into the Web OAuth client |
| Google access blocked or "access denied" | Add the account under Audience → Test users, and check the APIs are enabled |
| Google 403 later, although the credential connected | A permission box was unticked at consent | Reconnect the credential and tick every box |
| Google `invalid_grant` after about a week | App still in Testing mode | Publish the app (step A7) and reconnect |
| Provider 403 | Check the current contract and grant only the minimum missing permission |

## Navigation

[← Docker installation](docker-installation.md) · [Chapter overview](README.md) · [Next: Sample data →](sample-data-setup.md)

---

Sanjay Negi — Senior Principal Software Engineer | Gen-AI Architect · [MIT License](../../LICENSE)
