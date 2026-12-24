# Swimming and diving, 2025-26 (v2.1.3)

This folder has 20,783 rows, one for each athlete on a team, from 950 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Men | Women |
|---|---:|---:|
| Athletes | 9,115 | 11,668 |
| Teams | 424 | 526 |
| Teams in Division I | 133 | 197 |
| Teams in Division II | 71 | 93 |
| Teams in Division III | 220 | 236 |
| `season` | `2025-26` | `2025-26` |
| Teams with the season `unknown` | 0 | 0 |
| Lists replaced in v2.1.3 | 3 | 7 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `men/` and `women/` have the same rows as CSV files: `all.csv`, and one file for each division with a team.
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Men | Women |
|---|---:|---:|
| `position_raw` | 68.7% | 69.9% |
| `hometown_raw` | 97.8% | 97.7% |
| `high_school` | 90.1% | 90.6% |
| `height_in` | 33.5% | 34.4% |
| `weight_lbs` | 11.4% | 0% |
| `major` | 29.7% | 31.5% |
| `previous_school` | 10.1% | 9.1% |

On 263 of the 950 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Notes

- Values of `position_group`, by number of athletes: `Multi`, `UNK`, `Freestyle`, `Diving`, `Other`, `Breaststroke`, `Backstroke`, `Butterfly`, `IM`, `Distance`, `Sprint` and `Swimmer`. `UNK` means that no position is listed.
- `position_raw` has a height on 1,172 rows (5.6%).
