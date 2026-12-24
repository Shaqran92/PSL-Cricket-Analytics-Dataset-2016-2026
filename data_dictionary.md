# PSL Cricket Dataset — Data Dictionary (2016–2026)

This dictionary documents the supplied CSV snapshot, not an official PSL data specification. It covers all 196 fields across 10 files. Types are inferred from the CSV contents; nullable whole-number fields are marked integer (nullable). Missing counts are observed values, not necessarily errors. Metric definitions are inferred from field names, values and cricket conventions; the original generation code was not supplied, so formulas, inclusion rules and phase boundaries should be verified before formal analysis.

## Table inventory

| File | Rows | Columns | Grain |
|---|---:|---:|---|
| `matches.csv` | 357 | 28 | One match. Unique key: match_id. |
| `deliveries.csv` | 83,799 | 32 | One recorded delivery, including illegal deliveries. Verified unique key: match_id + innings + over + ball. |
| `batting_scorecard.csv` | 5,666 | 17 | One batter’s performance within a match innings. |
| `bowling_scorecard.csv` | 4,200 | 18 | One bowler’s performance within a match innings. |
| `partnerships.csv` | 5,039 | 10 | One batting partnership segment within a match innings. |
| `players.csv` | 460 | 6 | One recorded player name/profile entry; player_id is not unique. |
| `teams.csv` | 8 | 7 | One franchise across all covered matches. |
| `venues.csv` | 12 | 3 | One recorded venue/city combination, not necessarily a distinct physical ground. |
| `team_yearly_data.csv` | 72 | 64 | One franchise and source-season combination. |
| `team_head_to_head_yearly.csv` | 364 | 11 | One directed franchise–opponent combination per source season. |

## Field definitions

### `matches.csv`

One match. Unique key: match_id.

| Column | Type | Missing | Definition |
|---|---|---:|---|
| `match_id` | Integer | 0 | Match identifier shared by match-level and detailed tables. |
| `match_date` | Date (text) | 0 | Match date in YYYY-MM-DD format. |
| `season` | Text | 0 | Source season label; retain as text and normalize edition labels for season analysis. |
| `event_name` | Text | 0 | Competition name recorded in the source. |
| `match_number` | Integer (nullable) | 44 | Match number within the competition, when available. |
| `match_stage` | Text | 313 | Tournament stage, when recorded. |
| `match_type` | Text | 0 | Cricket format (T20). |
| `gender` | Text | 0 | Recorded competition gender. |
| `venue` | Text | 0 | Venue label as supplied; spelling and suffixes may vary. |
| `city` | Text | 43 | Venue city, when available. |
| `team1` | Text | 0 | First listed participating franchise; not necessarily the first batting team. |
| `team2` | Text | 0 | Second listed participating franchise; not necessarily the second batting team. |
| `toss_winner` | Text | 0 | Franchise that won the toss. |
| `toss_decision` | Text | 0 | Toss winner's decision (bat or field). |
| `winner` | Text | 7 | Match winner, if recorded. |
| `result_type` | Text | 0 | Result category, such as runs, wickets, tie or no result. |
| `result_margin` | Integer (nullable) | 7 | Winning margin in runs or wickets depending on result_type. |
| `method` | Text | 353 | Special match-result method, when recorded (e.g., D/L). |
| `player_of_match` | Text | 5 | Player-of-the-match recipient(s), as recorded. |
| `umpires` | Text | 0 | Match umpire names. |
| `team1_score` | Integer | 0 | First-innings runs, despite the team1 label; do not assume they belong to team1. |
| `team1_wickets` | Integer | 0 | Wickets in the first innings, as recorded; verify against the batting side. |
| `team1_balls` | Integer | 0 | Recorded first-innings ball count; use delivery-level legal-ball flags for verification. |
| `team2_score` | Integer (nullable) | 3 | Second-innings runs, despite the team2 label; do not assume they belong to team2. |
| `team2_wickets` | Integer (nullable) | 3 | Wickets in the second innings, as recorded; verify against the batting side. |
| `team2_balls` | Integer (nullable) | 3 | Recorded second-innings ball count; use delivery-level legal-ball flags for verification. |
| `overs_per_side` | Integer | 0 | Recorded scheduled overs per side. |
| `balls_per_over` | Integer | 0 | Scheduled legal balls in an over. |

### `deliveries.csv`

One recorded delivery, including illegal deliveries. Verified unique key: match_id + innings + over + ball.

| Column | Type | Missing | Definition |
|---|---|---:|---|
| `match_id` | Integer | 0 | Match identifier shared by match-level and detailed tables. |
| `match_date` | Date (text) | 0 | Match date in YYYY-MM-DD format. |
| `season` | Text | 0 | Source season label; retain as text and normalize edition labels for season analysis. |
| `venue` | Text | 0 | Venue label as supplied; spelling and suffixes may vary. |
| `innings` | Integer | 0 | Innings index (1 and 2 for normal innings; higher values can represent super overs). |
| `batting_team` | Text | 0 | Franchise batting in this innings. |
| `bowling_team` | Text | 0 | Franchise bowling in this innings. |
| `over` | Integer | 0 | Zero-based over number. |
| `ball` | Integer | 0 | Delivery sequence within the over; may exceed six when extra deliveries occur. |
| `actual_delivery` | Decimal | 0 | Recorded over.ball-style display value; may repeat and is not a unique key. |
| `ball_number_in_innings` | Integer | 0 | Cumulative legal-ball counter; may repeat on illegal deliveries. |
| `batter` | Text | 0 | Name of the batter facing the delivery or represented by a batting scorecard entry. |
| `bowler` | Text | 0 | Name of the bowler on the delivery or represented by a bowling scorecard entry. |
| `non_striker` | Text | 0 | Batter at the non-striker's end. |
| `batter_runs` | Integer | 0 | Runs credited to the batter on this delivery. |
| `extras_runs` | Integer | 0 | Total extras on this delivery. |
| `total_runs` | Integer | 0 | Total delivery runs (batter_runs + extras_runs). |
| `wides` | Integer | 0 | Wide runs recorded on the delivery, or their aggregate in a bowling scorecard. |
| `noballs` | Integer | 0 | No-ball extras recorded on the delivery, or their aggregate in a bowling scorecard. |
| `byes` | Integer | 0 | Bye runs on the delivery. |
| `legbyes` | Integer | 0 | Leg-bye runs on the delivery. |
| `penalty` | Integer | 0 | Penalty extras on the delivery. |
| `is_wicket` | Binary (0/1) | 0 | Binary indicator of a recorded wicket event. |
| `wicket_kind` | Text | 79,293 | Recorded dismissal category, when a wicket occurs. |
| `player_out` | Text | 79,293 | Dismissed player's name. |
| `fielder` | Text | 80,756 | Fielder involved in the dismissal, when recorded. |
| `is_legal_ball` | Binary (0/1) | 0 | Binary indicator of a legal delivery. |
| `is_four` | Binary (0/1) | 0 | Binary flag marking a recorded four. |
| `is_six` | Binary (0/1) | 0 | Binary flag marking a recorded six. |
| `is_dot_ball` | Binary (0/1) | 0 | Binary flag marking a recorded dot ball. |
| `cumulative_innings_runs` | Integer | 0 | Running team runs after the delivery. |
| `cumulative_wickets` | Integer | 0 | Running innings wicket count after the delivery. |

### `batting_scorecard.csv`

One batter’s performance within a match innings.

| Column | Type | Missing | Definition |
|---|---|---:|---|
| `match_id` | Integer | 0 | Match identifier shared by match-level and detailed tables. |
| `match_date` | Date (text) | 0 | Match date in YYYY-MM-DD format. |
| `season` | Text | 0 | Source season label; retain as text and normalize edition labels for season analysis. |
| `venue` | Text | 0 | Venue label as supplied; spelling and suffixes may vary. |
| `innings` | Integer | 0 | Innings index (1 and 2 for normal innings; higher values can represent super overs). |
| `batting_team` | Text | 0 | Franchise batting in this innings. |
| `batter` | Text | 0 | Name of the batter facing the delivery or represented by a batting scorecard entry. |
| `runs` | Integer | 0 | Runs credited to the batter in the innings. |
| `balls_faced` | Integer | 0 | Recorded balls faced by the batter. |
| `fours` | Integer | 0 | Recorded fours hit by the batter. |
| `sixes` | Integer | 0 | Recorded sixes hit by the batter. |
| `dot_balls` | Integer | 0 | Recorded dot-ball count for the batter or bowler. |
| `strike_rate` | Decimal | 0 | Recorded batting strike rate, ordinarily runs per 100 balls faced. |
| `dismissal` | Text | 1,160 | Recorded dismissal type; blank if not applicable or unavailable. |
| `dismissed_by` | Text | 1,160 | Bowler associated with the recorded dismissal; not necessarily credited a wicket. |
| `fielder` | Text | 2,623 | Fielder involved in the dismissal, when recorded. |
| `not_out` | Binary (0/1) | 0 | Binary flag for a batter recorded as not out. |

### `bowling_scorecard.csv`

One bowler’s performance within a match innings.

| Column | Type | Missing | Definition |
|---|---|---:|---|
| `match_id` | Integer | 0 | Match identifier shared by match-level and detailed tables. |
| `match_date` | Date (text) | 0 | Match date in YYYY-MM-DD format. |
| `season` | Text | 0 | Source season label; retain as text and normalize edition labels for season analysis. |
| `venue` | Text | 0 | Venue label as supplied; spelling and suffixes may vary. |
| `innings` | Integer | 0 | Innings index (1 and 2 for normal innings; higher values can represent super overs). |
| `bowling_team` | Text | 0 | Franchise bowling in this innings. |
| `bowler` | Text | 0 | Name of the bowler on the delivery or represented by a bowling scorecard entry. |
| `overs` | Decimal | 0 | Cricket over notation (e.g., 3.1 means 3 overs and 1 legal ball), not decimal overs. |
| `balls_bowled` | Integer | 0 | Recorded legal balls bowled. |
| `runs_conceded` | Integer | 0 | Recorded runs conceded by the bowler or team in the table's scope. |
| `wickets` | Integer | 0 | Wickets credited to the bowler in the innings. |
| `economy` | Decimal | 0 | Recorded runs conceded per six legal balls. |
| `dot_balls` | Integer | 0 | Recorded dot-ball count for the batter or bowler. |
| `wides` | Integer | 0 | Wide runs recorded on the delivery, or their aggregate in a bowling scorecard. |
| `noballs` | Integer | 0 | No-ball extras recorded on the delivery, or their aggregate in a bowling scorecard. |
| `extras_given` | Integer | 0 | Recorded extras associated with the bowling entry; validate attribution before calculating bowler charges. |
| `fours_conceded` | Integer | 0 | Recorded fours conceded by the bowler or franchise. |
| `sixes_conceded` | Integer | 0 | Recorded sixes conceded by the bowler or franchise. |

### `partnerships.csv`

One batting partnership segment within a match innings.

| Column | Type | Missing | Definition |
|---|---|---:|---|
| `match_id` | Integer | 0 | Match identifier shared by match-level and detailed tables. |
| `match_date` | Date (text) | 0 | Match date in YYYY-MM-DD format. |
| `season` | Text | 0 | Source season label; retain as text and normalize edition labels for season analysis. |
| `innings` | Integer | 0 | Innings index (1 and 2 for normal innings; higher values can represent super overs). |
| `batting_team` | Text | 0 | Franchise batting in this innings. |
| `wicket_number` | Integer | 0 | Partnership sequence/wicket index within the innings. |
| `batter1` | Text | 0 | First recorded partner. |
| `batter2` | Text | 0 | Second recorded partner. |
| `partnership_runs` | Integer | 0 | Runs recorded for the partnership. |
| `partnership_balls` | Integer | 0 | Recorded balls in the partnership. |

### `players.csv`

One recorded player name/profile entry; player_id is not unique.

| Column | Type | Missing | Definition |
|---|---|---:|---|
| `player_name` | Text | 0 | Recorded player display name. |
| `player_id` | Text | 0 | Source player identifier; duplicate values require identity reconciliation. |
| `teams_played_for` | Text | 0 | Franchise associations, stored as comma-separated names. |
| `num_teams` | Integer | 0 | Number of recorded franchise associations. |
| `espncricinfo_search_url` | Text | 0 | Player search URL as supplied; not independently validated. |
| `cricinfo_image_url` | Text | 0 | Player image reference URL as supplied; not independently validated or licensed by this dataset. |

### `teams.csv`

One franchise across all covered matches.

| Column | Type | Missing | Definition |
|---|---|---:|---|
| `team` | Text | 0 | Franchise name. |
| `total_matches` | Integer | 0 | Total recorded matches involving the franchise. |
| `total_wins` | Integer | 0 | Total recorded wins. |
| `total_losses` | Integer | 0 | Total recorded losses. |
| `no_results` | Integer | 0 | Franchise matches without a recorded winner, including ties in this aggregate. |
| `win_percentage` | Decimal | 0 | Recorded wins as a percentage of all matches in the row's scope. |
| `toss_wins` | Integer | 0 | Number of recorded tosses won. |

### `venues.csv`

One recorded venue/city combination, not necessarily a distinct physical ground.

| Column | Type | Missing | Definition |
|---|---|---:|---|
| `venue` | Text | 0 | Venue label as supplied; spelling and suffixes may vary. |
| `city` | Text | 2 | Venue city, when available. |
| `matches_hosted` | Integer | 0 | Number of matches for the recorded venue/city combination. |

### `team_yearly_data.csv`

One franchise and source-season combination.

| Column | Type | Missing | Definition |
|---|---|---:|---|
| `season` | Text | 0 | Source season label; retain as text and normalize edition labels for season analysis. |
| `team` | Text | 0 | Franchise name. |
| `matches_played` | Integer | 0 | Number of matches involving the franchise in the season label. |
| `wins` | Integer | 0 | Number of wins within this row's season or matchup scope. |
| `losses` | Integer | 0 | Number of losses within this row's season or matchup scope. |
| `no_result` | Integer | 0 | Matches without a recorded winner in this aggregate; ties are grouped with no-winner results. |
| `win_percentage` | Decimal | 0 | Recorded wins as a percentage of all matches in the row's scope. |
| `points` | Integer | 0 | Computed points field in the dataset; do not treat as the official league standings without verification. |
| `toss_wins` | Integer | 0 | Number of recorded tosses won. |
| `toss_win_percentage` | Decimal | 0 | Toss wins as a percentage of matches in the row's scope. |
| `toss_chose_bat` | Integer | 0 | Recorded toss wins followed by a decision to bat. |
| `toss_chose_field` | Integer | 0 | Recorded toss wins followed by a decision to field. |
| `wins_after_winning_toss` | Integer | 0 | Matches won after winning the toss. |
| `matches_batting_first` | Integer | 0 | Matches in which the franchise batted first. |
| `wins_batting_first` | Integer | 0 | Wins when batting first. |
| `matches_batting_second` | Integer | 0 | Matches in which the franchise batted second. |
| `wins_batting_second` | Integer | 0 | Wins when batting second. |
| `successful_chases` | Integer | 0 | Recorded successful run chases. |
| `failed_chases` | Integer | 0 | Recorded unsuccessful run chases. |
| `highest_successful_chase` | Integer | 0 | Highest recorded successful chase score; zero may indicate none. |
| `total_runs_scored` | Integer | 0 | Runs scored in the franchise's recorded innings. |
| `total_balls_faced` | Integer | 0 | Recorded balls faced across franchise innings. |
| `total_wickets_lost` | Integer | 0 | Recorded wickets lost across franchise innings. |
| `innings_batted` | Integer | 0 | Number of batting innings included in the aggregate. |
| `batting_average` | Decimal | 0 | Recorded team runs per wicket lost. |
| `batting_strike_rate` | Decimal | 0 | Recorded team runs per 100 balls faced. |
| `average_score` | Decimal | 0 | Recorded mean innings score. |
| `run_rate` | Decimal | 0 | Recorded runs per six balls faced. |
| `total_fours` | Integer | 0 | Total recorded fours hit. |
| `total_sixes` | Integer | 0 | Total recorded sixes hit. |
| `boundary_percentage` | Decimal | 0 | Recorded boundary percentage; confirm denominator before cross-dataset comparisons. |
| `dot_ball_percentage_faced` | Decimal | 0 | Recorded share of batting deliveries classified as dot balls. |
| `highest_team_score` | Integer | 0 | Highest recorded innings score. |
| `highest_team_score_label` | Text | 0 | Highest score in runs/wickets display notation. |
| `lowest_team_score` | Integer | 0 | Lowest recorded innings score. |
| `lowest_team_score_label` | Text | 0 | Lowest score in runs/wickets display notation. |
| `scores_150_plus` | Integer | 0 | Count of recorded innings scores of at least 150. |
| `scores_180_plus` | Integer | 0 | Count of recorded innings scores of at least 180. |
| `scores_200_plus` | Integer | 0 | Count of recorded innings scores of at least 200. |
| `total_runs_conceded` | Integer | 0 | Total runs conceded across recorded bowling innings. |
| `total_balls_bowled` | Integer | 0 | Total recorded balls bowled. |
| `total_wickets_taken` | Integer | 0 | Recorded wickets taken across bowling innings. |
| `bowling_average` | Decimal | 0 | Recorded runs conceded per wicket. |
| `bowling_strike_rate` | Decimal | 0 | Recorded balls bowled per wicket. |
| `economy_rate` | Decimal | 0 | Recorded runs conceded per six balls bowled. |
| `dot_ball_percentage_bowled` | Decimal | 0 | Recorded share of bowling deliveries classified as dot balls. |
| `total_wides` | Integer | 0 | Aggregate recorded wide extras. |
| `total_noballs` | Integer | 0 | Aggregate recorded no-ball extras. |
| `total_extras_conceded` | Integer | 0 | Aggregate extras conceded. |
| `fours_conceded` | Integer | 0 | Recorded fours conceded by the bowler or franchise. |
| `sixes_conceded` | Integer | 0 | Recorded sixes conceded by the bowler or franchise. |
| `avg_powerplay_runs_scored` | Decimal | 0 | Recorded average runs scored in the powerplay phase. |
| `powerplay_wickets_lost` | Integer | 0 | Recorded wickets lost during powerplay. |
| `avg_powerplay_runs_conceded` | Decimal | 0 | Recorded average runs conceded in powerplay. |
| `powerplay_wickets_taken` | Integer | 0 | Recorded wickets taken during powerplay. |
| `avg_death_runs_scored` | Decimal | 0 | Recorded average runs scored during death overs. |
| `death_wickets_lost` | Integer | 0 | Recorded wickets lost during death overs. |
| `avg_death_runs_conceded` | Decimal | 0 | Recorded average runs conceded during death overs. |
| `death_wickets_taken` | Integer | 0 | Recorded wickets taken during death overs. |
| `avg_win_margin_runs` | Decimal | 0 | Mean recorded winning margin for wins by runs. |
| `avg_win_margin_wickets` | Decimal | 0 | Mean recorded winning margin for wins by wickets. |
| `dls_matches` | Integer | 0 | Count of matches flagged for a special rain-adjustment method in the dataset. |
| `player_of_match_awards` | Integer | 0 | Count of player-of-the-match awards attributed to the franchise. |
| `head_to_head` | Text | 0 | Text summary of opponent-wise wins, losses and matches. |

### `team_head_to_head_yearly.csv`

One directed franchise–opponent combination per source season.

| Column | Type | Missing | Definition |
|---|---|---:|---|
| `season` | Text | 0 | Source season label; retain as text and normalize edition labels for season analysis. |
| `team` | Text | 0 | Franchise name. |
| `opponent` | Text | 0 | Opposing franchise for the directed head-to-head row. |
| `matches` | Integer | 0 | Number of recorded matches between the franchise and opponent in the season. |
| `wins` | Integer | 0 | Number of wins within this row's season or matchup scope. |
| `losses` | Integer | 0 | Number of losses within this row's season or matchup scope. |
| `no_result` | Integer | 0 | Matches without a recorded winner in this aggregate; ties are grouped with no-winner results. |
| `win_percentage` | Decimal | 0 | Recorded wins as a percentage of all matches in the row's scope. |
| `runs_scored` | Integer | 0 | Runs scored by the named franchise against the opponent. |
| `runs_conceded` | Integer | 0 | Recorded runs conceded by the bowler or team in the table's scope. |
| `run_difference` | Integer | 0 | Recorded runs scored minus runs conceded against the opponent. |

## Relationships and safe usage

- Join detail tables to matches using match_id (many-to-one). All five match-linked files contain the same 357 match IDs.
- Join franchise-season aggregates on season + team, and matchup records on season + team + opponent. Avoid joining detailed scorecards directly to deliveries on match_id alone: doing so can multiply rows.
- Use batting_team and bowling_team on innings records to identify actual innings sides. First- and second-innings run totals match team1_score and team2_score respectively, but team1 is not first to bat in 56 matches.
- Use match_id + innings + over + ball as the delivery key. It is unique in this snapshot; actual_delivery and ball_number_in_innings are not unique.
- Source season labels cover 12 distinct values including 2020/21 and 2021; normalize to tournament editions only after verifying mapping.
- Venue records contain aliases and missing city labels. Normalize stadium names and cities before geographic analysis.
- Player IDs are not unique: 460 profile rows contain 458 unique IDs (Imran Khan / Imran Khan (2), Mohammad Nawaz / Mohammad Nawaz (3)). Resolve identity before player joins.
- Result categories include 195 wicket wins, 155 run wins, 4 ties and 3 no-results; team summaries group matches without recorded winners. Do not assume that super-over winners are reflected in the match winner field.
- Wicket and missing fielder fields depend on dismissal context. Do not fill all nulls with zero.
- For comparisons, establish denominator definitions, legal-ball rules, super-over inclusion, phase limits and whether zero denotes an undefined/no-event metric. Recompute metrics from deliveries when required.
- All ten files have zero exact duplicate rows; delivery batter runs + extras equal total runs on all rows. This does not establish completeness, source accuracy or redistribution permission.
