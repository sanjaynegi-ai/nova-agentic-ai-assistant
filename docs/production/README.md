> **NOVA — Building Agentic AI Systems with n8n**  
> **Production** · From Raw LLMs to Proactive AI Assistants: A Hands-on Engineering Journey.

# From local n8n to production on AWS

[NOVA](../../README.md) / [The Four Levels](../four-levels/README.md) / **Production on AWS**

**Status:** Static Validated (Terraform and workflows checked by CI; not yet deployed and Runtime Verified)  
**Estimated time:** 60 minutes for the one-time setup, about 10 minutes per deploy

## Purpose

Everything so far ran on `localhost`. This chapter puts NOVA on AWS with a public HTTPS address, so other services, such as an ElevenLabs voice agent, can call it. The deploy and the undeploy are each one manual GitHub Action, and Terraform creates and deletes every AWS resource.

The deploy is **zero-touch**: when it finishes, the n8n owner account exists, every credential is in place and selected in the workflows, and the voice gateway is live. You never log in to the server to finish setup.

## What changes between local and production

| Concern | Local (`compose.yaml`) | Production (`deploy/aws/`) | Why |
|---|---|---|---|
| Address | `http://localhost:5678` | `https://<your-domain>/webhook/...` | Other services need a public HTTPS URL |
| What is public | Nothing | **Only `/webhook/*`**. Editor, API and forms return 404 | The editor holds your OpenAI and Google credentials |
| Editor access | Browser on your laptop | Private **SSM tunnel**; no SSH, no open admin port | Nothing to brute-force |
| HTTPS | None | Caddy, automatic Let's Encrypt certificate | Required by most callers, including ElevenLabs |
| Secrets | `.env` and the n8n editor on your laptop | You enter API keys once as GitHub environment secrets; the deploy copies them to encrypted AWS Parameter Store; the server reads them with its own role | Never in Git, never in logs or deploy commands |
| Setup | Owner account and credentials by hand | Owner created, credentials imported and bound to workflows by the deploy | Repeatable; no clicking on a production server |
| Data | Docker volume on your laptop | Separate encrypted EBS disk mounted at `/srv/nova-data` | Survives container restarts, redeploys and server replacement |
| AWS access from GitHub | — | OIDC: short-lived credentials, role limited to this repo's `production` environment | No long-lived AWS keys to leak |
| Infrastructure | Docker on your laptop | Terraform: EC2, Elastic IP, security group, IAM role, S3 | Repeatable and fully removable |
| Releases | Import by hand | Versioned bundle in S3, deployed with SSM Run Command, last 3 kept | Traceable and roll-back friendly |
| Change control | You | CI on every push; deploy and destroy need your approval in GitHub | Same "human holds the merge button" idea as Level 4 |
| Data retention | n8n default | Executions pruned after 7 days | Execution data contains emails and personal data |

## Architecture

```
GitHub Actions ──OIDC──▶ AWS role (production environment only)
   │  terraform apply                     │
   ▼                                      ▼
S3: Terraform state (locked)     EC2 (Amazon Linux 2023, Elastic IP)
S3: release bundles ──SSM Run Command──▶ docker compose:
                                            Caddy :443 ──/webhook/*──▶ n8n :5678 (127.0.0.1 only)
ElevenLabs / any caller ──HTTPS──▶ Caddy        ▲
You ──SSM port-forwarding tunnel──────────────────┘  (editor at http://localhost:5678)
```

- Port 22 is closed. Ports 80 and 443 are open; 80 is used only for certificate issuance and redirects.
- The Level 4 code factory and Gitea stay local. Agents that open pull requests have no reason to be on the internet.
- Levels 1–3 and the [voice gateway](../../workflows/production/README.md) are deployed.

### Where the data lives

n8n stores everything (owner, credentials, workflows, executions) in a SQLite database. On AWS that database and Caddy's certificates are on a **separate EBS disk**, not on the server's root disk and not in S3:

- **Docker restart or redeploy:** data kept.
- **Server replaced by Terraform** (for example after changing the instance type): the disk is detached and reattached; data kept.
- **Destroy:** the disk is deleted with everything else, as intended.

S3 is not used because it is object storage: a database needs a disk with file locking, and mounting S3 as a drive corrupts or slows SQLite. For data that must outlive a destroy, add scheduled EBS snapshots, or move n8n to a managed Postgres database (see "What this setup is not").

## One-time setup

Follow **[Before you deploy](before-you-deploy.md)** once. It covers, with your own accounts:

1. Tools on your laptop
2. Forking this repository and enabling Actions
3. Running NOVA locally
4. Google Cloud project, OAuth client and publishing status
5. Google consent and credential export
6. AWS bootstrap: Terraform state bucket and the GitHub deploy role
7. GitHub variables and the `production` environment
8. GitHub secrets

Why remote state? Deploy and destroy run on fresh GitHub machines. If the Terraform state were on your laptop, the destroy job wouldn't know what exists. The S3 bucket also locks the state, so two runs can't change AWS at the same time.

## Deploy

1. **Actions → Deploy to AWS → Run workflow**.
2. Approve the run when GitHub asks (the `production` environment).
3. Wait about 10–15 minutes. The run:
   - copies your secrets into Parameter Store,
   - creates or updates the AWS resources with Terraform,
   - mounts the data disk, starts n8n and Caddy,
   - creates the owner account (first deploy only),
   - imports credentials and workflows with credentials already selected,
   - publishes the voice gateway,
   - and tests it end to end.
4. The run summary shows the public URLs, the owner email, and the commands to read the owner password and voice secret.

Without your own domain, the address looks like `https://13-233-1-2.sslip.io`. sslip.io is a free DNS service that maps that name to the IP address, so Caddy can get a real certificate.

The smoke test at the end checks that HTTPS works, that the n8n API is *not* reachable publicly, that the gateway rejects calls without the secret, and that a real job search through the gateway succeeds. The deploy fails if any of these fail.

## Use it

**Call the gateway** from your laptop. Read the secret first (the command is in the run summary):

```bash
SECRET=$(aws ssm get-parameter --region ap-south-1 --with-decryption --name /nova/voice-gateway-secret --query Parameter.Value --output text)
curl -X POST "https://<your-domain>/webhook/nova-voice/search-jobs" \
  -H "Authorization: Bearer $SECRET" -H "Content-Type: application/json" \
  -d '{"q": "python developer", "country": "India"}'
```

Expected: JSON with `status`, a `speech` sentence and up to 3 jobs. Without the header, n8n returns 403.

**Open the editor** (optional, everything already works): start the tunnel with the command from the run summary, browse to http://localhost:5678, and log in with `NOVA_OWNER_EMAIL` and the password from `/nova/owner-password`.

Next: [connect an ElevenLabs voice agent](elevenlabs.md).

## Redeploy after changes

Run **Deploy to AWS** again. Every deploy re-imports the workflows and credentials from the repository and GitHub secrets, already bound together, so nothing needs re-selecting.

**The repository is the source of truth.** Changes made in the production editor are replaced on the next deploy. Change workflows locally, commit, let CI pass, then deploy. Executions and the owner account are kept on the data disk. To rotate a key, update the GitHub secret and deploy again.

## Undeploy

**Actions → Destroy AWS deployment → Run workflow**, type `destroy nova`, approve. Terraform deletes the server, the data disk and **all n8n data on it**, the Elastic IP, the security group, the instance role and the release bucket. The workflow then deletes every parameter under `/nova` in Parameter Store, including the API keys copied from GitHub. Your GitHub secrets stay, so the next deploy can rebuild everything.

Kept: the state bucket and the GitHub role from the bootstrap. To remove those too, empty the state bucket in the S3 console, then run `terraform destroy` in `infra/bootstrap`.

## Cost

Check current prices on the AWS pricing pages; these are rough guides.

| Item | Rough cost |
|---|---|
| EC2 `t3.small` running all month | the main cost; stop the instance between sessions or destroy and redeploy |
| Elastic IP | AWS charges for public IPv4 addresses, attached or not |
| 20 GB root disk + 10 GB data disk (gp3), S3 | small |
| SSM Parameter Store | standard parameters are free; a Google credential larger than 4 KB uses the paid advanced tier |
| OpenAI and ElevenLabs | usage-based; set limits in both accounts |

## What this setup is not

This is a single-server, demo-grade production path. Before running it for a client you would add:

- **Backups** of the n8n volume (for example EBS snapshots with AWS Backup). Destroy deletes everything.
- A managed **Postgres** database instead of n8n's default SQLite, and n8n **queue mode** with workers for load.
- **Monitoring and alerts**: health checks, error workflows, logs shipped off the server.
- **Rate limiting** on public webhooks, and secret rotation.
- **Evals** in CI for the agent and team prompts, not just the logic tests here.

Each of these maps to a real failure mode: losing data, slowing down under load, failing silently, or being abused.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` | Job not in the `production` environment, or wrong repo name in the bootstrap | Check `github_repository` in `terraform.tfvars` and the environment name |
| `Error acquiring the state lock` | Another deploy or destroy is running, or one was cancelled | Wait. If nothing is running, remove the `.tflock` object next to the state file in S3 |
| "did not come online in SSM" | First boot still installing Docker, or no outbound internet | Rerun the workflow. Check the instance's system log in the EC2 console |
| Smoke test "HTTPS not ready" | Certificate not issued yet, or sslip.io rate limited | Rerun after a few minutes, or set `NOVA_DOMAIN_NAME` to your own domain |
| Webhook returns 404 | Gateway not published | Check the deploy log for "Publishing the voice gateway"; rerun the deploy |
| "Owner setup failed" | n8n changed its internal setup endpoint (after a version change) | Pin the previous n8n version, or create the owner once through the tunnel and rerun |
| Credential import fails | Export was not decrypted, or wrong type in the wrong secret | Re-export with `--decrypted`; the log names the secret at fault |
| Gmail stops working after a week | OAuth consent screen in Testing mode | Set it to In production, redo step 5 for Google secrets, redeploy |
| Tunnel command fails | Session Manager plugin missing | Install the plugin for the AWS CLI |

## Navigation

**Previous:** [Before you deploy](before-you-deploy.md) · **Next:** [Connect an ElevenLabs voice agent](elevenlabs.md)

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
