# Baseball, 2025-26 (v2.1.3)

This folder has 38,029 rows, one for each athlete on a team, from 934 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Men |
|---|---:|
| Athletes | 38,029 |
| Teams | 934 |
| Teams in Division I | 307 |
| Teams in Division II | 250 |
| Teams in Division III | 377 |
| `season` | `2026` |
| Teams with the season `unknown` | 0 |
| Lists replaced in v2.1.3 | 25 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `men/` has the same rows as CSV files: `all.csv`, and one file for each division with a team.
- `stats.parquet` and `stats.csv` have the statistics of the season (see below).
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Men |
|---|---:|
| `position_raw` | 99.8% |
| `hometown_raw` | 98.9% |
| `high_school` | 96.6% |
| `height_in` | 91.8% |
| `weight_lbs` | 78.5% |
| `major` | 32.7% |
| `previous_school` | 34.5% |

On 38 of the 934 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Statistics

`stats` has 27,470 rows, one for each athlete with statistics. That is 72.2% of the athletes. For 102 of the 934 teams it has no row at all, because their statistics were not collected or matched nobody. Leave these teams out before you read a missing row as an athlete who did not play. On the other teams 81.1% of the athletes have a row. The rest did not play or were not matched.

On 118 of the 267 Division I teams with statistics no athlete has pitching numbers. Some sites load them with a script, and the collection did not read them.

| Column | Meaning | Rows with a value |
|---|---|---:|
| `athlete_id`, `first_name`, `last_name` | as in the roster file | 100% |
| `gp` | games played | 60.1% |
| `gs` | games started | 60.1% |
| `ab` | at-bats | 60.1% |
| `r` | runs | 60.1% |
| `h` | hits | 60.1% |
| `doubles` | doubles | 60.1% |
| `triples` | triples | 60.1% |
| `hr` | home runs | 60.1% |
| `rbi` | runs batted in | 60.1% |
| `tb` | total bases | 60.1% |
| `bb` | walks as a batter | 60.1% |
| `so` | strikeouts as a batter | 60.1% |
| `sb` | stolen bases | 60.1% |
| `sb_att` | attempts to steal a base | 60.1% |
| `avg` | batting average, `h` / `ab` | 60.1% |
| `ip` | innings pitched, where .1 and .2 are one and two thirds of an inning | 46.1% |
| `era` | earned run average | 46.1% |
| `w` | wins as the pitcher | 46.1% |
| `l` | losses as the pitcher | 46.1% |
| `sv` | saves as the pitcher | 46.1% |
| `k` | strikeouts as the pitcher | 46.1% |
| `app` | games as the pitcher | 0% |

`app` is empty on every row.

## Notes

- Values of `position_group`, by number of athletes: `Pitcher`, `Infield`, `Outfield`, `Multi`, `Catcher`, `Utility`, `Other` and `UNK`. `UNK` means that no position is listed.
- `position_raw` has a height on 45 rows (0.1%).
- On 5 teams no senior or graduate student has statistics, although at least half of the other athletes do. The numbers of the seniors were probably missed when the pages were read.
- `gp`, `gs` and the batting columns are empty for a pitcher who did not bat (10,955 rows).
- The highest values of `era` come from pitchers with very few innings.
