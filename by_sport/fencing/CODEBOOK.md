# Fencing, 2025-26 (v2.1.3)

This folder has 1,209 rows, one for each athlete on a team, from 73 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Men | Women |
|---|---:|---:|
| Athletes | 573 | 636 |
| Teams | 33 | 40 |
| Teams in Division I | 20 | 25 |
| Teams in Division II | 1 | 1 |
| Teams in Division III | 12 | 14 |
| `season` | `2025-26` | `2025-26` |
| Teams with the season `unknown` | 0 | 0 |
| Lists replaced in v2.1.3 | 0 | 1 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `men/` and `women/` have the same rows as CSV files: `all.csv`, and one file for each division with a team.
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Men | Women |
|---|---:|---:|
| `position_raw` | 91.4% | 91.2% |
| `hometown_raw` | 93.0% | 93.7% |
| `high_school` | 82.5% | 85.5% |
| `height_in` | 41.4% | 43.9% |
| `weight_lbs` | 19.4% | 0% |
| `major` | 32.6% | 25.0% |
| `previous_school` | 0.3% | 0.5% |

On 26 of the 73 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Notes

- Values of `position_group`, by number of athletes: `Épée`, `Sabre`, `Foil`, `UNK`, `Other` and `Multi`. `UNK` means that no position is listed.
