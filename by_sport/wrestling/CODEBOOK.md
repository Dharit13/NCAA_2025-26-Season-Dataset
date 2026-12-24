# Wrestling, 2025-26 (v2.1.3)

This folder has 10,726 rows, one for each athlete on a team, from 390 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Men | Women |
|---|---:|---:|
| Athletes | 8,767 | 1,959 |
| Teams | 283 | 107 |
| Teams in Division I | 79 | 6 |
| Teams in Division II | 74 | 37 |
| Teams in Division III | 130 | 64 |
| `season` | `2025-26` | `2025-26` |
| Teams with the season `unknown` | 0 | 0 |
| Lists replaced in v2.1.3 | 3 | 1 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `men/` and `women/` have the same rows as CSV files: `all.csv`, and one file for each division with a team.
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Men | Women |
|---|---:|---:|
| `position_raw` | 78.1% | 67.5% |
| `hometown_raw` | 98.5% | 96.4% |
| `high_school` | 94.6% | 95.0% |
| `height_in` | 33.4% | 34.3% |
| `weight_lbs` | 53.8% | 31.1% |
| `major` | 32.7% | 37.6% |
| `previous_school` | 14.9% | 16.2% |

On 34 of the 390 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Notes

- `position_raw` has a height on 1,860 rows (17.3%).
- `position_group` is the weight class where the page gives it. `UNK` means that no class is listed.
- `weight_lbs` is almost always the weight class and not the body weight: 97.7% of the 5,323 values are the limit of a class.
