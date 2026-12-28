# Did Oklahoma lose ground in the SEC?

**[Read it as a web page](https://johnthesooner.github.io/big12athletics/)** · [Full report](reports/OU_SEC_Performance.md) · [Method](docs/METHODOLOGY.md)

Oklahoma left the Big 12 for the SEC in July 2024. I compared its first two SEC seasons with 28 years in the Big 12, and
with Texas, which moved the same day.

![Oklahoma conference titles per year](reports/ou_titles_per_year.png)

## What I found

**Oklahoma wins fewer conference titles in the SEC, but two seasons can't rule out bad luck.**

| Through 2025-26 | Oklahoma | Texas |
|---|---|---|
| Conference titles per year, last 5 Big 12 seasons | 2.6 | 3.0 |
| Conference titles per year, SEC | **1.5** | **2.5** |
| National titles in the first 2 SEC years | 3 | 2 |
| Directors' Cup rank, 2024-25 and 2025-26 | 9 and 16 | 1 and 1 |

*Titles are counted only in sports and events that both conferences have.*

- **Both schools slipped, and Oklahoma slipped further.**
- **Chance could explain it.** If nothing had changed, Oklahoma would still do this badly or worse about 24% of the time.
  If the move had cost both schools the same share of their titles, Oklahoma would trail this much about 44% of the time.
- **Oklahoma is still strong nationally.** It won the gymnastics title both years, and the 2026 baseball title.

## How it works

1. A scraper collects 28 years of Big 12 champions from Wikipedia. The SEC results
   aren't scraped. Each one has a source and a confidence level.
2. Python checks every row and lists every problem it finds. An unknown result is never counted as a loss.
3. One command rebuilds the tables, charts and web page. Tests fail if the tables or the page are out of date.

## Run it

```bash
git clone https://github.com/johnthesooner/big12athletics.git
cd big12athletics
pip install -e ".[dev]"
ou-sec all      # rebuild the tables, charts and web page
make check      # run the tests
```

| Folder | Contents |
|---|---|
| [`data/`](data) | Scraped Big 12 champions, and SEC results with sources ([what each column means](docs/DATA_DICTIONARY.md)) |
| [`src/ou_sec/`](src/ou_sec) | The code |
| [`reports/`](reports) | The report, tables and charts |
| [`docs/`](docs) | The web page, the method and [what I'd do next](docs/ROADMAP.md) |
| [`tests/`](tests) | The tests |

## Limits

- Two SEC seasons is a small sample.
- Of the 30 SEC results, 19 are high confidence, 10 medium and 1 low.
- Most older shared Big 12 titles rest on Wikipedia alone.

Claude, an AI model, wrote much of the analysis code and helped collect the SEC results. Every SEC result lists its source,
and tests check the data on each change.
