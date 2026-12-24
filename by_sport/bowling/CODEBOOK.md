# Bowling, 2025-26 (v2.1.3)

This folder has 792 rows, one for each athlete on a team, from 89 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Women |
|---|---:|
| Athletes | 792 |
| Teams | 89 |
| Teams in Division I | 38 |
| Teams in Division II | 35 |
| Teams in Division III | 16 |
| `season` | `2025-26` |
| Teams with the season `unknown` | 0 |
| Lists replaced in v2.1.3 | 3 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `women/` has the same rows as CSV files: `all.csv`, and one file for each division with a team.
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Women |
|---|---:|
| `position_raw` | 39.4% |
| `hometown_raw` | 96.6% |
| `high_school` | 85.0% |
| `height_in` | 40.4% |
| `weight_lbs` | 0% |
| `major` | 34.8% |
| `previous_school` | 15.3% |

On 11 of the 89 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Notes

- `position_group` is `Bowler` on every row. That includes 480 rows without a position.
- `position_raw` has a height on 247 rows (31.2%).
