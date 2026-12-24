# Basketball, 2025-26 (v2.1.3)

This folder has 32,861 rows, one for each athlete on a team, from 2,133 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Men | Women |
|---|---:|---:|
| Athletes | 17,432 | 15,429 |
| Teams | 1,063 | 1,070 |
| Teams in Division I | 364 | 362 |
| Teams in Division II | 293 | 294 |
| Teams in Division III | 406 | 414 |
| `season` | `2025-26` | `2025-26` |
| Teams with the season `unknown` | 5 | 6 |
| Lists replaced in v2.1.3 | 33 | 61 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `men/` and `women/` have the same rows as CSV files: `all.csv`, and one file for each division with a team.
- `stats.parquet` and `stats.csv` have the statistics of the season (see below).
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Men | Women |
|---|---:|---:|
| `position_raw` | 99.6% | 99.6% |
| `hometown_raw` | 99.5% | 99.5% |
| `high_school` | 96.3% | 96.2% |
| `height_in` | 89.8% | 90.3% |
| `weight_lbs` | 69.9% | 0% |
| `major` | 29.5% | 32.5% |
| `previous_school` | 34.2% | 27.5% |

On 164 of the 2,133 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Statistics

`stats` has 27,359 rows, one for each athlete with statistics. That is 83.3% of the athletes. For 204 of the 2,133 teams it has no row at all, because their statistics were not collected or matched nobody. Leave these teams out before you read a missing row as an athlete who did not play. On the other teams 92.1% of the athletes have a row. The rest did not play or were not matched.

| Column | Meaning | Rows with a value |
|---|---|---:|
| `athlete_id`, `first_name`, `last_name` | as in the roster file | 100% |
| `gp` | games played | 100% |
| `gs` | games started | >99.9% |
| `minutes` | minutes played in the season | 100% |
| `fgm` | field goals made | 100% |
| `fga` | field goals attempted | 100% |
| `tpm` | three-point field goals made | 100% |
| `tpa` | three-point field goals attempted | >99.9% |
| `ftm` | free throws made | 100% |
| `fta` | free throws attempted | 100% |
| `pts` | points | 100% |
| `oreb` | offensive rebounds | 100% |
| `dreb` | defensive rebounds | 100% |
| `reb` | rebounds | 100% |
| `ast` | assists | 100% |
| `stl` | steals | 100% |
| `blk` | blocks | >99.9% |
| `to` | turnovers | 100% |
| `pf` | personal fouls | 100% |

## Notes

- Values of `position_group`, by number of athletes: `Guard`, `Forward`, `Center`, `Other` and `UNK`. `UNK` means that no position is listed.
- `position_raw` has a height on 84 rows (0.3%).
- 32 lists keep the season `2025-26` only because their names match a file saved on 16 April 2026. A few of them may have the 2026-27 team.
- The greatest `height_in`, 93 inches, is the height that the school publishes.
- On 1 team no senior or graduate student has statistics, although at least half of the other athletes do. The numbers of the seniors were probably missed when the pages were read.
