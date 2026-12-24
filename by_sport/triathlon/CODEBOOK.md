# Triathlon, 2025-26 (v2.1.3)

This folder has 315 rows, one for each athlete on a team, from 36 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Women |
|---|---:|
| Athletes | 315 |
| Teams | 36 |
| Teams in Division I | 16 |
| Teams in Division II | 10 |
| Teams in Division III | 10 |
| `season` | `2025` |
| Teams with the season `unknown` | 0 |
| Lists replaced in v2.1.3 | 0 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `women/` has the same rows as CSV files: `all.csv`, and one file for each division with a team.
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Women |
|---|---:|
| `position_raw` | 35.2% |
| `hometown_raw` | 97.8% |
| `high_school` | 74.3% |
| `height_in` | 39.0% |
| `weight_lbs` | 0% |
| `major` | 30.2% |
| `previous_school` | 7.6% |

On 8 of the 36 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Notes

- `position_group` is `Triathlete` on every row. That includes 204 rows without a position.
- `position_raw` has a height on 111 rows (35.2%).
