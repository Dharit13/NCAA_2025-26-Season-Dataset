---
license: cc0-1.0
language:
  - en
pretty_name: NCAA All-Sports Rosters 2025-26
size_categories:
  - 100K<n<1M
tags:
  - tabular
  - sports
  - sports-analytics
  - ncaa
  - college-athletics
  - rosters
  - student-athletes
  - recruiting
  - higher-education
  - social-science
  - demographics
  - united-states
configs:
  - config_name: default
    data_files:
      - split: full
        path: data/ncaa_all_sports_rosters_2025-26_enriched.parquet
  - config_name: bio
    data_files:
      - split: full
        path: data/ncaa_athlete_bio_2025-26.parquet
  - config_name: acro_tumbling
    data_files:
      - split: full
        path: by_sport/acro_tumbling/all.parquet
  - config_name: baseball
    data_files:
      - split: full
        path: by_sport/baseball/all.parquet
  - config_name: basketball
    data_files:
      - split: full
        path: by_sport/basketball/all.parquet
  - config_name: beach_volleyball
    data_files:
      - split: full
        path: by_sport/beach_volleyball/all.parquet
  - config_name: bowling
    data_files:
      - split: full
        path: by_sport/bowling/all.parquet
  - config_name: cross_country
    data_files:
      - split: full
        path: by_sport/cross_country/all.parquet
  - config_name: equestrian
    data_files:
      - split: full
        path: by_sport/equestrian/all.parquet
  - config_name: fencing
    data_files:
      - split: full
        path: by_sport/fencing/all.parquet
  - config_name: field_hockey
    data_files:
      - split: full
        path: by_sport/field_hockey/all.parquet
  - config_name: football
    data_files:
      - split: full
        path: by_sport/football/all.parquet
  - config_name: golf
    data_files:
      - split: full
        path: by_sport/golf/all.parquet
  - config_name: gymnastics
    data_files:
      - split: full
        path: by_sport/gymnastics/all.parquet
  - config_name: ice_hockey
    data_files:
      - split: full
        path: by_sport/ice_hockey/all.parquet
  - config_name: lacrosse
    data_files:
      - split: full
        path: by_sport/lacrosse/all.parquet
  - config_name: rowing
    data_files:
      - split: full
        path: by_sport/rowing/all.parquet
  - config_name: rugby
    data_files:
      - split: full
        path: by_sport/rugby/all.parquet
  - config_name: skiing
    data_files:
      - split: full
        path: by_sport/skiing/all.parquet
  - config_name: soccer
    data_files:
      - split: full
        path: by_sport/soccer/all.parquet
  - config_name: softball
    data_files:
      - split: full
        path: by_sport/softball/all.parquet
  - config_name: stunt
    data_files:
      - split: full
        path: by_sport/stunt/all.parquet
  - config_name: swimming
    data_files:
      - split: full
        path: by_sport/swimming/all.parquet
  - config_name: tennis
    data_files:
      - split: full
        path: by_sport/tennis/all.parquet
  - config_name: track_indoor
    data_files:
      - split: full
        path: by_sport/track_indoor/all.parquet
  - config_name: track_outdoor
    data_files:
      - split: full
        path: by_sport/track_outdoor/all.parquet
  - config_name: triathlon
    data_files:
      - split: full
        path: by_sport/triathlon/all.parquet
  - config_name: volleyball
    data_files:
      - split: full
        path: by_sport/volleyball/all.parquet
  - config_name: water_polo
    data_files:
      - split: full
        path: by_sport/water_polo/all.parquet
  - config_name: wrestling
    data_files:
      - split: full
        path: by_sport/wrestling/all.parquet
  - config_name: baseball_stats
    data_files:
      - split: full
        path: by_sport/baseball/stats.parquet
  - config_name: basketball_stats
    data_files:
      - split: full
        path: by_sport/basketball/stats.parquet
  - config_name: field_hockey_stats
    data_files:
      - split: full
        path: by_sport/field_hockey/stats.parquet
  - config_name: football_stats
    data_files:
      - split: full
        path: by_sport/football/stats.parquet
  - config_name: ice_hockey_stats
    data_files:
      - split: full
        path: by_sport/ice_hockey/stats.parquet
  - config_name: lacrosse_stats
    data_files:
      - split: full
        path: by_sport/lacrosse/stats.parquet
  - config_name: soccer_stats
    data_files:
      - split: full
        path: by_sport/soccer/stats.parquet
  - config_name: softball_stats
    data_files:
      - split: full
        path: by_sport/softball/stats.parquet
  - config_name: volleyball_stats
    data_files:
      - split: full
        path: by_sport/volleyball/stats.parquet
  - config_name: water_polo_stats
    data_files:
      - split: full
        path: by_sport/water_polo/stats.parquet
---

# NCAA All Sports Rosters 2025-26

Published rosters of NCAA teams for one athletic year, with names.
**513,449 athlete roster records** in **28 sports** at **1,086 schools**, all three divisions (D1/D2/D3), men's and women's
teams, for 2025-26, the first season under the House v. NCAA settlement. A list is the
roster of one team: one school, sport and gender. The season
of 266 rows on 24 lists is not known. The facts about athletes come from official school athletics
sites. `division` and `conference` describe the team and have other sources.

For 2025-26 the NCAA counts 20,012 teams and 551,196 athletes in these sports. The dataset has 19,595
teams and 513,449 athletes, which is 97.9% and 93.2% of those numbers. In the 17 sports that could be
compared by name with a 2025-26 NCAA sponsor list (74 of 131 sport, gender and division groups), 6,323 of the 6,578 teams
listed have a roster here (96.1%). [OFFICIAL_COMPARISON.md](OFFICIAL_COMPARISON.md) has the details.

v2.1.3 corrects v2.1.2. At least 482 lists had the 2026-27 team and are replaced. `origin`, `division` and
other columns are corrected too. [RELEASE_NOTES.md](RELEASE_NOTES.md) explains the changes, and
[samples/changes_v2.1.3_by_list.csv](samples/changes_v2.1.3_by_list.csv) shows which lists
changed.

- Names are public since v2.1.0 (14 August 2026). Some schools publish one name only: `first_name`
  is empty on 2,407 rows and `last_name` on 44.
- Height, weight, major and previous school are in a second file, `data/ncaa_athlete_bio_2025-26`.
  Ten sports also have a file with season statistics, `by_sport/<sport>/stats.parquet`.
  `athlete_id` joins the files.

**What it's for:** recruiting geography, international participation, division
and gender structure, high-school → college pathways, playing time within
a team (roster × stats), academic-major composition, transfer pathways
(`previous_school`), anthropometrics by sport — at individual-record resolution.

## Three things it shows out of the box

1. **Tennis (40.1%) and ice hockey (28.5%) have the highest shares of athletes whose
   listed hometown is outside the United States.** Golf (19.9%) and water polo
   (18.6%) follow. The lowest shares are in stunt (0.2%), wrestling (0.7%), football (1.0%) and softball (1.0%). (Sports with ≥1,000 athletes.)
2. **Division III has the most roster records:** 203,188, against 185,637 in Division I and
   124,624 in Division II. The NCAA counts 209,441 athletes in Division III and 203,057 in
   Division I, so the real gap is smaller than in this file.
3. **Women's weights are almost never listed.** Football rosters list weight for 89.5% of
   athletes, and softball and field hockey rosters for none. Of the 223,040 women in the
   file, 653 have a weight, 609 of them in wrestling.

## Quick start

Load the roster file (Parquet, 513,449 × 21; bio and stats join in below — see
**Joining the files**):

```python
import pandas as pd
df = pd.read_parquet("hf://datasets/dharits3/ncaa-college-athlete-rosters-2025-26/data/ncaa_all_sports_rosters_2025-26_enriched.parquet")
```

Load a single sport without downloading the rest — every sport is a config, the
bio sidecar is the `bio` config, and each of the 10 stats sidecars is a
`<sport>_stats` config:

```python
from datasets import load_dataset
soccer = load_dataset("dharits3/ncaa-college-athlete-rosters-2025-26", "soccer", split="full")
```

Just want a look? [`samples/ncaa_rosters_sample_10000.csv`](samples/ncaa_rosters_sample_10000.csv)
is a 9,950-row sample; [`samples/sport_summary.csv`](samples/sport_summary.csv)
has per-sport counts and coverage.

## Joining the files

Every file in the release joins on **`athlete_id`**, with two scopes:

- The **bio sidecar** (`data/ncaa_athlete_bio_2025-26`) is one file covering
  every sport — it joins to the full roster file, any sport slice, or any
  gender/division CSV.
- **Stats joins are within ONE sport only.** Stat columns are sport-specific
  (a goalie's GAA has no football equivalent), so a stats join starts from that
  sport's roster slice under `by_sport/`, never the cross-sport file.

Every stats file also carries `first_name`/`last_name` so it reads standalone;
drop them before joining to a roster slice, which already has both.

**(a) Roster + bio** — works across all sports:

```python
import pandas as pd
base   = "hf://datasets/dharits3/ncaa-college-athlete-rosters-2025-26"
roster = pd.read_parquet(f"{base}/data/ncaa_all_sports_rosters_2025-26_enriched.parquet")  # 513,449 × 21
bio    = pd.read_parquet(f"{base}/data/ncaa_athlete_bio_2025-26.parquet")                  # 377,844 × 7
df = roster.merge(bio, on="athlete_id", how="left")  # 513,449 rows, 27 columns
# athletes without a bio value have no sidecar row -> NaN bio columns
```

**(b) One sport's roster slice + its stats** (basketball):

```python
import pandas as pd
base   = "hf://datasets/dharits3/ncaa-college-athlete-rosters-2025-26"
roster = pd.read_parquet(f"{base}/by_sport/basketball/all.parquet")    # 32,861 roster rows
stats  = pd.read_parquet(f"{base}/by_sport/basketball/stats.parquet")  # 27,359 stat rows
# stats files carry first_name/last_name for standalone readability;
# drop them here — the roster slice already has both.
bb = roster.merge(stats.drop(columns=["first_name", "last_name"]), on="athlete_id", how="left")
# left join keeps all 32,861 athletes; no statistics row -> NaN stats
```

**(c) The full three-file pattern for one sport** (roster slice + bio + stats):

```python
import pandas as pd
base   = "hf://datasets/dharits3/ncaa-college-athlete-rosters-2025-26"
roster = pd.read_parquet(f"{base}/by_sport/basketball/all.parquet")       # one sport's roster slice
bio    = pd.read_parquet(f"{base}/data/ncaa_athlete_bio_2025-26.parquet") # bio sidecar (all sports)
stats  = pd.read_parquet(f"{base}/by_sport/basketball/stats.parquet")     # THIS sport's stat columns

full = (roster
        .merge(bio, on="athlete_id", how="left")
        .merge(stats.drop(columns=["first_name", "last_name"]), on="athlete_id", how="left"))
```

**(d) With the `datasets` library** — the sidecars are configs too:

```python
from datasets import load_dataset
bio      = load_dataset("dharits3/ncaa-college-athlete-rosters-2025-26", "bio", split="full")
bb_stats = load_dataset("dharits3/ncaa-college-athlete-rosters-2025-26", "basketball_stats", split="full")
```

DuckDB / Polars read (and join) the same paths:

```sql
SELECT r.sport, count(*) AS athletes,
       round(100.0 * avg(CASE WHEN b.height_in IS NOT NULL THEN 1 ELSE 0 END), 1) AS height_pct,
       round(100.0 * avg(CASE WHEN r.origin = 'international' THEN 1 ELSE 0 END), 1) AS intl_pct
FROM read_parquet('hf://datasets/dharits3/ncaa-college-athlete-rosters-2025-26/data/ncaa_all_sports_rosters_2025-26_enriched.parquet') r
LEFT JOIN read_parquet('hf://datasets/dharits3/ncaa-college-athlete-rosters-2025-26/data/ncaa_athlete_bio_2025-26.parquet') b
       USING (athlete_id)
GROUP BY 1 ORDER BY athletes DESC;
```

```python
import polars as pl
df = pl.read_parquet("hf://datasets/dharits3/ncaa-college-athlete-rosters-2025-26/data/ncaa_all_sports_rosters_2025-26_enriched.parquet")
```

Left joins keep every athlete on the roster. An athlete without a statistics row did
not play, was not matched, or is on a team whose statistics were not collected.
966 of the 9,279 teams in the ten sports (10.6% of their athletes) have no statistics row at
all. Leave those teams out before you read a missing row as an athlete who did not
play. A blank bio value was not captured.
As of v2.1.1 the bio columns live **only** in the sidecar — the roster file
stays lean and the sparse fields join in when you need them. The gender ×
division CSVs under `by_sport/<sport>/<gender>/` are row-slices of the same
21-column schema; anything you compute on them joins back the same way.

## Shape (v2.1.3)

| | |
|---|---|
| Roster records | **513,449** (Men 290,409 / Women 223,040), one for each athlete in each sport. There are about 422,800 different combinations of school, gender and name |
| Divisions | D1 185,637 · D2 124,624 · D3 203,188 |
| Origin | domestic 461,256 (89.8%) · international 40,780 (7.9%) · unknown 11,413 (2.2%) |
| Sports | 28 of the 30 NCAA championship and emerging sports (not rifle and women's flag football) |
| Schools | 1,086 |
| Columns | 21 roster + 7 bio-sidecar (27 distinct fields across two files, joined on `athlete_id`) + per-sport stats |
| Season stats | 10 sports · 205,689 rows · 72.1% of the athletes in those sports, 40.1% of all |
| Athletic year | 2025-26, or `unknown` (266 rows on 24 lists) |

## Schema & completeness

Two joinable files (v2.1.1 split). **Bold** = new in v2.1.x. Machine-readable
version: [`samples/data_dictionary.csv`](samples/data_dictionary.csv); per-sport
notes in each `by_sport/<sport>/CODEBOOK.md`.

**Roster file** (`data/ncaa_all_sports_rosters_2025-26_enriched`, 513,449 × 21,
in file order):

| Column | Meaning | Known |
|---|---|---:|
| `athlete_id` | Stable sport-prefixed surrogate key; joins to the `stats` files and the bio sidecar | 100% |
| **`first_name`** | First/given name as school-published | 99.5% |
| **`last_name`** | Last/family name as school-published | >99.9% |
| `sport` | Sport registry key — indoor/outdoor track share source rows, see below | 100% |
| `athletic_year` | `2025-26`, or `unknown` where the list's season is not confirmed. Filter on this column | 100% |
| `season` | Sport's season label (`2025`, `2026`, `2025-26`), or `unknown` as above | 100% |
| `division` | `D1`, `D2` or `D3` in 2025-26, from the NCAA's sponsor lists. In 11 sports the list on file is for 2026-27, and Saint Francis, Azusa Pacific and West Florida have another division there. Augustana (South Dakota) men's ice hockey is `D1`, although its list says D2 | 100% |
| `gender` | Team competition gender | 100% |
| `conference` | The school's main conference in 2025-26. The team can play in another league (see Known limitations) | 100% |
| `school` | Institution name | 100% |
| `position_raw` | Position / event / weight class as listed. 22,442 rows start with a height | 81.5% |
| `position_group` | Standardized position grouping. `UNK` where no position is listed, except in eight sports where such a row has the group of the whole sport, such as `Golfer` | 100% |
| `class_year_raw` | Class as listed (`Fr.`, `R-So.`, `Gr.`) | 99.1% |
| `class_standing` | Standardized Fr/So/Jr/Sr/Gr/UNK. A redshirt class counts as the class it names (R-So. is So; about 32,000 rows), and a fifth year is usually Gr | 100% |
| `hometown_raw` | Hometown as listed | 97.9% |
| `hometown_city` | Parsed city | 97.9% |
| `hometown_state` | USPS state/territory (incl. PR/VI/GU/AS/MP), parsed. On 6,477 rows the hometown text names no state (the page gives a city only), and it is taken from a gazetteer | 89.8% |
| `origin` | domestic / international / unknown — roster-listed, **not citizenship** | 100% |
| `high_school` | High school / prep / academy as listed | 92.6% |
| `high_school_is_academy` | Old text match, mostly for "Academy" and "Prep" in `high_school`. It does not measure private schooling | 99.8% |
| `source_url` | Roster page / API endpoint the row came from | 100% |

**Bio sidecar** (`data/ncaa_athlete_bio_2025-26`, 377,844 × 7 — only athletes
with ≥1 bio value; "Known" shown within-file / of all 513,449
rows):

| Column | Meaning | Known |
|---|---|---:|
| `athlete_id` | Join key (subset of the roster file's ids) | 100% / 73.6% |
| **`major`** | Academic major as listed on roster/bio page | 42.4% / 31.2% |
| **`previous_school`** | Previous school as listed (college, junior/club, or HS — source-labeled) | 26.7% / 19.7% |
| **`height_raw`** | Height as published (`6-2`, `5'11"`) | 85.4% / 62.9% |
| **`height_in`** | Parsed height, inches | 85.4% / 62.8% |
| **`weight_raw`** | Weight as published. In wrestling it is almost always the weight class | 41.2% / 30.3% |
| **`weight_lbs`** | Parsed weight, pounds | 41.1% / 30.3% |

> A blank means that the value was not captured. Often the school does not
> publish it, such as women's weights, or heights in running sports. The file cannot
> tell this apart from a page that the collection of August 2026 did not reach.
> 2,973 of the 19,595 teams have no bio value for any athlete. In the ten sports
> with statistics it is 670 teams, and 428 of them also have no statistics, which
> points to pages that were not reached.
> [`samples/sport_summary.csv`](samples/sport_summary.csv) has the shares by sport.

## Season statistics

`by_sport/<sport>/stats.parquet` (+ `.csv`) for 10 sports. Columns are
**sport-specific by design** (a baseball stat file has no reason to share a
schema with soccer's); every file joins to its sport's roster slice on
`athlete_id`. Every stats file also carries `first_name`/`last_name` so it
reads standalone — drop them when joining to a roster slice (see **Joining the
files**). 205,689 athletes have a stat row: 72.1% of those in the
ten sports, 40.1% of all.

| Sport | Stat rows | Sport | Stat rows |
|---|---:|---|---:|
| soccer | 42,759 | ice_hockey | 6,345 |
| football | 34,982 | field_hockey | 5,439 |
| baseball | 27,470 | water_polo | 1,619 |
| basketball | 27,359 | | |
| lacrosse | 24,789 | | |
| volleyball | 17,767 | | |
| softball | 17,160 | | |

These teams have no statistics row at all, because their statistics were not collected
or matched nobody: baseball 102 of 934, basketball 204 of 2,133, field hockey 29 of 280, football 78 of 660, ice hockey 32 of 281, lacrosse 82 of 878, soccer 192 of 1,826, softball 94 of 953, volleyball 123 of 1,223 and water polo 30 of 111.

## Before you count across sports

**`track_indoor` and `track_outdoor` share source rows by design.** Schools
publish one track & field roster; indoor is materialized from the shared scrape
and reconciled against indoor sponsor lists. Distinct `athlete_id`s
(`tfi_` / `tfo_`) for the same person-season. Never blindly dedupe across
sports; when counting unique athletes, decide explicitly how to treat
indoor/outdoor track.

The file has no ID for a person. To come close to a count of people, drop repeats of
`school`, `gender`, `first_name` and `last_name`. 99.8% of the athletes in indoor track
are also in outdoor track, and 81% of those in cross country are on a track list.

## Access: what ships and what never will

The public tier is everything in this repo: the roster file, the bio sidecar and
the season statistics of ten sports.
There is also a **research tier** (BISG race/ethnicity predictions,
home-community income/SES, Census-tract and mobility joins) that is
**research-only, is in no distributed file, and never will be**. Anyone can run such
a method on the released names and hometowns, because it only needs a surname and a
place. The use guidance in [DATASHEET.md](DATASHEET.md) asks users not to do this for
individuals.

No column holds photographs, biography text, contact details, birth dates, ages or
jersey numbers. A pattern check looks in every text column except `source_url` for
pronouns, social-media handles, e-mail addresses, phone numbers, links and dates. A few
dozen cells still have part of a biography, and about 270 have a club age group such
as U17.

Names are published because they are facts the schools themselves publish on
public roster pages; every row carries the link of its roster page. Per-record
removal is honored on request — see [OPT_OUT.md](OPT_OUT.md).

## Research by the author

| Output | What it covers | Dataset version | Links |
|---|---|---|---|
| *The Beautiful Game's Class Ceiling: Who Reaches College Soccer* (SocArXiv, 2026) | Hometown income, selective colleges and international players in NCAA soccer. | v2.0.5 (soccer slice) | [DOI](https://doi.org/10.31235/osf.io/9x4kg_v2) · [replication](https://osf.io/mu3wt/) |
| *Who Reaches the NBA Draft? Dual Concentration in College and High-School Pathways (2016–2026)* (SocArXiv, 2026) | Colleges and high schools of NBA draft picks, 2016 to 2026. | Separate panel of draft picks | [DOI](https://doi.org/10.31235/osf.io/exarh_v2) · [replication](https://osf.io/yud8x/) |
| **Starter notebook** (Kaggle) | Load, two-file stats join, coverage heatmap, heights, the weight-publication convention, pathways, manifest reproducibility check. | v2.1.0 | [notebook](https://www.kaggle.com/code/shahdha/ncaa-rosters-starter) |
| All-sports analysis (Kaggle notebook) | Headline findings: sport/division/gender structure, international shares, state production, class pyramid. | v2.1.0 | [notebook](https://www.kaggle.com/code/shahdha/ncaa-all-sports-analysis) |

## What's in this repo

```
├── data/
│   ├── ncaa_all_sports_rosters_2025-26_enriched.parquet   513,449 × 21 (identity + team + hometown)
│   ├── ncaa_all_sports_rosters_2025-26_enriched.csv       same data
│   ├── ncaa_athlete_bio_2025-26.parquet + .csv            bio sidecar: athlete_id + major/prev_school/ht/wt, 377,844 rows (athletes with ≥1 bio field)
│   └── CODEBOOK.md                                        full column dictionary (roster + bio sidecar + stats architecture)
├── by_sport/<sport>/
│   ├── all.parquet + all.csv           per-sport slice (same 21 cols; parquet = HF config)
│   ├── <gender>/all.csv, d1/d2/d3.csv  gender × division CSV slices
│   ├── stats.parquet + stats.csv       season stats (10 sports; join on athlete_id)
│   └── CODEBOOK.md
├── samples/                            sample · data dictionary · sport & school summaries · lists without a season in the link · changes by list · README
├── metadata.json · MANIFEST.json       build sidecars (row counts, sha256 per file)
├── DATASHEET.md · ETHICS_REVIEW.md · DISCLOSURE_RISK.md · LEGAL_NOTES.md · OPT_OUT.md · OFFICIAL_COMPARISON.md
├── LICENSE · CITATION.cff
└── RELEASE_NOTES.md                    changelog + removals ledger
```

## Release status

**Current: v2.1.3** (2026-12-24): errors corrected. 810 lists are replaced, and at least 482 of
them had the 2026-27 team. 806 wrong or repeated rows are gone. The season is `unknown` where
nothing shows that it is 2025-26. `origin` is corrected on 3,464 rows, and `division` for 16
teams. Personal details that did not belong in text columns are removed, and so are 38 listings
whose text suggests that they were not for student-athletes. The files now hold
513,449 rows, and the bio sidecar holds 377,844.

**v2.1.2** (2026-12-22): 67 rows removed because their text suggests the
listings were not for student-athletes. No other row changed.

**v2.1.1** (2026-08-14) — the **bio-sidecar split**, same day as v2.1.0.

- The six sparse bio columns (`major`, `previous_school`, `height_raw`,
  `height_in`, `weight_raw`, `weight_lbs`) moved out of the roster file into
  `data/ncaa_athlete_bio_2025-26.{parquet,csv}` (373,817 rows — athletes with
  ≥1 published bio field), joined on `athlete_id`. Same values, same ids; no
  data changed. The roster file is now 21 columns.

**v2.1.0** (2026-08-14) — the **named + enriched** release.

- Names public; 8 new columns; stats sidecars for 10 sports; consolidated file
  renamed to `data/ncaa_all_sports_rosters_2025-26_enriched.parquet`.
- **513,655 rows** (v2.0.5: 514,696). The −1,041 are junk rows inherited from
  v2.0.x source data: 845 dual-render duplicate rows (`_N`-suffixed
  `athlete_id`s from a platform that rendered rosters twice) and 196
  header-artifact rows (e.g. a `Ht.` column header scraped as a name).
- **Name repairs** (all inherited defects, each change logged): 1,562
  `"Last," / "First"` comma-swaps, 407 jersey-number-in-name fixes (recovering
  80 height/weight values from mashed strings), 2 trailing-comma strips, 1
  manual correction.
- Checks: about 3,000 values of some 330 athletes were compared with the schools' pages, and
  statistics with record books. This did not test whether every list shows the 2025-26 team.
  See [RELEASE_NOTES.md](RELEASE_NOTES.md).

Prior versions (condensed; full changelog in [RELEASE_NOTES.md](RELEASE_NOTES.md)):

| Version | Date | Change |
|---|---|---|
| v2.0.5 | 2026-08-06 | False-international origin fix (6,969 rows re-labeled domestic, gazetteer-resolved states) |
| v2.0.4 | 2026-07-18 | US-territory origin fix (150 rows → domestic with `AS`/`GU`/`VI`/`MP`/`PR`) |
| v2.0.3 | 2026-07-14 | Directory audit: −389 rows / −2 schools (one NAIA, one provisional NCAA member, see [RELEASE_NOTES.md](RELEASE_NOTES.md)); conference labels web-verified |
| v2.0.2 / v2.0.1 | 2026-07-14/13 | Conference-label normalization; Louisiana Christian (NAIA) removal (−308) |
| v2.0 | 2026-07-08 | Initial public release (19 de-identified columns) |

| | |
|---|---|
| **Dataset (HF, canonical)** | https://huggingface.co/datasets/dharits3/ncaa-college-athlete-rosters-2025-26 |
| **DOI** | [10.57967/hf/9512](https://doi.org/10.57967/hf/9512) (unchanged — same repo) |
| **Kaggle mirror** | https://www.kaggle.com/datasets/shahdha/ncaa-all-sports-rosters-2025-26 |
| **GitHub** | https://github.com/Dharit13/NCAA_2025-26-Season-Dataset ([releases](https://github.com/Dharit13/NCAA_2025-26-Season-Dataset/releases)), data and documents only |
| **License** | CC0 1.0 — citation requested; CC0 covers the compilation and grants **no NIL / publicity rights** |
| **Version** | **2.1.3** |

**Known intentional exceptions**

| Case | Behavior |
|---|---|
| **Independents** | `Independent` is right for schools without a conference, such as **Maranatha Baptist** and **Salem WV**. 84 teams at other schools have it too, such as **Notre Dame** football. It is not set on every team that plays without a conference. |
| **Beloit ice hockey** | Two different athletes with the same name share a base `athlete_id` hash (`_2`-suffixed second id) — a collision deliberately kept, not a duplicate. |

## Known limitations

- The season of 266 rows on 24 lists is `unknown`. Nothing shows that they
  are from 2025-26, and some probably have another year's team. [RELEASE_NOTES.md](RELEASE_NOTES.md)
  names them. Other lists keep their season on weaker evidence.
  [samples/lists_without_season.csv](samples/lists_without_season.csv) gives the evidence for each
  list whose link names no season.
- The season of 5,207 lists was tested against the schools' 2026-27 pages. They are in golf, tennis,
  women's basketball, women's cross country and track, and women's rugby. 6,175 lists in baseball, field
  hockey, football, lacrosse, soccer, softball, volleyball and water polo were compared with the players
  who have statistics for 2025-26. The label of the other 8,189 lists rests on the season in the link
  or on other evidence. A random sample suggests that no more than about 5% of them have another
  year's team. [RELEASE_NOTES.md](RELEASE_NOTES.md) describes the three tests.
- Rifle and women's flag football are not here, and in most of the other sports some teams are
  missing. [OFFICIAL_COMPARISON.md](OFFICIAL_COMPARISON.md) has the numbers for each sport.
- Most lists were collected in June and July 2026, and some pages had already lost players of the
  2025-26 team.
- 966 of the 9,279 teams in the ten sports with statistics have none (see
  [Season statistics](#season-statistics)).
  Some sites also load the numbers of goalkeepers and pitchers with a script, and the collection did
  not read them. Of the Division I teams with statistics, 218 of 501 in soccer, 38 of 75 in field hockey, 79 of 193 in lacrosse, 40 of 93 in ice hockey and 12 of 38 in water polo
  have no goalkeeper numbers, and 118 of 267 in baseball and 115 of 272 in softball have no pitching numbers.
- `conference` is the school's main conference, also where the team plays in another league.
  57 of the 63 Division I men's ice hockey teams do not play in the league that the label names, and
  the same is true of some teams in football, men's volleyball and water polo. 221 of the 19,595
  teams have another label than most teams of their school. Four teams have the label "Eastern College
  Athletic Conference (Men's Gymnastics)", and two of them do not play men's gymnastics.
- Roster pages sometimes list people who are not student-athletes. Listings whose text suggests this
  are removed, and others can remain. On 79 lists one to three people have no class, hometown or
  position here (111 rows), and most of them have nothing but a name. Some of them may not be
  athletes.
- `origin` is `unknown` on 11,413 rows. 10,771 have no hometown. On the other 642 the text names no
  clear place, such as a town without a state or the name of a school.
- On 22,442 rows `position_raw` starts with a height, most often in cross country, tennis and golf.
  On 689 of them the bio file has no `height_in`. Another 77% of all rows have other text there,
  usually the position.
- 30 lists are mostly a class higher or lower than the school's other lists of the year.
  `class_standing` is `UNK` on 9,166 rows. On 1,957 of them `class_year_raw` has a class, and on 2,813
  a graduation year. On 18,502 rows `class_year_raw` starts with a label from the page, `Cl.:`.
- 18 of the 47 ski lists come from a page for alpine or for Nordic skiing only and may have
  part of the team.
- Seven lists have men and women together, and every row has the label of the list: Women for rowing
  at Bates College, Lewis and Clark, Loyola Maryland and Skidmore and for indoor and outdoor track at
  Marshall, Men for tennis at Lehman.
- The share of athletes with a bio value is 74% in the whole file. It is below 50% at 142 of the
  1,086 schools and below 10% at 18. Some of these are large programs, such as
  Texas A&M (2%), Notre Dame (15%) and Auburn (19%).
- Some football pages give sacks and yards in one cell ("Sacks-YDS"). `sacks` can be empty for these
  teams.
- The collection of August 2026 found 83.3% to 83.5% of the athletes in
  cross country and track again. The others have no row in the bio sidecar.
- In ice hockey `minutes` counts minor penalties. The file has no time on ice. Most positive values of
  `plus_minus` are missing, so averages of it are too low.
- `track_indoor` / `track_outdoor` share source rows by design (see above).

## Provenance & quality

- Source: official school athletics-site rosters (Sidearm / Presto / WMT /
  school roster APIs / Wayback snapshots). Most were collected from 9 June to 8 July
  2026, after the seasons had ended. Most Division I basketball lists are from April 2026, and
  809 of the 810 lists replaced in v2.1.3 were read from 18 to 23 December 2026.
- The teams were compared with NCAA sponsor lists. These are for 2025-26 in 17 sports and for
  2026-27 in the other 11: basketball, beach volleyball, football, golf, lacrosse, rowing,
  soccer, tennis, indoor and outdoor track, and volleyball. Team coverage is only given for
  the 17.
- In August 2026 about 3,000 values of some 330 athletes were compared with the schools'
  pages: 22 to 29 athletes in each of the ten sports with statistics and 64 in the other
  18 together. The wrong values found were fixed. This did not test whether every list
  shows the 2025-26 team, and v2.1.2 had the 2026-27 team on at least 482 lists. v2.1.3
  replaced them.
- The author keeps the log of these checks and the collection code. They are not public.
- Raw and parsed fields ship together (`height_raw` + `height_in`,
  `weight_raw` + `weight_lbs`, `*_raw` + standardized) so parsing is auditable.
- Every text column except `source_url` is checked for pronouns, social-media handles, e-mail
  addresses, phone numbers, links and dates.

## Citation

> Shah, Dharit (2026). *NCAA All Sports Rosters 2025-26: An Individual-Level
> Dataset Across All Divisions* (Version 2.1.3) [Data set]. Hugging Face.
> https://doi.org/10.57967/hf/9512

Machine-readable: [`CITATION.cff`](CITATION.cff).

## Governance

- [DATASHEET.md](DATASHEET.md) — Datasheets for Datasets
- [ETHICS_REVIEW.md](ETHICS_REVIEW.md) — ethics self-review (no ethics board has reviewed the dataset)
- [DISCLOSURE_RISK.md](DISCLOSURE_RISK.md) — identifiability analysis, updated for the named release
- [LEGAL_NOTES.md](LEGAL_NOTES.md) — facts/CC0 rationale, scraping case law, FERPA/NIL notes
- [OPT_OUT.md](OPT_OUT.md) — per-record removal on request (dharits3@gmail.com,
  14-day target); removals ledger in [RELEASE_NOTES.md](RELEASE_NOTES.md)
