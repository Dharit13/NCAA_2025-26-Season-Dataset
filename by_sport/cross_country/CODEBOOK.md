# Cross country, 2025-26 (v2.1.3)

This folder has 28,146 rows, one for each athlete on a team, from 1,942 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Men | Women |
|---|---:|---:|
| Athletes | 14,145 | 14,001 |
| Teams | 938 | 1,004 |
| Teams in Division I | 315 | 343 |
| Teams in Division II | 252 | 275 |
| Teams in Division III | 371 | 386 |
| `season` | `2025` | `2025` |
| Teams with the season `unknown` | 0 | 0 |
| Lists replaced in v2.1.3 | 2 | 3 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `men/` and `women/` have the same rows as CSV files: `all.csv`, and one file for each division with a team.
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Men | Women |
|---|---:|---:|
| `position_raw` | 26.0% | 27.6% |
| `hometown_raw` | 97.1% | 97.2% |
| `high_school` | 92.0% | 91.7% |
| `height_in` | 29.6% | 30.9% |
| `weight_lbs` | 11.0% | 0% |
| `major` | 29.1% | 33.0% |
| `previous_school` | 12.7% | 14.0% |

On 548 of the 1,942 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Notes

- `position_group` is `Runner` on every row. That includes 20,607 rows without a position.
- `position_raw` has a height on 5,743 rows (20.4%).
- 81% of the athletes are also on a track list of the school.
