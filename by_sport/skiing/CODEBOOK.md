# Skiing, 2025-26 (v2.1.3)

This folder has 499 rows, one for each athlete on a team, from 47 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Men | Women |
|---|---:|---:|
| Athletes | 251 | 248 |
| Teams | 24 | 23 |
| Teams in Division I | 7 | 7 |
| Teams in Division II | 5 | 4 |
| Teams in Division III | 12 | 12 |
| `season` | `2025-26` | `2025-26` |
| Teams with the season `unknown` | 0 | 0 |
| Lists replaced in v2.1.3 | 5 | 3 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `men/` and `women/` have the same rows as CSV files: `all.csv`, and one file for each division with a team.
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Men | Women |
|---|---:|---:|
| `position_raw` | 35.1% | 39.1% |
| `hometown_raw` | 98.8% | 99.2% |
| `high_school` | 70.5% | 67.7% |
| `height_in` | 27.1% | 19.0% |
| `weight_lbs` | 9.2% | 0% |
| `major` | 32.7% | 22.6% |
| `previous_school` | 13.9% | 15.3% |

On 19 of the 47 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Notes

- Values of `position_group`, by number of athletes: `UNK`, `Nordic`, `Other` and `Alpine`. `UNK` means that no position is listed.
- `position_raw` has a height on 32 rows (6.4%).
- 18 of the 47 lists come from a page for alpine or for Nordic skiing only. Bates, Clarkson and St Lawrence have a page for each, so their lists probably show a part of the team.
