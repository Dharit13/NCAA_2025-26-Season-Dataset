# Rugby, 2025-26 (v2.1.3)

This folder has 823 rows, one for each athlete on a team, from 30 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Women |
|---|---:|
| Athletes | 823 |
| Teams | 30 |
| Teams in Division I | 14 |
| Teams in Division II | 7 |
| Teams in Division III | 9 |
| `season` | `2025` |
| Teams with the season `unknown` | 1 |
| Lists replaced in v2.1.3 | 1 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `women/` has the same rows as CSV files: `all.csv`, and one file for each division with a team.
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Women |
|---|---:|
| `position_raw` | 75.6% |
| `hometown_raw` | 97.8% |
| `high_school` | 89.1% |
| `height_in` | 57.5% |
| `weight_lbs` | 0% |
| `major` | 17.6% |
| `previous_school` | 4.5% |

On 4 of the 30 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Notes

- Values of `position_group`, by number of athletes: `Other`, `Forward`, `UNK`, `Back` and `Multi`. `UNK` means that no position is listed.
- `position_raw` has a height on 139 rows (16.9%).
