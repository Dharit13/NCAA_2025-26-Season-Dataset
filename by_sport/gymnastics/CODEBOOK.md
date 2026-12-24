# Gymnastics, 2025-26 (v2.1.3)

This folder has 2,032 rows, one for each athlete on a team, from 99 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Men | Women |
|---|---:|---:|
| Athletes | 314 | 1,718 |
| Teams | 15 | 84 |
| Teams in Division I | 12 | 62 |
| Teams in Division II | 0 | 4 |
| Teams in Division III | 3 | 18 |
| `season` | `2025-26` | `2025-26` |
| Teams with the season `unknown` | 0 | 0 |
| Lists replaced in v2.1.3 | 2 | 9 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `men/` and `women/` have the same rows as CSV files: `all.csv`, and one file for each division with a team.
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Men | Women |
|---|---:|---:|
| `position_raw` | 82.5% | 69.1% |
| `hometown_raw` | 99.7% | 98.8% |
| `high_school` | 83.4% | 89.8% |
| `height_in` | 76.4% | 54.7% |
| `weight_lbs` | 10.5% | 0% |
| `major` | 13.7% | 26.0% |
| `previous_school` | 20.1% | 18.7% |

On 17 of the 99 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Notes

- Values of `position_group`, by number of athletes: `All-Around`, `UNK`, `Event Specialist` and `Other`. `UNK` means that no position is listed.
- `position_raw` has a height on 117 rows (5.8%).
