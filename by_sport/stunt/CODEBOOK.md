# Stunt, 2025-26 (v2.1.3)

This folder has 1,026 rows, one for each athlete on a team, from 37 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Women |
|---|---:|
| Athletes | 1,026 |
| Teams | 37 |
| Teams in Division I | 7 |
| Teams in Division II | 21 |
| Teams in Division III | 9 |
| `season` | `2026` |
| Teams with the season `unknown` | 1 |
| Lists replaced in v2.1.3 | 4 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `women/` has the same rows as CSV files: `all.csv`, and one file for each division with a team.
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Women |
|---|---:|
| `position_raw` | 67.6% |
| `hometown_raw` | 93.5% |
| `high_school` | 79.0% |
| `height_in` | 34.4% |
| `weight_lbs` | 0% |
| `major` | 25.2% |
| `previous_school` | 25.9% |

On 8 of the 37 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Notes

- `position_group` is `Athlete` on every row. That includes 332 rows without a position.
- `position_raw` has a height on 77 rows (7.5%).
