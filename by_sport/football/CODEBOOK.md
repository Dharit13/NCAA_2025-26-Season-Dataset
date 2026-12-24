# Football, 2025-26 (v2.1.3)

This folder has 72,477 rows, one for each athlete on a team, from 660 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Men |
|---|---:|
| Athletes | 72,477 |
| Teams | 660 |
| Teams in Division I | 263 |
| Teams in Division II | 157 |
| Teams in Division III | 240 |
| `season` | `2025` |
| Teams with the season `unknown` | 0 |
| Lists replaced in v2.1.3 | 3 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `men/` has the same rows as CSV files: `all.csv`, and one file for each division with a team.
- `stats.parquet` and `stats.csv` have the statistics of the season (see below).
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Men |
|---|---:|
| `position_raw` | 99.7% |
| `hometown_raw` | 99.5% |
| `high_school` | 94.3% |
| `height_in` | 90.5% |
| `weight_lbs` | 89.5% |
| `major` | 25.7% |
| `previous_school` | 23.4% |

On 47 of the 660 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Statistics

`stats` has 34,982 rows, one for each athlete with statistics. That is 48.3% of the athletes. For 78 of the 660 teams it has no row at all, because their statistics were not collected or matched nobody. Leave these teams out before you read a missing row as an athlete who did not play. On the other teams 54.7% of the athletes have a row. The rest did not play or were not matched.

| Column | Meaning | Rows with a value |
|---|---|---:|
| `athlete_id`, `first_name`, `last_name` | as in the roster file | 100% |
| `gp` | games played | 99.2% |
| `pass_cmp` | passes completed | 6.8% |
| `pass_att` | passes attempted | 6.8% |
| `pass_yds` | passing yards | 6.8% |
| `pass_td` | touchdown passes | 6.8% |
| `pass_int` | interceptions thrown | 6.8% |
| `rush_att` | rushing attempts | 21.9% |
| `rush_yds` | net rushing yards | 21.9% |
| `rush_td` | rushing touchdowns | 21.9% |
| `rec` | receptions | 27.7% |
| `rec_yds` | receiving yards | 27.7% |
| `rec_td` | receiving touchdowns | 27.7% |
| `tackles_solo` | solo tackles | 71.1% |
| `tackles_ast` | assisted tackles | 0% |
| `tackles_tot` | tackles | 87.6% |
| `tfl` | tackles for loss | 16.5% |
| `sacks` | sacks | 16.5% |
| `def_int` | interceptions made | 87.6% |
| `pbu` | passes broken up | 16.5% |
| `fgm` | field goals made | 0% |
| `fga` | field goals attempted | 0% |
| `punts` | punts | 2.8% |
| `punt_avg` | yards per punt | 2.8% |

`tackles_ast`, `fgm` and `fga` are empty on every row.

## Notes

- Values of `position_group`, by number of athletes: `DB`, `OL`, `DL`, `WR`, `LB`, `RB`, `TE`, `ST`, `QB`, `Other`, `ATH` and `UNK`. `UNK` means that no position is listed.
- `position_raw` has a height on 65 rows (0.1%).
- Some pages give sacks and yards in one cell ("Sacks-YDS"). `sacks` can be empty for these teams.
