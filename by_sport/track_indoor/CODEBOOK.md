# Indoor track and field, 2025-26 (v2.1.3)

This folder has 60,716 rows, one for each athlete on a team, from 1,644 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Men | Women |
|---|---:|---:|
| Athletes | 30,732 | 29,984 |
| Teams | 774 | 870 |
| Teams in Division I | 280 | 346 |
| Teams in Division II | 183 | 205 |
| Teams in Division III | 311 | 319 |
| `season` | `2025-26` | `2025-26` |
| Teams with the season `unknown` | 0 | 1 |
| Lists replaced in v2.1.3 | 19 | 16 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `men/` and `women/` have the same rows as CSV files: `all.csv`, and one file for each division with a team.
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Men | Women |
|---|---:|---:|
| `position_raw` | 68.8% | 71.5% |
| `hometown_raw` | 95.0% | 95.8% |
| `high_school` | 88.4% | 88.7% |
| `height_in` | 23.6% | 24.9% |
| `weight_lbs` | 9.2% | <0.1% |
| `major` | 26.5% | 28.6% |
| `previous_school` | 11.5% | 12.3% |

On 418 of the 1,644 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Notes

- Values of `position_group`, by number of athletes: `UNK`, `Distance`, `Sprints`, `Throws`, `Multi`, `Jumps`, `Other`, `Vault` and `Hurdles`. `UNK` means that no position is listed.
- `position_raw` has a height on 1,592 rows (2.6%).
- Most schools publish one track and field roster, and both track files use it. 99.8% of the indoor athletes are also in the outdoor file. The two rows of an athlete have different IDs that are the same after `tfi_` and `tfo_`.
- The list of Marshall has men and women together. Every row on it has the gender `Women`.
