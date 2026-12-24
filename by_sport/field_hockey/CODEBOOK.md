# Field hockey, 2025-26 (v2.1.3)

This folder has 6,275 rows, one for each athlete on a team, from 280 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Women |
|---|---:|
| Athletes | 6,275 |
| Teams | 280 |
| Teams in Division I | 83 |
| Teams in Division II | 34 |
| Teams in Division III | 163 |
| `season` | `2025` |
| Teams with the season `unknown` | 0 |
| Lists replaced in v2.1.3 | 1 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `women/` has the same rows as CSV files: `all.csv`, and one file for each division with a team.
- `stats.parquet` and `stats.csv` have the statistics of the season (see below).
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Women |
|---|---:|
| `position_raw` | 99.1% |
| `hometown_raw` | 99.8% |
| `high_school` | 97.5% |
| `height_in` | 80.1% |
| `weight_lbs` | 0% |
| `major` | 44.9% |
| `previous_school` | 11.7% |

On 33 of the 280 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Statistics

`stats` has 5,439 rows, one for each athlete with statistics. That is 86.7% of the athletes. For 29 of the 280 teams it has no row at all, because their statistics were not collected or matched nobody. Leave these teams out before you read a missing row as an athlete who did not play. On the other teams 95.5% of the athletes have a row. The rest did not play or were not matched.

On 38 of the 75 Division I teams with statistics no athlete has goalkeeper numbers. Some sites load them with a script, and the collection did not read them.

| Column | Meaning | Rows with a value |
|---|---|---:|
| `athlete_id`, `first_name`, `last_name` | as in the roster file | 100% |
| `gp` | games played | 100% |
| `gs` | games started | 100% |
| `minutes` | minutes played | 82.6% |
| `goals` | goals | >99.9% |
| `assists` | assists | >99.9% |
| `points` | 2 for each goal and 1 for each assist | >99.9% |
| `shots` | shots | >99.9% |
| `sog` | shots on goal | >99.9% |
| `gwg` | game-winning goals | >99.9% |
| `pk_goals` | goals from penalty strokes | >99.9% |
| `pk_att` | penalty strokes taken | >99.9% |
| `yc` | yellow cards | 0% |
| `rc` | red cards | 0% |
| `gk_ga` | goals allowed | 8.4% |
| `gk_gaa` | goals allowed per 60 minutes | 8.4% |
| `gk_saves` | saves | 8.4% |
| `gk_sv_pct` | saves / (saves + goals allowed), from 0 to 1 | 8.4% |
| `gk_shutouts` | games without a goal allowed | 7.0% |

`yc` and `rc` are empty on every row.

## Notes

- Values of `position_group`, by number of athletes: `Midfielder`, `Forward`, `Multi`, `Defender`, `Goalkeeper`, `Other` and `UNK`. `UNK` means that no position is listed.
- `position_raw` has a height on 4 rows (0.1%).
- The highest values of `gk_gaa` come from goalkeepers who played a few minutes.
