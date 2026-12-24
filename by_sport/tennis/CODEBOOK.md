# Tennis, 2025-26 (v2.1.3)

This folder has 14,114 rows, one for each athlete on a team, from 1,425 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Men | Women |
|---|---:|---:|
| Athletes | 6,881 | 7,233 |
| Teams | 650 | 775 |
| Teams in Division I | 231 | 300 |
| Teams in Division II | 128 | 175 |
| Teams in Division III | 291 | 300 |
| `season` | `2026` | `2026` |
| Teams with the season `unknown` | 2 | 0 |
| Lists replaced in v2.1.3 | 103 | 143 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `men/` and `women/` have the same rows as CSV files: `all.csv`, and one file for each division with a team.
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Men | Women |
|---|---:|---:|
| `position_raw` | 33.1% | 32.0% |
| `hometown_raw` | 97.3% | 97.9% |
| `high_school` | 81.9% | 83.8% |
| `height_in` | 54.0% | 52.6% |
| `weight_lbs` | 17.9% | 0.1% |
| `major` | 33.3% | 34.3% |
| `previous_school` | 18.3% | 17.2% |

On 200 of the 1,425 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Notes

- `position_group` is `Player` on every row. That includes 9,523 rows without a position.
- `position_raw` has a height on 4,518 rows (32.0%).
- The list of Lehman has men and women together. Every row on it has the gender `Men`.
