# Equestrian, 2025-26 (v2.1.3)

This folder has 1,017 rows, one for each athlete on a team, from 33 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Women |
|---|---:|
| Athletes | 1,017 |
| Teams | 33 |
| Teams in Division I | 19 |
| Teams in Division II | 3 |
| Teams in Division III | 11 |
| `season` | `2025-26` |
| Teams with the season `unknown` | 0 |
| Lists replaced in v2.1.3 | 4 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `women/` has the same rows as CSV files: `all.csv`, and one file for each division with a team.
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Women |
|---|---:|
| `position_raw` | 76.1% |
| `hometown_raw` | 98.4% |
| `high_school` | 72.5% |
| `height_in` | 26.3% |
| `weight_lbs` | 0% |
| `major` | 36.5% |
| `previous_school` | 14.6% |

On 7 of the 33 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Notes

- Values of `position_group`, by number of athletes: `UNK`, `Other`, `Fences`, `Western`, `Multi`, `Horsemanship`, `Reining`, `Hunt Seat` and `Flat`. `UNK` means that no position is listed.
- `position_raw` has a height on 4 rows (0.4%).
