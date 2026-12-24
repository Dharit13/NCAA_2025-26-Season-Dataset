# Golf, 2025-26 (v2.1.3)

This folder has 13,585 rows, one for each athlete on a team, from 1,463 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Men | Women |
|---|---:|---:|
| Athletes | 8,116 | 5,469 |
| Teams | 774 | 689 |
| Teams in Division I | 305 | 282 |
| Teams in Division II | 194 | 180 |
| Teams in Division III | 275 | 227 |
| `season` | `2026` | `2026` |
| Teams with the season `unknown` | 3 | 3 |
| Lists replaced in v2.1.3 | 129 | 125 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `men/` and `women/` have the same rows as CSV files: `all.csv`, and one file for each division with a team.
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Men | Women |
|---|---:|---:|
| `position_raw` | 25.3% | 23.8% |
| `hometown_raw` | 97.5% | 98.1% |
| `high_school` | 89.3% | 90.7% |
| `height_in` | 42.2% | 38.2% |
| `weight_lbs` | 15.4% | 0% |
| `major` | 30.5% | 30.0% |
| `previous_school` | 20.6% | 18.6% |

On 259 of the 1,463 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Notes

- `position_group` is `Golfer` on every row. That includes 10,232 rows without a position.
- `position_raw` has a height on 3,007 rows (22.1%).
