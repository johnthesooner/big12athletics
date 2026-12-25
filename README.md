# Did Oklahoma lose ground in the SEC?

In July 2024 the University of Oklahoma left the Big 12 for the SEC, college sports' deepest conference. This project measures what happened next, using 30 years of conference history, sourced results for every SEC season, and Texas (which moved the same day) as a control group.

**[Read the story page →](https://johnthesooner.github.io/big12athletics/)** (plain-English findings with interactive charts) · [Full report](reports/OU_SEC_Performance.md) · [Methodology](docs/METHODOLOGY.md)

![Oklahoma conference titles per year](reports/ou_titles_per_year.png)

## Findings (through 2025-26)

| | Oklahoma | Texas |
|---|---|---|
| Comparable conference titles per year, last 5 Big 12 seasons | 2.6 | 3.0 |
| Comparable conference titles per year, SEC | **1.5** | **2.5** |
| National titles in first 2 SEC years | 3 | 2 |
| Directors' Cup rank, 2024-25 / 2025-26 | 9 / 16 | 1 / 1 |

- **Both schools win fewer conference titles in the SEC, and OU fell further:** 2.6 to 1.5 a year, against 3.0 to 2.5 for Texas.
- **Two seasons can't tell a real decline from a run of close losses.** An OU shortfall this size would happen about 24% of the time by chance (Poisson test). If the move had cost both schools the same share of their titles, OU would do this badly or worse about 44% of the time (exact conditional test).
- **OU is still elite nationally:** back-to-back gymnastics titles and the 2026 baseball title.

## What this project demonstrates

| Skill | Where |
|---|---|
| Data collection and curation with provenance | Wikipedia scraper with failure detection; hand-curated rows each carrying a source URL and confidence level |
| Data quality engineering | Validation that lists every problem at once; unknown outcomes kept separate from losses; supplement and co-champion files that may complete the scraped data but never override it |
| Research design | Like-for-like comparison of sports and titles; recent vs full baselines; a control group that moved conferences at the same time (Texas) |
| Statistics, with limits stated | Poisson rate test, exact conditional two-sample test, worst-case bounds for unknown outcomes, and a table of where the assumptions could fail |
| Software engineering | Installable package and CLI, 100+ tests, ruff, CI on two Python versions |
| Communication | A readable story page and a technical report, both generated from the same numbers; tests fail if either drifts |

## How it works

```mermaid
flowchart LR
  W[Wikipedia champions tables] -->|ou-sec scrape| R[data/raw]
  C[Curated CSVs<br/>sourced + confidence-tagged] --> V
  R --> V{ou-sec validate<br/>every rule, every row}
  V -->|fails loudly| X[list of problems]
  V --> A[analysis<br/>baselines · tests · peers]
  A --> T[reports/*.csv + charts]
  A --> S[docs/index.html<br/>story page]
  T & S --> CI[CI: tests fail if<br/>outputs are stale]
```

## Quickstart

```bash
pip install -e ".[dev]"
ou-sec validate     # check every input file, print coverage
ou-sec all          # regenerate reports/ and docs/index.html
make check          # lint + tests (what CI runs)
```

Other commands: `ou-sec report`, `ou-sec site`, `ou-sec scrape big12|sec` (needs network access to Wikipedia).

## Repository layout

```
src/ou_sec/       config · data (load + validate) · analysis · charts · site · scrape · cli
data/raw/         scraped Big 12 champions (never hand-edited)
data/curated/     SEC results, Big 12 2023-24 supplement, Big 12 co-champions, Directors' Cup (sourced)
reports/          generated tables, charts, and the written report
docs/             story page (index.html), methodology, data dictionary, roadmap
tests/            unit, validation, scraper (offline), site, and sync tests
```

## Limitations

Two SEC seasons is a small sample. The SEC-era rows were curated from web-search results, cross-checked where possible: 19 of 30 are high confidence, 10 medium and 1 low. Most older shared Big 12 titles rest on Wikipedia alone. Details are in the [report](reports/OU_SEC_Performance.md#5-limitations), and the planned fixes are in the [roadmap](docs/ROADMAP.md).

To add a season, see [docs/DATA_DICTIONARY.md](docs/DATA_DICTIONARY.md), then run `ou-sec all`.
