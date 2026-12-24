# Beach volleyball, 2025-26 (v2.1.3)

This folder has 1,680 rows, one for each athlete on a team, from 96 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Women |
|---|---:|
| Athletes | 1,680 |
| Teams | 96 |
| Teams in Division I | 65 |
| Teams in Division II | 20 |
| Teams in Division III | 11 |
| `season` | `2026` |
| Teams with the season `unknown` | 1 |
| Lists replaced in v2.1.3 | 8 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `women/` has the same rows as CSV files: `all.csv`, and one file for each division with a team.
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Women |
|---|---:|
| `position_raw` | 60.6% |
| `hometown_raw` | 98.2% |
| `high_school` | 95.0% |
| `height_in` | 83.6% |
| `weight_lbs` | 0% |
| `major` | 27.2% |
| `previous_school` | 32.2% |

On 4 of the 96 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Notes

- `position_group` is `Player` on every row. That includes 662 rows without a position.
- `position_raw` has a height on 768 rows (45.7%).
