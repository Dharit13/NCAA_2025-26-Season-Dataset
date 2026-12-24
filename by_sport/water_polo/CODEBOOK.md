# Water polo, 2025-26 (v2.1.3)

This folder has 2,338 rows, one for each athlete on a team, from 111 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Men | Women |
|---|---:|---:|
| Athletes | 1,126 | 1,212 |
| Teams | 50 | 61 |
| Teams in Division I | 28 | 37 |
| Teams in Division II | 7 | 8 |
| Teams in Division III | 15 | 16 |
| `season` | `2025` | `2026` |
| Teams with the season `unknown` | 0 | 0 |
| Lists replaced in v2.1.3 | 2 | 5 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `men/` and `women/` have the same rows as CSV files: `all.csv`, and one file for each division with a team.
- `stats.parquet` and `stats.csv` have the statistics of the season (see below).
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Men | Women |
|---|---:|---:|
| `position_raw` | 99.7% | 96.3% |
| `hometown_raw` | 98.8% | 99.4% |
| `high_school` | 93.1% | 91.9% |
| `height_in` | 80.4% | 66.4% |
| `weight_lbs` | 47.6% | 0% |
| `major` | 43.7% | 38.8% |
| `previous_school` | 17.2% | 17.2% |

On 13 of the 111 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Statistics

`stats` has 1,619 rows, one for each athlete with statistics. That is 69.2% of the athletes. For 30 of the 111 teams it has no row at all, because their statistics were not collected or matched nobody. Leave these teams out before you read a missing row as an athlete who did not play. On the other teams 94.5% of the athletes have a row. The rest did not play or were not matched.

On 12 of the 38 Division I teams with statistics no athlete has goalkeeper numbers. Some sites load them with a script, and the collection did not read them.

| Column | Meaning | Rows with a value |
|---|---|---:|
| `athlete_id`, `first_name`, `last_name` | as in the roster file | 100% |
| `gp` | games played | 100% |
| `gs` | games started | 0% |
| `goals` | goals | 100% |
| `assists` | assists | 100% |
| `points` | goals + assists | 100% |
| `shots` | shots | 100% |
| `steals` | steals | 100% |
| `exclusions` | exclusions | 100% |
| `drawn_exclusions` | exclusions drawn | 1.5% |
| `blocks` | blocks | 100% |
| `gk_ga` | goals allowed | 12.8% |
| `gk_gaa` | goals-against average | 12.8% |
| `gk_saves` | saves | 12.8% |
| `gk_sv_pct` | saves / (saves + goals allowed), from 0 to 1 | 12.8% |

`gs` is empty on every row.

## Notes

- Values of `position_group`, by number of athletes: `Attacker`, `Utility`, `Other`, `Goalkeeper`, `Center`, `Driver`, `UNK` and `Multi`. `UNK` means that no position is listed.
- `position_raw` has a height on 4 rows (0.2%).
