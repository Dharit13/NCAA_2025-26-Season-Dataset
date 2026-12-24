# Ice hockey, 2025-26 (v2.1.3)

This folder has 7,524 rows, one for each athlete on a team, from 281 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Men | Women |
|---|---:|---:|
| Athletes | 4,474 | 3,050 |
| Teams | 158 | 123 |
| Teams in Division I | 63 | 40 |
| Teams in Division II | 6 | 5 |
| Teams in Division III | 89 | 78 |
| `season` | `2025-26` | `2025-26` |
| Teams with the season `unknown` | 0 | 0 |
| Lists replaced in v2.1.3 | 1 | 0 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `men/` and `women/` have the same rows as CSV files: `all.csv`, and one file for each division with a team.
- `stats.parquet` and `stats.csv` have the statistics of the season (see below).
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Men | Women |
|---|---:|---:|
| `position_raw` | 99.9% | >99.9% |
| `hometown_raw` | 93.2% | 96.5% |
| `high_school` | 84.7% | 92.1% |
| `height_in` | 89.7% | 84.5% |
| `weight_lbs` | 76.0% | 0% |
| `major` | 13.8% | 15.9% |
| `previous_school` | 39.0% | 31.1% |

On 32 of the 281 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Statistics

`stats` has 6,345 rows, one for each athlete with statistics. That is 84.3% of the athletes. For 32 of the 281 teams it has no row at all, because their statistics were not collected or matched nobody. Leave these teams out before you read a missing row as an athlete who did not play. On the other teams 95.3% of the athletes have a row. The rest did not play or were not matched.

On 40 of the 93 Division I teams with statistics no athlete has goalie numbers. Some sites load them with a script, and the collection did not read them.

| Column | Meaning | Rows with a value |
|---|---|---:|
| `athlete_id`, `first_name`, `last_name` | as in the roster file | 100% |
| `gp` | games played | 100% |
| `goals` | goals | 100% |
| `assists` | assists | 100% |
| `points` | goals + assists | 100% |
| `plus_minus` | plus-minus | 73.8% |
| `minutes` | minor penalties, not minutes played | 100% |
| `goalie_ga` | goals allowed | 9.6% |
| `goalie_gaa` | goals-against average | 9.6% |
| `goalie_saves` | saves | 9.6% |
| `goalie_sv_pct` | saves / (saves + goals allowed), from 0 to 1 | 9.6% |

## Notes

- Values of `position_group`, by number of athletes: `Forward`, `Defense`, `Goaltender`, `Multi`, `Other` and `UNK`. `UNK` means that no position is listed.
- `position_raw` has a height on 1 row (<0.1%).
- `minutes` comes from a column that the schools' pages call MIN. It counts minor penalties. The file has no time on ice.
- Most positive values of `plus_minus` are missing, because the collection did not read numbers with a plus sign. 37 of the 93 Division I teams with statistics have some, and no team in Divisions II and III does. An average of this column is too low.
