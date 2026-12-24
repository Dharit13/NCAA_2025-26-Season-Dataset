# Softball, 2025-26 (v2.1.3)

This folder has 20,650 rows, one for each athlete on a team, from 953 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Women |
|---|---:|
| Athletes | 20,650 |
| Teams | 953 |
| Teams in Division I | 307 |
| Teams in Division II | 265 |
| Teams in Division III | 381 |
| `season` | `2026` |
| Teams with the season `unknown` | 0 |
| Lists replaced in v2.1.3 | 18 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `women/` has the same rows as CSV files: `all.csv`, and one file for each division with a team.
- `stats.parquet` and `stats.csv` have the statistics of the season (see below).
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Women |
|---|---:|
| `position_raw` | 99.7% |
| `hometown_raw` | 99.2% |
| `high_school` | 96.8% |
| `height_in` | 82.3% |
| `weight_lbs` | 0% |
| `major` | 35.1% |
| `previous_school` | 23.0% |

On 58 of the 953 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Statistics

`stats` has 17,160 rows, one for each athlete with statistics. That is 83.1% of the athletes. For 94 of the 953 teams it has no row at all, because their statistics were not collected or matched nobody. Leave these teams out before you read a missing row as an athlete who did not play. On the other teams 92.1% of the athletes have a row. The rest did not play or were not matched.

On 115 of the 272 Division I teams with statistics no athlete has pitching numbers. Some sites load them with a script, and the collection did not read them.

| Column | Meaning | Rows with a value |
|---|---|---:|
| `athlete_id`, `first_name`, `last_name` | as in the roster file | 100% |
| `gp` | games played | 91.2% |
| `gs` | games started | 91.2% |
| `ab` | at-bats | 91.2% |
| `r` | runs | 91.2% |
| `h` | hits | 91.2% |
| `doubles` | doubles | 91.2% |
| `triples` | triples | 91.2% |
| `hr` | home runs | 91.2% |
| `rbi` | runs batted in | 91.2% |
| `tb` | total bases | 91.2% |
| `bb` | walks as a batter | 91.2% |
| `so` | strikeouts as a batter | 91.2% |
| `sb` | stolen bases | 91.2% |
| `sb_att` | attempts to steal a base | 91.2% |
| `avg` | batting average, `h` / `ab` | 91.2% |
| `ip` | innings pitched, where .1 and .2 are one and two thirds of an inning | 22.6% |
| `era` | earned run average | 22.6% |
| `w` | wins as the pitcher | 22.6% |
| `l` | losses as the pitcher | 22.6% |
| `sv` | saves as the pitcher | 22.6% |
| `k` | strikeouts as the pitcher | 22.6% |
| `app` | games as the pitcher | 0% |

`app` is empty on every row.

## Notes

- Values of `position_group`, by number of athletes: `Infield`, `Multi`, `Outfield`, `Pitcher`, `Utility`, `Catcher`, `Other` and `UNK`. `UNK` means that no position is listed.
- `position_raw` has a height on 49 rows (0.2%).
- On 9 teams no senior or graduate student has statistics, although at least half of the other athletes do. The numbers of the seniors were probably missed when the pages were read.
- `gp`, `gs` and the batting columns are empty for a pitcher who did not bat (1,510 rows).
- The highest values of `era` come from pitchers with very few innings.
