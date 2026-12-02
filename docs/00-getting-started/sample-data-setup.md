> **NOVA — Building Agentic AI Systems with n8n** · **Session 0 — Environment Setup**

# Fictional Sample Data Setup

[NOVA](../../README.md) / [Chapter 0](README.md) / **Sample data**

**Status:** Repository datasets static validated; Google fixtures require user action.

## Google Sheets

### Career tracker (needed from Level 2)

The quickest way: upload the ready-made workbook [`NOVA-Career-Tracker.xlsx`](../../sample-data/NOVA-Career-Tracker.xlsx) and convert it.

1. In Google Drive of the account NOVA uses: **New → File upload →** `NOVA-Career-Tracker.xlsx`.
2. Open it, then **File → Save as Google Sheets**. n8n's Google Sheets node works only with native Google Sheets, not with an `.xlsx` file stored in Drive.
3. Use the **converted** sheet from now on (you can delete the uploaded `.xlsx`).

| Tab | Contents | Used by |
|---|---|---|
| `CandidateProfile` | One fictional candidate, `C001` Alex Morgan, with a full master resume | Tailor Resume reads `candidate_id`, `name`, `master_resume` |
| `Applications` | Header only | Tailor Resume adds or updates one row per job, matched on `job_guid` |
| `SearchHistory` | Header only | Reserved for later sessions; no Level 1–4 workflow uses it yet |

Keep the tab names and column headers exactly as they are: the workflows find tabs by name and columns by header. The same data is available as CSV files ([`candidate-profile.csv`](../../sample-data/candidate-profile.csv), [`applications.csv`](../../sample-data/applications.csv), [`search-history.csv`](../../sample-data/search-history.csv)) if you prefer to build the sheet tab by tab with **File → Import**.

The resume is fictional. If you replace it with your own, don't commit your version to a public repository.

### Master data (later sessions)

Create `NOVA-Master-Data`:

| Tab | Import file |
|---|---|
| `UserPreferences` | [`user-preferences.csv`](../../sample-data/user-preferences.csv) |
| `Tasks` | [`tasks.csv`](../../sample-data/tasks.csv) |
| `InterviewHistory` | [`interview-history.csv`](../../sample-data/interview-history.csv) |
| `ResearchHistory` | [`research-history.csv`](../../sample-data/research-history.csv) |
| `ApprovalQueue` | [`approval-queue.csv`](../../sample-data/approval-queue.csv) |
| `ExecutionLogs` | [`execution-logs.csv`](../../sample-data/execution-logs.csv) |
| `EvaluationDataset` | [`evaluation-dataset.csv`](../../sample-data/evaluation-dataset.csv) |

Note the career tracker's **sheet ID**: the long value between `/d/` and `/edit` in its URL. Level 2 asks you to select this sheet in the Tailor Resume workflow, and the AWS deploy takes it as the `NOVA_TRACKER_SHEET_ID` variable. The sheet must be owned by, or shared as Editor with, the Google account NOVA uses.

For every import use comma separator and UTF-8, create/insert the named sheet, and confirm exact header order. Keep header-only sheets empty until verified workflows add fictional rows.

## Knowledge base

Create Drive folder `NOVA-Knowledge-Base` and upload:

- [`Remote-Work-Policy.pdf`](../../sample-data/knowledge-base/Remote-Work-Policy.pdf)
- [`Leave-Policy.pdf`](../../sample-data/knowledge-base/Leave-Policy.pdf)
- [`Alex-Project-Portfolio.pdf`](../../sample-data/knowledge-base/Alex-Project-Portfolio.pdf)

The PDFs are fictional upload fixtures, not ingestion evidence. Keep their Markdown sources for review.

## Gmail fixtures

Using dedicated demo accounts, place two fictional unread messages in the demo inbox:

| Subject | Intent |
|---|---|
| `Architecture review — NOVA demo` | Ask Alex to review a fictional architecture proposal |
| `Project update — Career Copilot demo` | Give a fictional delivery update with no real company/client data |

Do not contact real people. NOVA later prepares drafts only and never sends automatically.

## Calendar fixtures

Create in the demo calendar using `Asia/Kolkata`:

| Start | Duration | Title |
|---|---:|---|
| 10:00 | 30 minutes | `NOVA Architecture Review` |
| 14:00 | 45 minutes | `Career Copilot Project Update` |

Choose the next workshop test day, invite nobody, and record the exact fixture date in the verification record rather than relying on “tomorrow.”

Complete the [Session 0 verification record](../../tests/session-00-environment-verification.md) without resource IDs, public links, or personal account details.

## Navigation

[← Credentials](credentials-setup.md) · [Chapter overview](README.md) · [Session 0 verification](../../tests/session-00-environment-verification.md) · **[Next: The Four Levels →](../four-levels/README.md)**

---

Sanjay Negi — Senior Principal Software Engineer | Gen-AI Architect · [MIT License](../../LICENSE)
