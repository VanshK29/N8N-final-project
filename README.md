# AI Research Assistant Platform (n8n)

Modular n8n automation that collects research papers, summarises them with AI, organises references, and e-mails alerts and a weekly digest.
6 independent workflows, 74 functional nodes (+ 5 documentation sticky notes = 79 nodes). Integrations: **Groq / OpenAI-compatible LLM, arXiv API, Semantic Scholar API, Google Drive, Gmail, Google Sheets** (database).

Docs: [Architecture & problem analysis](docs/ARCHITECTURE.md) · [Presentation deck](docs/slides.html) · [Demo video script](docs/DEMO_SCRIPT.md)

## Workflows

| File | Workflow | Triggers |
|---|---|---|
| `workflows/RA-1 Research Topic Registration.json` | Research Topic Registration | Webhook |
| `workflows/RA-2 Paper Search & Collection.json` | Paper Search & Collection | Webhook + Cron (daily 07:00) |
| `workflows/RA-3 AI Summarization & Keyword Extraction.json` | AI Summarization & Keyword Extraction | Webhook |
| `workflows/RA-4 Reference Management & Repository.json` | Reference Management & Repository | 2 Webhooks + Cron (daily 08:00) |
| `workflows/RA-5 Weekly Digest & Notifications.json` | Weekly Digest & Notifications | Cron (Mon 09:00) + Webhook |
| `workflows/RA-6 Error Handler & Audit.json` | Error Handler & Audit | Error Trigger |

Flow: `register topic -> search -> AI summarize -> alert e-mail`, with the digest, citations and human approval running alongside.

## Setup (about 15 minutes)

You need n8n (cloud or self-hosted), a Google account, and an OpenAI API key (or any OpenAI-compatible provider).

1. **Database.** Upload `sheets/research-assistant-template.xlsx` to Google Drive, open it with Google Sheets and choose *File -> Save as Google Sheets*. Keep the tabs `Topics`, `Papers`, `AuditLog`.
2. **Drive folder.** Create an empty Drive folder for the paper notes.
3. **Credentials in n8n** (Credentials -> New). Use the standard OAuth sign-in for each:
   `Google Sheets OAuth2`, `Gmail OAuth2`, `Google Drive OAuth2`, `OpenAI`.
   Open each credential and copy its ID from the browser URL (`.../credentials/<ID>`).
4. **Configure.** Copy `config.example.json` to `config.json`, fill in the sheet URL, folder URL, your n8n base URL (e.g. `https://yourname.app.n8n.cloud`), admin e-mail and the 4 credential IDs, then run:
   ```bash
   python3 tools/configure.py        # writes ready-to-import files to dist/
   ```
5. **Import** every file in `dist/` (n8n -> Workflows -> Import from File). Import `06_*` first.
6. In **each of workflows 1-5**: Settings -> *Error workflow* -> pick *RA-6 Error Handler & Audit*.
7. **Activate** all six workflows (toggle at top right). Webhook URLs only work when a workflow is active.

Self-hosted shortcut: `n8n import:workflow --separate --input=dist/` keeps the workflow IDs, so step 6 is already done; then `n8n publish:workflow --id=<id>` for each.

## Try it

```bash
# register a topic (or open demo/topic-form.html)
curl -X POST http://localhost:5678/webhook/research-topic \
  -H 'content-type: application/json' \
  -d '{"email":"you@gmail.com","topic":"Federated Learning","keywords":"privacy, non-iid"}'
```
Within about a minute: confirmation e-mail, rows in `Papers`, notes in your Drive folder, an alert e-mail with Keep/Discard buttons for borderline papers, and entries in `AuditLog`.

| Endpoint | Use |
|---|---|
| `GET /webhook/repository-search?q=privacy&email=you@gmail.com` | Search your summarised papers |
| `GET /webhook/repository-search?q=privacy&format=bibtex` | Export BibTeX |
| `GET /webhook/paper-review?key=<dedupe_key>&decision=keep` | Human approval (the e-mail buttons call this) |

Search params: `q`, `topic_id`, `email`, `status` (`summarized` default, `needs_review`, `all`), `format` (`json`/`bibtex`), `limit`.

## Configuration

| What | Where |
|---|---|
| AI model, prompt | `Build Prompt` node in WF3 (`MODEL`, configured for `openai/gpt-oss-120b` on Groq) |
| Score thresholds (7 / 4) | `Parse AI Output` node in WF3 |
| Papers per run, claim timeout | `Limit Batch` node in WF3 (`MAX_PER_RUN = 1`, 15 min stale-claim recovery) |
| Digest lookback window | `Build Digests` node in WF5 (`WINDOW_DAYS = 60`) |
| Schedules | Schedule Trigger nodes (timezone Asia/Kolkata) |
| Other LLM provider (OpenAI, Gemini OpenAI-compatible) | change the URL in WF3 `OpenAI Summarize` and the model name |

## Tests (no n8n or accounts needed)

```bash
python3 tools/generate_workflows.py     # rebuilds workflows/ from src/code and the generator
node tests/test_code_nodes.js           # 53 checks: every Code node on realistic sample data
python3 tests/validate_workflows.py     # graph structure, event wiring, node settings
```
`tests/e2e/` runs the real workflows on a local n8n against mocked Google/OpenAI/arXiv APIs (needs `npm i n8n`).

## Repository layout

```
workflows/   importable n8n JSON (placeholders for sheet/folder/URL)
src/code/    readable source of every Code node
tools/       generate_workflows.py, configure.py, build_sheet_template.py
sheets/      template xlsx + schema.json
docs/        architecture, event flow, data model
demo/        topic-form.html (simple registration form)
tests/       unit, structure and end-to-end tests
```

## Submission checklist

| Requirement | Status |
|---|---|
| Problem analysis, architecture, event flow | `docs/ARCHITECTURE.md` |
| 4-6 workflows, 20-25+ nodes | 6 workflows, 74 functional nodes (79 incl. sticky notes) |
| Exported workflow JSON | `workflows/` |
| GitHub repo with README | this repo |
| Architecture diagram | Mermaid in `docs/ARCHITECTURE.md` (renders on GitHub) |
| Presentation slides (10-12) | `docs/slides.html` (12 slides, browser + `Ctrl+P` PDF) |
| Demo video (5-10 min) | Script & recording guide in `docs/DEMO_SCRIPT.md` |
