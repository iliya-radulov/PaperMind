# S3 spec: extraction job runner

Status: v0.1, 2026-12-16. Companion to `screening_tool_spec.md`.
Decisions confirmed by the user: jobs run strictly sequentially; a job does not survive an app restart (papers stay staged and are re-queued).

## Goal
Select staged papers, run the existing extraction on them one after another, watch progress, and end with each paper in Tab 3 for manual curation. Nothing is approved automatically.

## 1. Scope
- **In S3:** job queue, sequential runner, progress and log UI, cancel, interrupted-job handling, audit logging.
- **Not in S3:** Zenodo, saved searches (S4), parallel extraction, jobs that survive a restart, any change to the extraction logic itself.

## 2. Eligible papers
- Only papers with `rag_status` = staged and no extraction run yet. A paper already extracted is excluded by default.
- Papers triaged `rejected` are not selectable, unless the user clicks an explicit override with a reason.
- Re-extracting an already extracted paper needs a confirm checkbox and a reason, both logged. Never silent, in line with "run once at frozen code".

## 3. Data model (additive, idempotent migration)
- `extraction_jobs`: `job_id`, `created_at`, `started_at`, `finished_at`, `status` (queued / running / done / cancelled / interrupted), `code_commit`, `model`, `prompt_versions`, `worker_pid`, `log_path`.
- `extraction_job_items`: `job_id`, `paper_id`, `position`, `status` (queued / pass1 / pass2 / verify / done / failed / skipped / interrupted), `started_at`, `finished_at`, `error`, `rows_written`.
- Each finished paper also gets its usual `audit_runs` entry. The job's commit, model and prompt versions are recorded there too.

## 4. Runner
- The worker is a separate process running the same extraction code path as the CLI, e.g. `python -m src.run_extraction_job --job-id N`. This keeps CLI and UI results identical. Add a parity test, as in S2.
- Strictly sequential, one paper at a time, in queue order.
- One transaction per paper. A failed paper leaves no partial rows, the job continues with the next paper, and the error is saved on the item.
- Backup before the batch: copy `data/catalog.sqlite` to `catalog.sqlite.bak_pre_job_<id>` before the first paper.
- Pre-flight check: before starting, verify that Ollama is reachable and the model is available. If not, the job does not start and the UI shows why. This avoids the silent triage failure seen in S2.
- One job at a time: a second job cannot start while one is running.

## 5. Cancel
- **Cancel:** stops after the current paper finishes. Remaining items become `skipped`.
- **Force stop:** kills the worker; the current paper's transaction rolls back. That item becomes `interrupted`.

## 6. Restart behaviour
- If the app or worker dies, the job is lost. This is accepted.
- On app start, any job still marked `running` whose PID is dead is set to `interrupted`. Its unfinished papers stay staged, with no half-written rows.
- The UI shows an "Interrupted" list with a **Re-queue** button ("reprocess"). It creates a new job for those papers. The old job stays in the history.
- Papers that finished before the interruption keep their results.

## 7. UI (Tab 4, new "Extraction jobs" section)
- Staged-papers table with checkboxes and an **Extract selected** button.
- Confirmation showing paper count, model, code commit and a rough time estimate.
- Live progress: job status, per-paper table with stage and error, log tail. Refresh button or short auto-refresh.
- Job history list.
- When a paper finishes, its Tab 3 row shows "extracted, awaiting curation".

## 8. Tests
- Queue ordering and sequential execution, with a mocked extractor.
- One paper fails mid-way: its rows roll back and the next paper still runs.
- Cancel and force stop behave as in section 5.
- Stale `running` job on app start becomes `interrupted`; its papers stay staged.
- Re-queue creates a new job without touching finished papers.
- Pre-flight failure when Ollama is down: no job starts, clear message shown.
- Re-extraction of an already extracted paper needs the confirm and reason, which are logged.
- CLI vs job runner produce identical rows for the same paper.

## 9. Review plan
Two stages, as with S2:
- **S3a:** tables, runner and tests, no UI.
- **S3b:** the Tab 4 section.

The reviewer checks each stage against this spec before anything is run live.
