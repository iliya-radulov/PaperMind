# Screening tool: spec v0.1

## 1. Goal

Before any extraction, search the literature libraries by topic, screen the results, and send only the papers you pick into the existing pipeline. Searching changes nothing in the catalog.

**Non-goals:** no auto-approval; no paywall bypass; no redistribution of PDFs or the corpus; no change to extraction, tiers or the advisor.

## 2. Workflow

1. **Search.** Choose the libraries (OpenAlex, arXiv; Zenodo later) and a topic, plus optional filters, and click Search.
2. **Review.** A results table shows each candidate with title, authors, year, venue, an open-access badge, a link, and a catalog badge: "already in catalog (approved, staged or rejected)" or "new".
3. **Select.** Tick rows, open the abstract in a side pane, and dismiss the ones you don't want.
4. **Fetch and stage.** The selected papers are downloaded and triaged by the existing fetchers. Staged only.
5. **Extract.** A separate, explicit step per staged paper.

## 3. Sources

Each source is an adapter with one function: `search(query, filters) -> list[Candidate]`.

| Field | Notes |
|---|---|
| `source`, `source_id` | OpenAlex W-number, arXiv id |
| `doi` | canonical ID, per policy |
| `title`, `authors`, `year`, `venue` | |
| `abstract` | for screening |
| `oa_status`, `license` | |
| `pdf_url`, `landing_url` | link to open |
| `manuscript_version` | submitted, accepted or unknown, as already stored |
| `language` | the existing English filter |

OpenAlex uses its title-and-abstract search and arXiv uses its Atom API, both through the existing code (`src/fetch_openalex.py`, `src/fetch_arxiv.py`). Zenodo comes later, behind the same adapter.

## 4. Deduplication

- DOI is the key, with the OpenAlex id, arXiv id and normalized title as fallbacks.
- Candidates already in the catalog are badged and greyed out, with an override.
- Dismissed memory: papers you dismiss are remembered, so repeated searches don't show them again unless you ask.

## 5. Rules

- Open access only. The existing host allowlist, SSRF guards and wall detection are reused. No paywall bypass.
- Polite fetching. The existing rate limits apply, including the arXiv cooldown.
- Any API key or `mailto` comes from the environment, not from the UI. Don't put personal details into queries or headers.
- Nothing downloads until you click Fetch.
- Private corpus: all PDFs and results stay in the gitignored `data/` area.

## 6. UI

Tab 4 in the current app, with:
- a library multiselect
- a topic box (free text) and an optional family preset
- a year filter, an open-access-only checkbox and a max-results field
- a results table with multi-row selection
- an abstract and links pane
- the buttons **Fetch & stage selected** and **Dismiss selected**

## 7. Persistence

A small table for screening results and statuses (new, selected, fetched, dismissed), added through a migration like the earlier ones. It lets dismissed papers stay dismissed across sessions.

## 8. Extraction from the UI (last phase)

Extraction takes about 8-10 minutes, so it runs as a background job with progress and a log. To keep the blind-gate discipline, every run records the code commit, the model and the prompt versions in `audit_runs`. The CLI stays the source of truth.

## 9. Phases and review gates

| Phase | Scope |
|---|---|
| S1 | Search only (OpenAlex and arXiv), the results table, the catalog badge and dedup |
| S2 | Select, then fetch and stage |
| S3 | Extraction job runner |
| S4 | Zenodo, saved searches |

Each phase's diff is reviewed before the next one starts.

## 10. Acceptance criteria

- Zero-LLM tests with mocked HTTP: no network access in the tests.
- Tests for DOI dedup, the already-in-catalog badge, the open-access-only filter, the host-allowlist guard and the dismissed memory.
- A Streamlit smoke test for Tab 4.
- A manual run on two real topics on the user's machine (the review session cannot reach OpenAlex or arXiv).
- Verified that nothing downloads before an explicit click, and that nothing is ever auto-approved or auto-extracted.

## Open questions (recommended answers)

1. Tab 4 in the existing app, or a separate app? **Tab 4**, since it shares the catalog and the curation workflow.
2. Free-text topics or the existing families? **Both**: a free-text box, plus the families as presets.
3. Zenodo now or later? **Later (S4)**, once the adapter works.
4. Extraction from the UI? **Yes, but last (S3)**, with commit and model logging.
