# 🏏 PSL Cricket Analytics Dataset | 2016–2026

**A multi-table historical Pakistan Super League dataset for cricket analytics, business intelligence and machine learning.**

![Coverage](https://img.shields.io/badge/Coverage-2016--2026-16803d)
![Matches](https://img.shields.io/badge/Matches-357-16803d)
![Deliveries](https://img.shields.io/badge/Deliveries-83%2C799-16803d)
![CSV files](https://img.shields.io/badge/CSV_files-10-2563eb)

## Overview

Cricket is a game of strategy, performance and decision-making. This dataset combines match results, ball-by-ball events, scorecards, batting partnerships and franchise-level metrics, providing a foundation for exploring Pakistan Super League cricket from the inaugural year through the 2026 season.

The supplied snapshot covers **4 February 2016 to 3 May 2026**. It contains **99,977 records**, **196 columns across 10 CSV files**, **357 matches**, **83,799 recorded deliveries**, **460 player profile rows**, and **8 franchises**. Counts describe this snapshot; full historical coverage has not been independently established.

## Dataset structure

| File | Rows | Columns | Content |
|---|---:|---:|---|
| matches.csv | 357 | 28 | Match information, tosses, results and innings scores |
| deliveries.csv | 83,799 | 32 | Ball-by-ball events, runs, extras, wickets and cumulative scores |
| batting_scorecard.csv | 5,666 | 17 | Batting scorecards and dismissals |
| bowling_scorecard.csv | 4,200 | 18 | Bowling figures, economy and extras |
| partnerships.csv | 5,039 | 10 | Partnership runs and balls |
| players.csv | 460 | 6 | Player identifiers, teams and reference URLs |
| teams.csv | 8 | 7 | Aggregate franchise performance |
| venues.csv | 12 | 3 | Recorded venue/city combinations |
| team_yearly_data.csv | 72 | 64 | Advanced team-season metrics |
| team_head_to_head_yearly.csv | 364 | 11 | Season-wise directed team-opponent records |

See the [data dictionary](data_dictionary.md) for every column, inferred type, missing-value count and important interpretation notes.

## Featured analytical capabilities

- Ball-by-ball event analysis and innings progression
- Batter and bowler comparisons
- Batting partnerships and wicket progression
- Franchise win rates, toss impact and chase performance
- Powerplay and death-over performance
- Venue patterns and career trends
- Season-wise franchise rivalries
- Predictive modeling and feature engineering research

## Snapshot insights

| Metric | Value |
|---|---:|
| Delivery-level total runs | 115,022 |
| Recorded fours | 10,013 |
| Recorded sixes | 4,544 |
| Matches recorded in 2026 | 43 |
| Leading batter by recorded batter runs | Babar Azam (4,380) |
| Leading bowler by recorded scorecard wickets | Hasan Ali (140) |

These statistics are calculated from the supplied files and are not independently verified official PSL records. Confirm handling of super overs, ties and tournament editions when comparing to other sources.

## Quick start

Place the ten CSV files and these documentation files in the same folder.

```bash
pip install pandas
```

```python
from pathlib import Path
import pandas as pd

root = Path(".")
matches = pd.read_csv(root / "matches.csv", parse_dates=["match_date"])
deliveries = pd.read_csv(root / "deliveries.csv")

print(matches.shape)
print(deliveries.shape)

# Top batters in the supplied delivery-level snapshot
top_batters = (
    deliveries.groupby("batter")["batter_runs"]
    .sum()
    .sort_values(ascending=False)
    .head(10)
)
print(top_batters)

# Match outcomes
print(matches["result_type"].value_counts())
```

### Joining tables

```python
# A safe many-to-one join: add match-level result information to deliveries.
analysis = deliveries.merge(
    matches[["match_id", "winner", "result_type"]],
    on="match_id",
    how="left",
    validate="many_to_one",
)
```

Use `match_id` to join match-level and detailed tables and `season + team` for franchise-season data. The delivery key `match_id + innings + over + ball` is unique in this snapshot. Avoid many-to-many joins between scorecard and delivery tables without first aggregating them to the intended grain.

## Data quality and limitations

- No exact duplicate rows were found in the ten supplied CSVs.
- All match-linked files share the same 357 match IDs.
- Every delivery satisfies `batter_runs + extras_runs == total_runs`.
- In `matches.csv`, team1_score and team2_score correspond to first- and second-innings totals, not necessarily the listed team1 and team2. In 56 matches team1 did not bat first; use the innings batting team for correct attribution.
- There are 12 source season labels; the split 2020/21 and 2021 labels require harmonization for edition-based reporting.
- Venue aliases and missing city labels require normalization.
- The 460 player profile rows contain 458 unique IDs; reconcile shared identifiers before joining player information.
- Match results include four ties and three no-results. Aggregate tables group matches without recorded winners; verify super-over outcomes if needed.
- Some fields are missing because they are unavailable or not applicable. Derived rates and phase-specific metrics should be validated against the original generation methodology.
- Historical completeness, source methodology, player reference URLs and usage rights have not been independently verified.

## Suggested projects

1. **PSL Intelligence Dashboard:** Power BI, Tableau, Streamlit or Dash.
2. **Player Performance Explorer:** career trends and season-by-season comparisons.
3. **Match Outcome Prediction:** time-aware validation using pre-match features only.
4. **Team Strategy Analysis:** compare chases, toss decisions, powerplay and death overs.
5. **Cricket Data Engineering:** build a relational database and reproducible analytical pipelines.

For prediction, avoid future-match or post-result information when constructing features.

## Data provenance & license

- **Original source(s):** [Add verified source URL(s)]
- **Collection methodology:** [Describe how the source data was obtained and transformed]
- **Dataset on Kaggle:** [Add Kaggle dataset URL after publication]
- **License:** [Add compatible license after verifying source redistribution terms]

The dataset includes external player search and image URLs. Those links do not convey permission to redistribute third-party images.

## Author

**Shaqran Hussain** — [GitHub](https://github.com/Shaqran92)

Feedback, corrections and analytical notebook contributions are welcome.

If this dataset helps your research or portfolio project, consider citing the dataset and linking back to its original publication.
