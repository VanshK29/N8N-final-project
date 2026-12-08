# AI Research Assistant: n8n Workflow Documentation

Dec 8, 2026 · @vanshh

## Overview

Six n8n workflows register research topics, collect papers from arXiv and Semantic Scholar, score and summarise them with an LLM, keep a searchable repository, and e-mail alerts and digests. Google Sheets is the database (tabs `Topics`, `Papers`, `AuditLog`). All six are marked active in the exports.

| Workflow | Trigger | Purpose |
| --- | --- | --- |
| RA-1 Topic Registration | `POST /webhook/research-topic` | Validate and save a topic, confirm by e-mail, start a search |
| RA-2 Paper Search | `POST /webhook/paper-search`; daily 07:00 | Fetch, merge, de-duplicate and store papers |
| RA-3 AI Summarization | `POST /webhook/paper-summarize` | Summarise, score and route papers |
| RA-4 Repository | `GET /webhook/repository-search`; `GET /webhook/paper-review`; daily 08:00 | Search, human review, citations |
| RA-5 Notifications | `POST /webhook/new-papers-alert`; Monday 09:00 | Instant alerts and digest |
| RA-6 Error Handler | Error Trigger | Log failures and e-mail the admin |

## RA-1: Research Topic Registration

**Input:** `email` (required), `topic` (required, 3–200 characters), `keywords` (string or list, up to 10), `name` (optional).

1. `Validate Input` normalises the payload and builds `topic_id` from a hash of e-mail and topic.
2. Invalid input returns HTTP 400 with an `errors` list.
3. `Save Topic` appends or updates the `Topics` row matched on `topic_id`.
4. A Gmail confirmation is sent (3 tries).
5. RA-2 is called with `topic_id`, an audit row is written, and HTTP 200 returns `status` and `topic_id`.

## RA-2: Paper Search & Collection

1. Load active topics and existing papers. A webhook run searches the supplied `topic_id`; a scheduled run searches all active topics (maximum 25).
2. For each topic, query arXiv (10 newest), wait 3 seconds, then query Semantic Scholar (10 results, from two years back).
3. Merge on normalised title, drop abstracts under 80 characters and known `dedupe_key` values.
4. Append up to 8 new papers per topic with `status = new`.
5. After the loop, call RA-3 and write an audit row.

## RA-3: AI Summarization & Keyword Extraction

1. Load papers with status `new` or `processing`. Claim them as `processing`; claims older than 15 minutes are taken over.
2. `MAX_PER_RUN` is 1, so each run handles one paper.
3. Send the abstract to Groq (`openai/gpt-oss-120b`, temperature 0.2, JSON output). The node is named `OpenAI Summarize`.
4. Route by relevance score:

| Result | Status | Action |
| --- | --- | --- |
| Score 7–10 | `summarized` | Save a Markdown note to Drive, update the row |
| Score 4–6 | `needs_review` | Update the row; user decides by e-mail link |
| Score 0–3 | `low_relevance` | Update the row; no alert |
| AI call or parse failure | `new` | Retried on a later run |

5. Call RA-5 and write an audit row.

## RA-4: Reference Management & Repository

- **Search:** parameters `q`, `topic_id`, `email`, `status` (default `summarized`), `format` (`json` or `bibtex`), `limit` (default 20, maximum 100). Every search term must match; title matches rank highest.
- **Citations:** daily at 08:00, fills missing `citation_bibtex` and `citation_apa` for summarised papers.
- **Review:** `?key=<dedupe_key>&decision=keep|discard` changes a `needs_review` paper to `summarized` or `rejected`, logs it and shows a result page.

## RA-5: Weekly Digest & Notifications

- **Instant alert:** one e-mail per user for `summarized` and `needs_review` papers with `alert_sent = no`, then marks them `yes`.
- **Digest:** Mondays 09:00, grouped by user and topic, top 5 per topic, up to 5 review items and 3 Semantic Scholar recommendations.

## RA-6: Error Handler & Audit

RA-1 to RA-5 name it as their error workflow. It writes an `ERROR` row to `AuditLog` and e-mails the admin with the failed node, message and execution link.

## Data model

| Tab | Key | Main fields |
| --- | --- | --- |
| `Topics` | `topic_id` | user\_email, user\_name, topic, keywords, active, created\_at, last\_searched\_at |
| `Papers` | `dedupe_key` | topic\_id, title, authors, abstract, source, status, relevance, summary, keywords, drive\_url, citations, alert\_sent, timestamps |
| `AuditLog` | none | timestamp, workflow, event, level, details, ref |

Status flow: `new` → `processing` → `summarized`, `needs_review` or `low_relevance`; `needs_review` → `summarized` or `rejected`.

## Setup

1. Create the spreadsheet with the three tabs and matching column headers, and a Drive folder for notes.
2. Connect Google Sheets, Gmail and Google Drive credentials, and supply a Groq API key.
3. Import RA-6 first and set it as the error workflow of the others.
4. Replace the sheet ID, folder ID, admin e-mail and instance base URL, then activate.
5. Check the instance time zone, since schedules follow it unless overridden.

## Known issues and recommendations

| Priority | Issue | Fix |
| --- | --- | --- |
| Urgent | A Groq API key is written in plain text in the RA-3 export | Revoke it, create a new one, store it as an n8n credential |
| High | Webhooks have no authentication; repository search returns all users' papers when `email` is omitted | Add webhook authentication and require a user filter |
| High | One paper per RA-3 run while RA-2 can add many, so a backlog builds | Raise `MAX_PER_RUN` within rate limits or add a schedule |
| Medium | Digest says "this week" but `WINDOW_DAYS` is 60 | Set it to 7 |
| Medium | Nodes set to continue on error (confirmation e-mail, workflow hand-offs, API fetches, Drive upload) do not trigger RA-6 for those failures | Check for error output and log it |
| Medium | E-mail link scanners could trigger Keep or Discard, as both are plain GET links | Add a confirmation step |
| Low | Re-registering a topic resets `created_at`; RA-2 never updates `last_searched_at` | Preserve the first and write the second |
