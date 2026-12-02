> **NOVA — Building Agentic AI Systems with n8n**  
> **Production** · From Raw LLMs to Proactive AI Assistants: A Hands-on Engineering Journey.

# Before you deploy: one-time manual steps

[NOVA](../../README.md) / [Production on AWS](README.md) / **Before you deploy**

**Status:** Static Validated (steps checked against the repository; not yet run end to end)  
**Estimated time:** 60–90 minutes, once

## Purpose

After this checklist, every deploy is one click in GitHub Actions with no manual steps on the server. Everything here is done **once**, with **your own** accounts. Nothing in this repository is tied to the author's accounts: you bring your own GitHub fork, AWS account, Google account and API keys.

## Can I use this from a fork?

Yes. Fork the repository, add your own settings and secrets to **your** fork, and deploy into **your** AWS account.

| Thing | Copied by a fork? | What you do |
|---|---|---|
| Code, workflows, Terraform, GitHub Actions files | Yes | Nothing |
| GitHub Actions enabled | **No**: disabled on new forks | Enable them once (step 2) |
| Repository variables, environments, secrets | **No**: never copied | Create your own (steps 7–8) |
| AWS resources | No | Created in your account by the bootstrap and deploy |
| Google project, OAuth client, consent | No | Create your own (steps 4–5) |

Your fork is public if the original is. That is safe: secrets in GitHub environments are never visible to anyone, including people who view or fork your repository. Never commit a secret, a `.env` file, a `terraform.tfvars` file or a credential export. CI blocks the most common mistakes.

## Accounts you need

You can use different email addresses for different services. They don't need to match.

| Account | Used for | Notes |
|---|---|---|
| GitHub | Your fork, CI and the deploy workflows | Free plan is enough for a public fork |
| AWS | The server | Admin access needed once, for the bootstrap |
| Google account A ("assistant account") | The mailbox, calendar, Sheets and Docs NOVA works with | A separate account just for NOVA is a good idea while learning |
| Google account B (optional) | Owns the Google Cloud project | Can be the same as account A; using A for both is simplest |
| OpenAI | Models | Set a monthly usage limit first |
| Firecrawl | Reading job posting URLs | Optional; scraping is skipped without it |
| ElevenLabs | Voice agent | Optional; see [ElevenLabs](elevenlabs.md) |

## Step 1 — Tools on your laptop

- Git, Docker Desktop (or Docker Engine with Compose v2)
- AWS CLI, signed in to your account: `aws sts get-caller-identity` works
- AWS **Session Manager plugin** for the AWS CLI (only to open the private editor)
- Terraform 1.10 or later

## Step 2 — Fork and enable Actions

1. On GitHub, **Fork** this repository to your account.
2. In your fork, open the **Actions** tab and select **I understand my workflows, go ahead and enable them**.
3. Clone **your fork** (not the original):

```bash
git clone https://github.com/<your-github-user>/nova-agentic-ai-assistant.git
cd nova-agentic-ai-assistant
```

Push any small change to a branch and check that **CI** passes in the Actions tab.

## Step 3 — Run NOVA locally first

Follow [Chapter 0](../00-getting-started/README.md) to start n8n locally. You need a working local n8n for the Google step below, and it's where you test changes before deploying.

## Step 4 — Google Cloud project and OAuth client

Follow **[Credentials setup → Google, part A](../00-getting-started/credentials-setup.md#a-google-cloud-project-and-oauth-client-once)**. Don't skip its last step, **Publish app**: in Testing mode Google tokens expire after seven days, and the deployed NOVA would silently lose access every week.

## Step 5 — Consent and export the Google credentials

1. In your **local** n8n, follow **[Credentials setup → Google, part B](../00-getting-started/credentials-setup.md#b-connect-the-four-credentials-in-n8n)**: four credentials, signed in with the assistant account, every permission ticked.
2. Check that each credential shows as connected.
3. Export each one decrypted. Find a credential's ID in its URL in n8n:

```bash
docker compose exec n8n n8n export:credentials --id=<credential-id> --decrypted --output=/tmp/cred.json
docker compose exec n8n cat /tmp/cred.json
docker compose exec n8n rm /tmp/cred.json
```

4. Keep each output only long enough to paste it into GitHub in step 8. It contains your client secret and refresh token. Never save it in the repository, a chat or a shared document.

## Step 6 — AWS bootstrap (state bucket and deploy role)

```bash
cd infra/bootstrap
cp terraform.tfvars.example terraform.tfvars
# edit terraform.tfvars: github_repository = "<your-github-user>/nova-agentic-ai-assistant", and your region
terraform init
terraform apply
```

It prints three values for step 7. If it fails because the GitHub OIDC provider already exists in your AWS account, set `create_github_oidc_provider = false` and apply again.

Keep `infra/bootstrap/terraform.tfstate` on your laptop (it's gitignored). You need it to remove the bootstrap later.

## Step 7 — GitHub variables and environment

In **your fork**: **Settings → Secrets and variables → Actions → Variables → New repository variable**:

| Variable | Value |
|---|---|
| `AWS_REGION` | From the bootstrap output |
| `AWS_ROLE_ARN` | From the bootstrap output |
| `TF_STATE_BUCKET` | From the bootstrap output |
| `NOVA_OWNER_EMAIL` | Email for the n8n owner login on the server (any address you control) |
| `NOVA_TRACKER_SHEET_ID` | Optional. ID from the URL of your career tracker sheet, which must be owned by or shared with account A |
| `NOVA_DOMAIN_NAME` | Optional. Your own domain, with an A record to the server IP. Leave unset to use a free sslip.io address |
| `NOVA_TIMEZONE` | Optional. IANA time zone for schedules and calendar times, for example `Europe/London`. Default `Asia/Kolkata` |

Then **Settings → Environments → New environment** named exactly `production`. Under **Deployment protection rules**, enable **Required reviewers** and add yourself. The AWS role only trusts jobs in this environment, so nothing reaches AWS without your approval.

Required reviewers are available on GitHub's free plan for **public** repositories. If you make your fork private on a free plan, the option may not be offered. The deploy still works, but without the approval step, so anyone with write access to your fork could deploy.

## Step 8 — GitHub secrets

**Settings → Environments → production → Environment secrets → Add secret**:

| Secret | Value |
|---|---|
| `OPENAI_API_KEY` | Your OpenAI key |
| `FIRECRAWL_API_KEY` | Your Firecrawl key (only the key, without `Bearer`) |
| `GOOGLE_GMAIL_CREDENTIAL` | The whole Gmail export from step 5 |
| `GOOGLE_CALENDAR_CREDENTIAL` | The whole Google Calendar export |
| `GOOGLE_SHEETS_CREDENTIAL` | The whole Google Sheets export |
| `GOOGLE_DOCS_CREDENTIAL` | The whole Google Docs export |

Leave out any you don't use; the deploy warns and skips it. You never create the server's owner password or the voice gateway secret: Terraform generates them.

## Step 9 — Deploy

**Actions → Deploy to AWS → Run workflow**, then approve. Continue with [Production on AWS](README.md#deploy).

## Step 10 — Check again after 8 days

Run a Gmail request through NOVA eight or more days after the Google consent. If it fails with `invalid_grant`, the Google app is still in Testing mode or the token was revoked. Publish the Google app (step 4), redo steps 5 and 8, then deploy again.

## When you must redo a manual step

| Event | Redo |
|---|---|
| You change assistant account A's password | Steps 5, 8, deploy. Google revokes Gmail tokens on a password change |
| You remove NOVA in Google Account → Security → Third-party access | Steps 5, 8, deploy |
| You regenerate the OAuth client secret or delete the Google project | Step 4 (new client), 5, 8, deploy |
| A Google credential is unused for about 6 months | Steps 5, 8, deploy |
| You rotate an OpenAI or Firecrawl key | Step 8 for that key, deploy |
| You rename or move your fork | Step 6 (`github_repository`), then `terraform apply` in `infra/bootstrap` |

## Navigation

**Previous:** [Level 4 — Code Factory](../four-levels/level-4-code-factory.md) · **Next:** [Production on AWS](README.md)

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
