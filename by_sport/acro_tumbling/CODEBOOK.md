# Acrobatics and tumbling, 2025-26 (v2.1.3)

This folder has 1,098 rows, one for each athlete on a team, from 41 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Women |
|---|---:|
| Athletes | 1,098 |
| Teams | 41 |
| Teams in Division I | 11 |
| Teams in Division II | 22 |
| Teams in Division III | 8 |
| `season` | `2026` |
| Teams with the season `unknown` | 0 |
| Lists replaced in v2.1.3 | 1 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `women/` has the same rows as CSV files: `all.csv`, and one file for each division with a team.
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Women |
|---|---:|
| `position_raw` | 93.4% |
| `hometown_raw` | 98.2% |
| `high_school` | 93.1% |
| `height_in` | 55.5% |
| `weight_lbs` | 0% |
| `major` | 33.2% |
| `previous_school` | 10.2% |

On 3 of the 41 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Notes

- Values of `position_group`, by number of athletes: `Multi`, `Base`, `Other`, `Top`, `UNK` and `Tumbler`. `UNK` means that no position is listed.
- `position_raw` has a height on 49 rows (4.5%).
