# Rowing, 2025-26 (v2.1.3)

This folder has 5,671 rows, one for each athlete on a team, from 141 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Women |
|---|---:|
| Athletes | 5,671 |
| Teams | 141 |
| Teams in Division I | 94 |
| Teams in Division II | 10 |
| Teams in Division III | 37 |
| `season` | `2025-26` |
| Teams with the season `unknown` | 0 |
| Lists replaced in v2.1.3 | 5 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `women/` has the same rows as CSV files: `all.csv`, and one file for each division with a team.
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Women |
|---|---:|
| `position_raw` | 33.1% |
| `hometown_raw` | 96.0% |
| `high_school` | 84.7% |
| `height_in` | 44.6% |
| `weight_lbs` | 0.7% |
| `major` | 26.7% |
| `previous_school` | 4.9% |

On 32 of the 141 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Notes

- `position_group` is `Rower` unless the page says `Coxswain`. That includes 3,792 rows without a position.
- `position_raw` has a height on 745 rows (13.1%).
- The lists of Bates College, Lewis and Clark, Loyola Maryland and Skidmore have men and women together. Every row on them has the gender `Women`.
