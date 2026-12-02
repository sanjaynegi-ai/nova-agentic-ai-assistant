# Session 2 workflow snapshots

| File | Workflow name | Workflow ID | State |
|---|---|---|---|
| `nova-search-jobs.json` | NOVA - Search Jobs | `novaSearchJobs01` | Static Validated |
| `nova-scrape-job.json` | NOVA - Scrape Job | `novaScrapeJob001` | Static Validated |
| `nova-tailor-resume.json` | NOVA - Tailor Resume | `novaTailorRes001` | Static Validated |
| `nova-main-agent-session-02.json` | NOVA - Main Agent | `novaMainAgent001` | Static Validated |

Sanitized and fixed from the n8n Cloud reference workflows. Not yet Runtime Verified on the Docker n8n 2.49.5 environment.

## Import order

**Recommended:** run `scripts/local/import-workflows.ps1` (Windows) or `bash scripts/local/import-workflows.sh` with the level number. It uses n8n's command line, which keeps workflow IDs. The **Import from File** button assigns new IDs, so you would have to re-select every linked workflow by hand. The order below matters only for manual imports.

Import the three specialist workflows **first**, then the main agent. The main agent's tool nodes call the specialists by workflow ID.

1. `nova-search-jobs.json`
2. `nova-scrape-job.json`
3. `nova-tailor-resume.json`
4. `nova-main-agent-session-02.json` (replaces the Session 1 main agent, which has the same ID)

After importing, open each tool node in the main agent (`search_jobs`, `scrape_job`, `tailor_resume`) and confirm it points to the right workflow. **If n8n gave a workflow a new ID on import, re-select it from the list.** Whether IDs are kept depends on how you import; check this on your n8n version before the session.

## Credentials and placeholders

| Workflow | Node | Set up |
|---|---|---|
| Search Jobs | — | None. The Himalayas API needs no key. A free key gives higher rate limits. |
| Scrape Job | `Scrape with Firecrawl` | Header Auth credential: name `Authorization`, value `Bearer <your Firecrawl key>` |
| Tailor Resume | `Analyze and Tailor` | OpenAI API |
| Tailor Resume | `Read Candidate Profile`, `Update Tracker` | Google Sheets OAuth2. Replace document ID `RESELECT_IN_N8N` with your career tracker sheet. Tabs are selected by name: `CandidateProfile` and `Applications` (from `sample-data/`). |
| Tailor Resume | `Create Resume Doc`, `Write Resume Content` | Google Docs OAuth2. Folder is `default` (My Drive); change it if you want a specific folder. |
| Main Agent | as Session 1 | OpenAI, Gmail, Google Calendar |

## Changes from the Cloud reference

**Search Jobs**
- Fixed: duplicate `company` input removed, `timezone` input added.
- Fixed: the HTTP error output is now connected. Before, a timeout or 429 returned nothing to the agent.
- Inputs are normalised, so `senior`, `full-time` or `RECENT` are accepted.
- Validation returns the specific field, value received and allowed values, so the agent can correct its call.
- When `max_results` hides jobs on the current page, the response says so (`more_on_this_page`). Before, those jobs were silently skipped.
- Expired jobs are removed and results carry Himalayas attribution, as the API terms require.

**Scrape Job**
- Fixed: the `If` node had placeholder conditions and the failure path went nowhere.
- Added URL checks (must be http(s), no local or private addresses), HTTP error handling, and a check of the page's own status code (a 404 page is not a job description).
- Long pages are truncated to 12,000 characters, and output is labelled as untrusted content.
- Added a Manual Trigger test harness.

**Tailor Resume**
- Fixed: the candidate lookup ignored `candidate_id` and always used `C001`.
- Fixed: the tracker always wrote status `success` instead of `Resume Prepared`, and `updated_at` was never written.
- Fixed: the `If` node had placeholder conditions.
- The model's JSON is parsed once, with validation of every field. Before, invalid JSON crashed the workflow.
- Every failure (bad job_guid, closed job, missing candidate, model failure) returns a clear status and message, and no document is created on failure.
- The job description is wrapped in `<job_description>` tags and the prompt says to ignore instructions inside it.
- The workflow ends with a single result for the agent, including `resume_url`.
- Known limit: calling it twice for the same job creates two Google Docs (the tracker row is updated, not duplicated).

**Main Agent**
- Session 1 changes, plus three workflow tools with described inputs.
- `search_jobs` now passes `q`, `country`, `seniority`, `employment_type`, `sort`, `page` and `max_results`. The Cloud version passed a single `keyword` field that the new search workflow does not read.
- System prompt versioned as [`prompts/nova-system-prompt-session-02.md`](../../prompts/nova-system-prompt-session-02.md).

## Test cases (not yet run)

Run each specialist with its Manual Trigger before testing through the agent.

| ID | Workflow | Input | Expected |
|---|---|---|---|
| S2-T1 | Search Jobs | Test Input as shipped | `status: success`, up to 5 jobs, attribution present |
| S2-T2 | Search Jobs | `seniority: "junior"` | `status: invalid_input`, error lists allowed seniority values |
| S2-T3 | Search Jobs | `q: "zzqxv nonexistent"` | `status: no_results` |
| S2-T4 | Search Jobs | Disconnect network or set URL to an invalid host | `status: api_error` with detail |
| S2-T5 | Scrape Job | A real public job posting URL | `status: success`, job text present |
| S2-T6 | Scrape Job | `job_url: "http://localhost:5678"` | `status: invalid_input` |
| S2-T7 | Tailor Resume | A `job_guid` from S2-T1, `candidate_id: C001` | `status: success`, Google Doc created, tracker row updated |
| S2-T8 | Tailor Resume | `job_guid: "job-123"` | `status: invalid_input`, no document created |
| S2-T9 | Main Agent | "Find senior Python remote jobs open to India" | Calls `search_jobs`; real jobs with links; Himalayas named |
| S2-T10 | Main Agent | "Tailor my resume for the second one" | Calls `tailor_resume` with that job's guid; reports the doc link; says nothing was submitted |

Record results in `tests/` before changing any state to Runtime Verified.
