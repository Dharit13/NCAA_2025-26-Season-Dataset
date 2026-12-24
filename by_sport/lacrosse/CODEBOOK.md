# Lacrosse, 2025-26 (v2.1.3)

This folder has 29,167 rows, one for each athlete on a team, from 878 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Men | Women |
|---|---:|---:|
| Athletes | 15,813 | 13,354 |
| Teams | 381 | 497 |
| Teams in Division I | 77 | 133 |
| Teams in Division II | 79 | 106 |
| Teams in Division III | 225 | 258 |
| `season` | `2026` | `2026` |
| Teams with the season `unknown` | 0 | 0 |
| Lists replaced in v2.1.3 | 1 | 9 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `men/` and `women/` have the same rows as CSV files: `all.csv`, and one file for each division with a team.
- `stats.parquet` and `stats.csv` have the statistics of the season (see below).
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Men | Women |
|---|---:|---:|
| `position_raw` | 99.8% | 99.5% |
| `hometown_raw` | 99.4% | 99.5% |
| `high_school` | 97.8% | 96.9% |
| `height_in` | 91.0% | 83.0% |
| `weight_lbs` | 76.7% | 0% |
| `major` | 40.5% | 39.6% |
| `previous_school` | 15.2% | 11.9% |

On 58 of the 878 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Statistics

`stats` has 24,789 rows, one for each athlete with statistics. That is 85.0% of the athletes. For 82 of the 878 teams it has no row at all, because their statistics were not collected or matched nobody. Leave these teams out before you read a missing row as an athlete who did not play. On the other teams 93.5% of the athletes have a row. The rest did not play or were not matched.

On 79 of the 193 Division I teams with statistics no athlete has goalkeeper numbers. Some sites load them with a script, and the collection did not read them.

| Column | Meaning | Rows with a value |
|---|---|---:|
| `athlete_id`, `first_name`, `last_name` | as in the roster file | 100% |
| `gp` | games played | 100% |
| `gs` | games started | 100% |
| `goals` | goals | 100% |
| `assists` | assists | 100% |
| `points` | goals + assists | 100% |
| `shots` | shots | 100% |
| `sog` | shots on goal | 100% |
| `gwg` | game-winning goals | 100% |
| `gb` | ground balls | 100% |
| `to` | turnovers | 100% |
| `ct` | turnovers caused | 100% |
| `dc` | draw controls (women) | 45.9% |
| `fow` | faceoffs won (men) | 54.1% |
| `fo_att` | faceoffs taken (men) | 54.1% |
| `minutes` | minutes played | 0% |
| `gk_ga` | goals allowed | 7.6% |
| `gk_gaa` | goals-against average | 7.6% |
| `gk_saves` | saves | 7.6% |
| `gk_sv_pct` | saves / (saves + goals allowed), from 0 to 1 | 7.6% |

`minutes` is empty on every row.

## Notes

- Values of `position_group`, by number of athletes: `Midfield`, `Defense`, `Attack`, `Goalie`, `Multi`, `Faceoff`, `Other` and `UNK`. `UNK` means that no position is listed.
- `position_raw` has a height on 41 rows (0.1%).
- On 2 teams no senior or graduate student has statistics, although at least half of the other athletes do. The numbers of the seniors were probably missed when the pages were read.
