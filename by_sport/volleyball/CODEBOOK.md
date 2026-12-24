# Volleyball, 2025-26 (v2.1.3)

This folder has 21,341 rows, one for each athlete on a team, from 1,223 teams. The [main codebook](../../data/CODEBOOK.md) explains the roster and bio columns.

|  | Men | Women |
|---|---:|---:|
| Athletes | 3,264 | 18,077 |
| Teams | 188 | 1,035 |
| Teams in Division I | 30 | 341 |
| Teams in Division II | 34 | 280 |
| Teams in Division III | 124 | 414 |
| `season` | `2026` | `2025` |
| Teams with the season `unknown` | 0 | 0 |
| Lists replaced in v2.1.3 | 4 | 0 |

[lists_without_season.csv](../../samples/lists_without_season.csv) names the teams with an unknown season, and [changes_v2.1.3_by_list.csv](../../samples/changes_v2.1.3_by_list.csv) shows what changed on each list since v2.1.2.

## Files

- `all.parquet` and `all.csv` have every row, with the 21 columns of the roster file.
- `men/` and `women/` have the same rows as CSV files: `all.csv`, and one file for each division with a team.
- `stats.parquet` and `stats.csv` have the statistics of the season (see below).
- The bio columns are in `data/ncaa_athlete_bio_2025-26`. Join them on `athlete_id`.

## Rows with a value

| Column | Men | Women |
|---|---:|---:|
| `position_raw` | 99.6% | 99.6% |
| `hometown_raw` | 99.7% | 99.4% |
| `high_school` | 96.1% | 96.8% |
| `height_in` | 90.9% | 90.6% |
| `weight_lbs` | 28.6% | 0% |
| `major` | 40.6% | 36.9% |
| `previous_school` | 17.8% | 23.4% |

On 89 of the 1,223 teams no athlete has a height, weight, major or previous school. A blank means that the value was not captured. The file does not show whether the school publishes it.

## Statistics

`stats` has 17,767 rows, one for each athlete with statistics. That is 83.3% of the athletes. For 123 of the 1,223 teams it has no row at all, because their statistics were not collected or matched nobody. Leave these teams out before you read a missing row as an athlete who did not play. On the other teams 92.6% of the athletes have a row. The rest did not play or were not matched.

| Column | Meaning | Rows with a value |
|---|---|---:|
| `athlete_id`, `first_name`, `last_name` | as in the roster file | 100% |
| `mp` | matches played | 100% |
| `sets` | sets played | 100% |
| `kills` | kills | 100% |
| `errors` | attack errors | 100% |
| `ta` | attacks | 100% |
| `pct` | hitting percentage, (`kills` - `errors`) / `ta` | 100% |
| `assists` | assists | 100% |
| `digs` | digs | 86.9% |
| `aces` | service aces | 100% |
| `serve_errors` | service errors | 100% |
| `block_solos` | solo blocks | 86.9% |
| `block_assists` | block assists | 86.9% |
| `blocks` | solo blocks + block assists | 86.9% |
| `recv_errors` | reception errors | 86.9% |
| `points` | kills + aces + solo blocks + half of the block assists | 100% |

## Notes

- Values of `position_group`, by number of athletes: `Outside Hitter`, `Libero/DS`, `Middle Blocker`, `Multi`, `Setter`, `Opposite`, `Other` and `UNK`. `UNK` means that no position is listed.
- `position_raw` has a height on 21 rows (0.1%).
