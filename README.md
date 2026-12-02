# American Political Corruption Tracker

An open, searchable database of reported corruption, conflicts of interest, and abuses of power involving Donald Trump, his administration, and Republican officials, covering events from **January 20, 2025** onward. Built for [poidh bounty #1577](https://poidh.xyz/base/bounty/1577).

## What this is

- A static web app (`index.html`, no build step) with search, filters (person, organization, category, date range, status), a timeline, an entity-relationship network, a follow-the-money table, and per-event detail views with source links.
- A structured, publicly downloadable dataset: [`data.json`](data.json) and [`data.csv`](data.csv).

## Status labels (read this first)

Every event carries exactly one status so allegations are never presented as facts:

| Status | Meaning |
|---|---|
| `documented_fact` | Established by primary records or uncontested reporting (executive orders, court filings, official actions). |
| `allegation` | Claimed by a named source, lawmaker, watchdog, or expert; not adjudicated. Summaries attribute the claim to its source. |
| `investigation` | An investigation or inquiry has been opened or formally requested; no conclusion reached. |
| `official_finding` | A court, inspector general, or other official body has issued a ruling or finding. |

Summaries attribute claims to their sources (e.g. "Senators alleged…", "ProPublica reported…") and include official responses where the cited reporting provides them.

## Data-collection methodology

1. **Source standard.** Events are drawn from credible investigative journalism, public records, court documents, government databases, and watchdog reporting (e.g. ProPublica, NPR/AP reporting, CREW, Senate and court records, SEC and White House primary documents). Each event stores the actual source URLs used.
2. **Verification.** Dates, amounts, and quotes are taken from the cited sources only. Figures are recorded with a `money_note` explaining exactly what the number represents and who reported it.
3. **Status assignment.** The status reflects the strongest verified characterization at time of entry: an unadjudicated claim stays `allegation` even if widely reported; only court/official rulings become `official_finding`.
4. **Attribution.** All reporting remains the work of its original creators. This project links to originals and encourages readers to support them; inclusion does not imply any source's endorsement of this project.

## How to add an event (repeatable process)

1. Find the event in at least one credible source; prefer a primary record (court filing, executive order, official release) plus independent reporting.
2. Append an object to `events` in `data.json` with: `id` (kebab-case slug), `date` (YYYY-MM-DD), `date_precision` (`day` or `month`), `title`, `category`, `status` (one of the four above), `people`, `organizations`, `money_usd` (number or `null`), `money_note` (what the figure is and who reported it), `summary` (attributed, distinguishing allegation from fact), and `sources` (list of `{"name", "url"}`).
3. Regenerate `data.csv` from `data.json` (one row per event; `people`, `organizations`, and source lists joined with `; `).
4. Reload `index.html` — filters, timeline, network, and money table are all derived from the dataset, so no code changes are needed.
5. If an event's status changes (e.g. an investigation produces a finding), update its `status` and `summary`, and keep the original sources alongside the new one so the record shows its history.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## License

MIT — see [LICENSE](LICENSE). Source articles and documents remain under their creators' rights; this license covers only this project's code and dataset structure.

## Bounty

Created for poidh bounty #1577: https://poidh.xyz/base/bounty/1577
