# Codebook & Data Dictionary — NCAA All-Sports Rosters 2025-26

**Version 2.1.3** (named + enriched build of 2026-08-14, corrected 2026-12-24). One row per athlete per
sport-roster; 2025-26 athletic year; 28 NCAA sports;
D1/D2/D3; both genders. **513,449 rows.**

The release has three parts, all joined on `athlete_id` — **21 roster columns +
7 bio-sidecar columns (27 distinct fields across two files) + per-sport stats**:

- **Roster file** — `data/ncaa_all_sports_rosters_2025-26_enriched.{csv,parquet}`
  (**21 columns**: identity + team + hometown; **named**: `first_name`/`last_name`
  are public in v2.1).
- **Bio sidecar** — `data/ncaa_athlete_bio_2025-26.{csv,parquet}` (**7 columns**;
  v2.1.1 split: the six sparse bio columns live here, not in the roster file).
  Covers every sport — it joins to the full roster file or any slice.
- **Stats sidecars** — 10 sports carry a separate per-sport season-stats file
  `by_sport/<sport>/stats.{parquet,csv}` with **sport-specific columns by design**
  (see "Stats-sidecar architecture" below). Stats join **within one sport only**,
  starting from that sport's roster slice.

Each CSV has a Parquet twin with identical data (typed nulls instead of empty strings).
Per-sport slices and per-gender/division CSV splits live under
[../by_sport/](../by_sport/README.md). Machine-readable column list with coverage:
[../samples/data_dictionary.csv](../samples/data_dictionary.csv). Release context:
[../DATASHEET.md](../DATASHEET.md).

---

## Read first

- **Some lists have no known season.** A school's roster page moves on to the new team every year.
  Where nothing confirms that a list is from 2025-26, `athletic_year` and `season` are `unknown`
  (266 rows on 24 lists), and the list may have another year's team.
  [../RELEASE_NOTES.md](../RELEASE_NOTES.md) names these lists and says what counts as confirmed.
- **A blank means that the value was not captured.** Often the school does not publish it.
  Women's weights are almost never listed (softball 0%, field hockey 0%, women's volleyball
  0%), and running sports often leave out heights. The file cannot tell this apart from a
  page that the collection of August 2026 did not reach: 2,973 of the 19,595 teams have
  no bio value for any athlete. The shares by sport are in [../samples/sport_summary.csv](../samples/sport_summary.csv).
- **Raw + parsed pairs ship together by policy.** `height_raw`/`height_in` and
  `weight_raw`/`weight_lbs`: the raw column is the as-published string, the parsed
  column is derived from it and is null where the string could not be parsed.
- **Cross-sport counting:** `track_indoor` and `track_outdoor` share source rows by
  design (distinct `tfi_`/`tfo_` ids). Decide your unit of analysis before deduping.
  The file has no ID for a person.
- **Named release.** Names are school-published facts from public roster pages. Do not
  use the data to evaluate, rank, or make decisions about individual athletes, or for
  any commercial use of athletes' identities (no NIL/publicity rights are granted).

---

## Roster file — 21 columns (bio columns moved to the sidecar in v2.1.1)

Column order is locked: `athlete_id`, `first_name`, `last_name`, then the 18
remaining v2.0.5 roster columns unchanged. The six bio columns ship only in the
bio sidecar (next section). Coverage % = share of the 513,449 rows non-null
(authoritative values from `samples/data_dictionary.csv`).

### Identity (new in v2.1)

| Column | Type | Cov% | Description |
|---|---|---:|---|
| `athlete_id` | string | 100.0 | Stable surrogate key, sport-prefixed. Globally unique; joins to the bio sidecar and the per-sport stats files. Two athletes in Beloit men's ice hockey share a name, and the ID of the second one ends in `_2`. The indoor and outdoor track rows of one athlete share the part after the prefix. |
| `first_name` | string | 99.5 | First/given name as school-published (public in v2.1). May be a nickname or initials where that is what the school publishes. Empty where the school gives only the last name (2,407 rows). |
| `last_name` | string | 100.0 | Last/family name as school-published. v2.1 repaired inherited scrape defects (1,562 comma-swaps, 407 jersey-number leaks, 2 trailing commas, 1 manual fix); all changes ledger-logged. Empty on 44 rows. |

### Roster columns (carried from v2.0.5)

| Column | Type | Cov% | Description |
|---|---|---:|---|
| `sport` | string | 100.0 | Sport registry key (`basketball`, `track_indoor`, ...). Indoor/outdoor track share source rows by design. |
| `athletic_year` | string | 100.0 | `2025-26`, or `unknown` where the list's season is not confirmed (see "Read first"). Filter on this column. |
| `season` | string | 100.0 | Sport's own season label (`2025` fall, `2026` spring, `2025-26` winter/full-year), or `unknown` in the same rows as `athletic_year`. The label only names the sport's calendar, see the table below. |
| `division` | string | 100.0 | `D1`, `D2` or `D3` in 2025-26, from the NCAA's sponsor lists. In 11 sports the list on file is for 2026-27, and Saint Francis, Azusa Pacific and West Florida have another division there. Augustana (South Dakota) men's ice hockey is `D1`, although its list says D2. |
| `gender` | string | 100.0 | `Women` / `Men` (team competition gender). |
| `conference` | string | 100.0 | The school's main conference in 2025-26, not checked against the sport. A team in a sport that this conference does not have keeps the label, such as 57 of the 63 Division I men's ice hockey teams. 221 of the 19,595 teams have another label than most teams of their school, 84 of them `Independent`. |
| `school` | string | 100.0 | Institution name (roster short name). |
| `position_raw` | string | 81.5 | Position/event/weight-class as listed; semantics vary by sport. On 22,442 rows it starts with a height, most often in cross country, tennis and golf. On 689 of them the bio file has no `height_in`. Some cells also have a major, a former club or the class, where the page puts them in the same place. |
| `position_group` | string | 100.0 | Sport-specific standardized grouping. `UNK` where no position is listed, except in cross country, golf, tennis, rowing, beach volleyball, bowling, stunt and triathlon. There such a row has the group of the whole sport, such as `Golfer` (45,832 rows). |
| `class_year_raw` | string | 99.1 | Class as listed (`Fr.`, `R-So.`, `Gr.`). |
| `class_standing` | string | 100.0 | Standardized: `Fr`/`So`/`Jr`/`Sr`/`Gr`/`UNK`. A redshirt class counts as the class it names (R-So. is So; about 32,000 rows), and a fifth year is usually Gr. Of the 9,166 rows with `UNK`, 4,396 have no text in `class_year_raw`, and 2,813 have a graduation year there. |
| `hometown_raw` | string | 97.9 | Hometown as listed. |
| `hometown_city` | string | 97.9 | Parsed city. |
| `hometown_state` | string | 89.8 | US state/territory, USPS 2-letter (US athletes incl. PR/VI/GU/AS/MP). Parsed from the hometown. On 6,477 rows the hometown text names no state (the page gives a city only). There the state comes from a gazetteer, tried in the school's state first, and can be wrong for a town of the same name elsewhere. |
| `origin` | string | 100.0 | `domestic` (461,256) / `international` (40,780) / `unknown` (11,413). Roster-listed origin, **not** citizenship. US territories are `domestic`. `unknown` if the hometown is empty or names no clear place. |
| `high_school` | string | 92.6 | High school / prep / academy as listed (institution-published free text). |
| `high_school_is_academy` | 0/1 | 99.8 | Old flag from v2.0, a text match. It is 1 mostly where `high_school` contains Academy or Prep, but the rule is not exact. It is not a type of school and does not measure private schooling. |
| `source_url` | string | 100.0 | Roster page / API endpoint the row came from. |

`season` by sport:

| Label | Sports |
|---|---|
| `2025` | cross country, field hockey, football, rugby, soccer, triathlon, women's volleyball and men's water polo |
| `2026` | acrobatics and tumbling, baseball, beach volleyball, golf, lacrosse, softball, stunt, tennis, men's volleyball and women's water polo |
| `2025-26` | basketball, bowling, equestrian, fencing, gymnastics, ice hockey, rowing, skiing, swimming and diving, indoor track and field, outdoor track and field and wrestling |

Outdoor track has `2025-26` because its lists come from the same pages as indoor track.

---

## Bio sidecar — `data/ncaa_athlete_bio_2025-26.{parquet,csv}` (7 columns)

The **only** home of the six sparse enrichment columns as of v2.1.1:
`athlete_id` + `major`, `previous_school`, `height_raw`, `height_in`,
`weight_raw`, `weight_lbs` — **377,844 rows**, only athletes with at least one
of those fields published (73.6% of the release). It covers **every sport**, so
it joins to the full roster file, any sport slice, or any gender/division CSV.
Within the sidecar the fields are much denser than a full-roster denominator
suggests; both rates are given below (Cov% in-file / of all 513,449 rows).

| Column | Type | Cov% (in-file / all) | Description |
|---|---|---:|---|
| `athlete_id` | string | 100.0 / 73.6 | Join key — subset of the roster file's ids. Athletes without a bio value have **no row** here. |
| `major` | string | 42.4 / 31.2 | Academic major as listed on the roster/bio page, free text as published. Publication varies by school and platform; null means that it was not captured, not "undeclared". |
| `previous_school` | string | 26.7 / 19.7 | Previous school as listed — **source-labeled**: some schools list a college, some a junior/club team, some a high school. The value is reproduced as published; do not reinterpret it as a transfer flag or assume a level. |
| `height_raw` | string | 85.4 / 62.9 | Height exactly as published (e.g. `6-2`, `5'11"`). |
| `height_in` | float | 85.4 / 62.8 | Height parsed to inches from `height_raw`. Null where unpublished or unparseable. |
| `weight_raw` | string | 41.2 / 30.3 | Weight exactly as published (e.g. `185`, `185 lbs`). In wrestling it is almost always the weight class (97.7% equal the limit of a class) and not the body weight. |
| `weight_lbs` | int | 41.1 / 30.3 | Weight parsed to integer pounds from `weight_raw`, so in wrestling almost always the weight class. Null where unpublished or unparseable (309 raw weights and 144 raw heights could not be parsed). |

Join it in when you need the bio fields (left join: no sidecar row → null bio
columns):

```python
import pandas as pd
roster = pd.read_parquet("data/ncaa_all_sports_rosters_2025-26_enriched.parquet")
bio    = pd.read_parquet("data/ncaa_athlete_bio_2025-26.parquet")
df = roster.merge(bio, on="athlete_id", how="left")  # 513,449 rows, 27 columns
```

---

## Stats-sidecar architecture (new in v2.1)

Ten sports ship a separate per-sport season-stats file. Stat columns are
**sport-specific by design** — a batting line, a goalie line, and a passing line do not
belong in one wide table — so the sidecars are **never merged into a single cross-sport
file**, and a stats join starts from that sport's roster slice, never the cross-sport
file. Each sidecar holds one row per athlete with ≥1 published stat line, joined on
`athlete_id`. Every stats file also carries `first_name`/`last_name` so it reads
standalone — drop them when joining to a roster slice, which already has both:

```python
import pandas as pd
roster = pd.read_parquet("by_sport/ice_hockey/all.parquet")   # THIS sport's roster slice
stats  = pd.read_parquet("by_sport/ice_hockey/stats.parquet")

# drop the stats file's standalone name columns — the roster slice has them
df = roster.merge(stats.drop(columns=["first_name", "last_name"]),
                  on="athlete_id", how="left")
```

A left merge keeps the athletes without a statistics row. They did not play, were not
matched, or are on a team whose statistics were not collected. 966 of the 9,279 teams
in the ten sports have no statistics row at all. Leave them out before you read a missing
row as an athlete who did not play.

| Sport | Stats rows | Sidecar |
|---|---:|---|
| baseball | 27,470 | `by_sport/baseball/stats.{parquet,csv}` |
| basketball | 27,359 | `by_sport/basketball/stats.{parquet,csv}` |
| field_hockey | 5,439 | `by_sport/field_hockey/stats.{parquet,csv}` |
| football | 34,982 | `by_sport/football/stats.{parquet,csv}` |
| ice_hockey | 6,345 | `by_sport/ice_hockey/stats.{parquet,csv}` |
| lacrosse | 24,789 | `by_sport/lacrosse/stats.{parquet,csv}` |
| soccer | 42,759 | `by_sport/soccer/stats.{parquet,csv}` |
| softball | 17,160 | `by_sport/softball/stats.{parquet,csv}` |
| volleyball | 17,767 | `by_sport/volleyball/stats.{parquet,csv}` |
| water_polo | 1,619 | `by_sport/water_polo/stats.{parquet,csv}` |

Total: **205,689 athletes have a stat row: 72.1% of those in the ten sports, 40.1% of all.**

**Stat vocabularies.** Each sport's stat columns are defined in that sport's own
codebook, `by_sport/<sport>/CODEBOOK.md` (e.g.
[ice_hockey](../by_sport/ice_hockey/CODEBOOK.md): `gp, goals, assists, points,
plus_minus, minutes, goalie_*`; [baseball](../by_sport/baseball/CODEBOOK.md): batting +
pitching lines; [football](../by_sport/football/CODEBOOK.md): position-group passing /
rushing / receiving / defense / kicking columns). The same codebooks say which
columns are empty and how many teams have no goalkeeper or pitching numbers. In ice hockey
`minutes` counts minor penalties, not time on ice.

---

## Notes

- **Checks.** In August 2026 about 3,000 values of some 330 athletes were compared with the
  schools' pages, and statistics with record books. This did not test whether every list shows
  the 2025-26 team. See [../DATASHEET.md](../DATASHEET.md) §3.
- **v2.1.3 row delta.** 513,588 → 513,449: errors corrected. See
  [../RELEASE_NOTES.md](../RELEASE_NOTES.md).
- **v2.1.2 row delta.** 513,655 → 513,588: 67 rows removed.
- **v2.1 row delta.** 514,696 → 513,655: −845 platform dual-render duplicate rows,
  −196 header-artifact rows. See [../DATASHEET.md](../DATASHEET.md) §4 and
  [../OFFICIAL_COMPARISON.md](../OFFICIAL_COMPARISON.md).
- **Governance.** Research-tier variables (BISG race predictions, income/SES, tract,
  mobility joins) appear in **no** distributed file. License CC0 1.0 (citation
  requested; no NIL/publicity grant). DOI 10.57967/hf/9512. Opt-out:
  dharits3@gmail.com.
- **Per-sport semantics** live in each `by_sport/<sport>/CODEBOOK.md`.
