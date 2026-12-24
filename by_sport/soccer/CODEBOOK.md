# Soccer, 2025-26 (v2.1.3)

This folder has 54,427 rows, one for each athlete on a team, from 1,826 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Men | Women |
|---|---:|---:|
| Athletes | 26,027 | 28,400 |
| Teams | 814 | 1,012 |
| Teams in Division I | 212 | 344 |
| Teams in Division II | 199 | 256 |
| Teams in Division III | 403 | 412 |
| `season` | `2025` | `2025` |
| Teams with the season `unknown` | 0 | 0 |
| Lists replaced in v2.1.3 | 2 | 5 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `men/` and `women/` have the same rows as CSV files: `all.csv`, and one file for each division with a team.
- `stats.parquet` and `stats.csv` have the statistics of the season (see below).
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Men | Women |
|---|---:|---:|
| `position_raw` | 99.0% | 99.1% |
| `hometown_raw` | 98.8% | 99.1% |
| `high_school` | 93.3% | 96.2% |
| `height_in` | 87.6% | 83.3% |
| `weight_lbs` | 57.5% | 0% |
| `major` | 37.8% | 36.1% |
| `previous_school` | 26.1% | 23.5% |

On 138 of the 1,826 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Statistics

`stats` has 42,759 rows, one for each athlete with statistics. That is 78.6% of the athletes. For 192 of the 1,826 teams it has no row at all, because their statistics were not collected or matched nobody. Leave these teams out before you read a missing row as an athlete who did not play. On the other teams 87.6% of the athletes have a row. The rest did not play or were not matched.

On 218 of the 501 Division I teams with statistics no athlete has goalkeeper numbers. Some sites load them with a script, and the collection did not read them.

| Column | Meaning | Rows with a value |
|---|---|---:|
| `athlete_id`, `first_name`, `last_name` | as in the roster file | 100% |
| `gp` | games played | 100% |
| `gs` | games started | 100% |
| `minutes` | minutes played | 92.9% |
| `goals` | goals | 99.9% |
| `assists` | assists | 99.9% |
| `points` | 2 for each goal and 1 for each assist | 99.9% |
| `shots` | shots | 99.9% |
| `sog` | shots on goal | 99.9% |
| `gwg` | game-winning goals | 99.9% |
| `pk_goals` | goals from penalty kicks | 99.9% |
| `pk_att` | penalty kicks taken | 99.9% |
| `yc` | yellow cards | 99.9% |
| `rc` | red cards | 99.9% |
| `gk_ga` | goals allowed | 8.1% |
| `gk_gaa` | goals allowed per 90 minutes | 8.1% |
| `gk_saves` | saves | 8.1% |
| `gk_sv_pct` | saves / (saves + goals allowed), from 0 to 1 | 8.1% |
| `gk_shutouts` | games without a goal allowed | 3.6% |

## Notes

- Values of `position_group`, by number of athletes: `Midfielder`, `Defender`, `Forward`, `Goalkeeper`, `Multi`, `Other` and `UNK`. `UNK` means that no position is listed.
- `position_raw` has a height on 110 rows (0.2%).
- The highest values of `gk_gaa` come from goalkeepers who played a few minutes.
