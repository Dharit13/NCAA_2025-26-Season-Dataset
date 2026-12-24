# NCAA All-Sports Rosters 2025-26 — Release Notes

## Removals ledger

| Version | Date | Rows removed | Started by |
|---|---|---:|---|
| v2.1.2 | 2026-12-22 | 67 | the maintainer |
| v2.1.3 | 2026-12-24 | 38 | the maintainer |

Later versions leave these rows out too. [OPT_OUT.md](OPT_OUT.md) says how to ask for a removal.

## v2.1.3 — 2026-12-24 (season and other errors corrected)

This version corrects errors found in v2.1.2. The columns are the same.

| | v2.1.2 | v2.1.3 |
|---|---:|---:|
| Roster rows | 513,588 | 513,449 |
| Men / Women | 290,478 / 223,110 | 290,409 / 223,040 |
| Division I / II / III | 185,056 / 124,647 / 203,885 | 185,637 / 124,624 / 203,188 |
| Teams | 19,603 | 19,595 |
| Schools | 1,087 | 1,086 |
| Bio sidecar rows | 373,800 | 377,844 |
| Season-stats rows | 205,132 | 205,689 |
| Sample rows | 9,997 | 9,950 |
| Rows with an unknown season | 0 | 266 |

### If you used v2.1.2

Please use this version and not an older copy. The versions before v2.1.3 will be taken down.
Personal details that did not belong in text columns are
removed, and so are listings whose text suggests that they were not for student-athletes.

A list is the roster of one team. [samples/changes_v2.1.3_by_list.csv](samples/changes_v2.1.3_by_list.csv) has one line
for each of the 3,646 lists that were replaced or corrected, with the kind of change and the number
of rows. The file has 139 rows fewer than v2.1.2.

810 lists are replaced: 254 golf, 246 tennis, 94 basketball and 216 in 24 other sports. 2,158
`athlete_id`s of v2.1.2 are gone and 2,019 are new. An athlete who is still on the same team under the
same name keeps the `athlete_id`. On the 642 lists read again or replaced from files, this athlete also
keeps the name, hometown and schools of v2.1.2 and has the class, position, height, weight and major of
the 2025-26 page. Where one of the two has no value, the other is used, except for the class.
On 22 lists whose page gives no class, or today's class, the 695 athletes who stay keep the class of
v2.1.2. On two others, women's soccer at Miami (FL) and women's tennis at Purdue, the page gives today's
class, and the 19 athletes who stay have none.
2,239 of these athletes are a class lower than in v2.1.2. 305 have the hometown of the page, because
the old one was empty or unclear. For another 126 the page gives a different hometown than the file.

### Season

On at least 482 lists, every version from v2.0 to v2.1.2 had the 2026-27 team: 225 golf,
168 tennis, 75 basketball and 14 other lists. A school's roster page moves on to the new team
every year, and most rosters were collected in June and July 2026. Some basketball pages had moved on by
16 April. The first golf and tennis runs also looked for "2026" in the page title. "2026-27" passed that test and "2025-26" did not. All 482
lists are replaced.

| Change | Lists | Rows |
|---|---:|---:|
| Read again from the school's 2025-26 page | 635 | 9,430 out, 9,620 in |
| Replaced by a 2025-26 list from the project's files | 7 | 79 out, 81 in |
| Replaced by a corrected list from another build | 168 | 2,262 out, 2,775 in |
| 2026-27 athletes removed from the track lists of American and Marquette | 8 | 52 out |
| Season marked `unknown` | 24 | 266 |

The 168 lists from another build, and six of the seven from the project's files, come from a second
collection of the project, read from the schools' pages on 18 to 22 December 2026. The seventh,
Millersville men's basketball, is from a file of 16 April. 116 of the 168 had the 2026-27 team. The other
52 were replaced because the new list comes from a page dated 2025-26, has fewer unknown hometowns, or is
at least three athletes longer or shorter.

`athletic_year` and `season` are `unknown` on 24 lists. `df[df.season != "unknown"]` leaves them out.

- For 10 lists no 2025-26 page was found on the school's site: men's and women's golf at Brown and Coppin
  St., men's tennis at LeMoyne-Owen, women's indoor and outdoor track at Minnesota Crookston,
  women's golf and stunt at Texas A&M Kingsville, and men's golf at Ursuline. On 8 of them, almost
  every athlete is on the page that the site now shows for 2026-27.
- For 11 basketball lists the project's files do not show the season: men at Boston College, McMurry,
  Nebraska Kearney, South Carolina and William Jewell, and women at LeMoyne-Owen, Miami (FL),
  Minnesota Crookston, Mississippi College, Nebraska Kearney and UW-Parkside.
- Three lists may show another year. Men's tennis at Millersville has the classes of 2026-27. Women's
  rugby at Lander is probably the 2024-25 team, although its link ends in `/roster/2025`. Women's beach
  volleyball at Nebraska, one of the 635 lists read again, may be the 2026-27 team, although its page
  is called 2026.

Another 2,403 lists, 22 of them replaced in this version, have a link that names no season. On 26 of
them this is true of only some athletes. All keep their label for one of these reasons:

- At least 90% of the athletes on the basketball team's 2025-26 page, or in its statistics, are on
  the list (864 lists).
- Most of the athletes who are also on the school's page for the next team are a class higher there
  (19: Georgia Tech softball, and the rest in basketball).
- The page showed 2025-26 when it was collected, or the athletes match another 2025-26 list of the
  team or the school (543).
- The list came from a roster feed whose season title was checked (393), or from an archive copy
  made between July 2025 and June 2026 (158).
- Three or more athletes are in the same class on the school's other lists whose link names 2025-26,
  and they are at least two thirds of the athletes who have a class on both (309).
- Two or more of its first-year athletes have 2025-26 statistics (85).
- The basketball list has the names of a file saved on 16 April 2026, and at least 11 athletes (32).
  This is the weakest of the reasons. A few of these lists, and a few of the 543 above, may still
  have the wrong team.

[samples/lists_without_season.csv](samples/lists_without_season.csv) gives the reason for each list. Some
lists that keep their label are in doubt:

- An archive copy can show an older team. The collection refused a copy whose title named the season
  before or after, but not one with an older season. That is how the 2023 team in women's cross country
  at Miles got in. The list is now removed (see "Rows").
- Eleven of the 158 lists from archive copies come whole from 28 July to 31 August 2025, when a site could
  still show the 2024-25 team. Two of them have the classes of the school's other lists. Nothing on file
  settles the other nine: football at Clemson and Marshall, women's soccer at Gonzaga, men's soccer at
  Old Dominion, men's and women's cross country and women's soccer at Illinois Springfield, and women's
  rugby and cross country at LIU. On eight more lists some of the athletes, 31 in all, come from a copy of
  July or August 2025.
- Three lists have the season in the link and do not fit the page that the school now shows for
  2026-27. On women's cross country at Tuskegee seven athletes are on both, and five of them are in the
  same class. On women's tennis at Post and at Salem (WV) four athletes can be compared, and three of them
  are two classes higher on the later page.
- On baseball at West Virginia ten of the 17 players with statistics are on the list. None of the six seniors
  and graduate students who do not pitch has any.

For the first two groups of lists in the table the statistics pages were not read again. Of the 250 new
athletes in basketball, softball, lacrosse and soccer there, 141 have their numbers from the August 2026
collection and 109 have none. The 168 lists from another build came with its statistics. On 63 of them, 62
in basketball and one in water polo, these were read from the schools' pages on 21 and 22 December 2026.

### How the seasons were tested

The first test uses the schools' 2026-27 pages, saved on 22 December 2026. The project has such a page for
5,958 of the 6,775 lists with a season in golf, tennis, women's basketball, women's cross country and track,
and women's rugby. The track lists are compared with the cross country page. 5,207 of the 5,958 lists have
three or more athletes to compare. On 5,180 of these most athletes are a class higher on the later page,
as they should be. Of the 14,459 first-year athletes on the later pages, 74 are on the list of the same
sport labelled 2025-26 here. In v2.1.2 it was 687. The track lists are not in this count: 54 first-year
athletes of the cross country pages are on an indoor track list and 55 on an outdoor one.

The second test uses statistics. On 13 August 2026 the project read the schools' statistics pages for 2025-26 in
baseball, field hockey, football, lacrosse, soccer, softball, volleyball and water polo. 6,175 lists have
six or more players to compare. A list from the season before or after lacks many of the players who have
statistics. On 6,114 lists at least 80% of them are there. 45 of the other 61 are short lists on which at
most five athletes have no statistics. The school's page had probably lost players. On 14 of the last 16
both first-year athletes and seniors have statistics, so the season fits. The other two are softball at Butler,
where the numbers of the seniors were probably not read, and baseball at West Virginia, which is in doubt
(see above).

The other 8,189 lists with a season are in neither test. Most of them are in track, men's cross country,
men's basketball and swimming. Their label rests on the season in the link or on the reasons above.

The third test is a random sample of 389 lists from all 28 sports, up to three for each sport, gender and
division. On 22 December 2026 programs read the schools' 2025-26 pages for 387 of them. In v2.1.2 four of
these 387 had the 2026-27 team: two in golf, one in tennis and one in stunt. All four are replaced, and none of
the 387 has another year's team now. For the other two lists no such page was found. The women's bowling
list at Florida A&M has the athletes whose profile pages say 2025-26. The women's cross country list at
Miles had the 2023 team and is removed.

The first two tests do not cover 229 of the lists in the sample. The one at Miles was the only wrong list
among them. So probably no more than about 5% of the lists that are in neither test have another
year's team (95% confidence, with each list weighted by the size of its group).

### Rows

| Change | Rows |
|---|---:|
| Nine lists removed: women's basketball at Alverno, Dallas Baptist, Hobart, Rosemont and SUNY Maritime, men's basketball at William Smith, women's rowing at Colby and Vassar, and women's cross country at Miles. Five were old seasons, two were copies of another team's list, one was a club team and one a men's crew | 158 |
| Table headings removed, such as "Ht." | 111 |
| Players from 2011-12 removed from Hofstra men's tennis | 13 |
| Women's names removed from Western Carolina's men's cross country and track lists | 101 |
| Second copies of an athlete removed from a team | 347 |
| Athletes listed again by last name only, removed from Howard men's and women's tennis and Pacific men's golf | 24 |
| Listings whose text suggests that they were not for student-athletes (see the ledger) | 38 |

With the 52 rows on the track lists above, 844 rows are removed. The replaced lists have 705 more rows
than before, so the file has 139 fewer. The 67 rows removed in v2.1.2 stay out.

### Columns

- `division` is D1 for 16 teams that were marked D2 or D3: 13 at Saint Francis, both basketball
  teams at Pacific, and Augustana (South Dakota) men's ice hockey. In 11 sports the NCAA's list on file is
  for 2026-27. There Saint Francis, Azusa Pacific and West Florida have their next division, and the file
  has the one of 2025-26.
- `gender` was `Men` for 12 women in fencing at Air Force, because one page has both teams. They now have a
  list of their own.
- At Clemson, 205 hometowns were in `high_school`. They are now in the hometown columns, and
  `origin` is set from them.
- `origin` now follows the hometown on every row. The scraper had marked US hometowns as
  `international` where it could not read the state, as in "Austin, Tex." and "Lindenhurst NY".
  1,787 such rows are now `domestic`, with city and state filled in. Another 1,536 rows were
  `international` although the text names no clear place, such as "Shaker" or a class year, and are
  now `unknown`. 141 other rows did not fit either, such as "Tbilisi, Georgia" as `domestic`.
  Earlier versions have these errors too. The counts are in the table below.
- At Carlow and Goucher the class column had the athlete's name, and the position column had other
  text from the page (173 rows on 22 lists). That text also gives position, class and height, and they
  are now in their own columns. On 14 other lists of these two schools the position was "Close", the
  text of a button (256 rows). Now 253 of these rows have the real position and three have none.
- `source_url` now opens the 2025-26 page for Old Dominion women's lacrosse, Purdue women's
  volleyball and 13 Penn State teams. The Penn State links opened a data feed.
- On 92 lists the school gives only last names, and they were in `first_name`. They are now in
  `last_name`, and `first_name` is empty (2,404 rows). On 17 rows of other lists first and last name
  had changed places.
- `season` is `2026` for men's volleyball and women's water polo, which play in spring. It was
  `2025` (4,483 rows in v2.1.2, 4,476 now).
- `school` is "New England" for all teams of the University of New England. 117 rows had the
  longer name, which counted as another school.
- `conference` had one league under two names, "Summit League" and "The Summit League". The second
  one is now on all its teams (1,736 rows changed).
- 661 rows of the statistics files had first and last name swapped, or a jersey number or a mark in the
  name. They now have the names of the roster file.
- On 24 lists `class_year_raw` had the athlete's hometown and high school (512 rows), which are in
  their own columns too. Now 47 of these rows have the class, 143 the graduation year and 322 nothing.
  `class_standing` is `UNK` on the rows without a class.
- On 938 rows the hometown, high school or position only repeated other columns. Most of these cells were
  hometowns such as "Fr." or "Fr. Biology". They are now empty. On 356 rows `previous_school` had the major or
  the hometown again, alone or before the school. That text is removed.
- On 960 rows a cell held only a placeholder such as `n/a` or `--`, a label such as `H.S.`, a word of the
  page or a staff title, or it had a label before the text, such as `Previous College:`. These words are
  removed. Web codes such as `&amp;` are decoded (35 rows). On 6 rows a mark such as "(Captain)" after
  the last name is removed.
- In men's basketball at Santa Clara and VCU every hometown was the text of a button, such as "Book an
  Event", and `origin` was `international` (31 rows). The hometown is now empty and `origin` is `unknown`,
  because the project has no other source for these hometowns.

| `origin` | v2.1.2 | v2.1.3 |
|---|---:|---:|
| `domestic` | 459,033 (89.4%) | 461,256 (89.8%) |
| `international` | 43,835 (8.5%) | 40,780 (7.9%) |
| `unknown` | 10,720 (2.1%) | 11,413 (2.2%) |

### Documents

These statements in the documents of earlier versions, and in the notes below, were wrong or unclear:

- The NCAA published its numbers for 2025-26 in October 2026, and `OFFICIAL_COMPARISON.md` now uses
  them. In the 28 sports of the dataset the NCAA counts 20,012 teams and 551,196 athletes. The dataset
  has 97.9% as many teams and 93.2% as many athletes. Earlier versions gave 91.6% of the athletes, based
  on the NCAA's numbers for 2024-25.
- The documents said that the dataset has every NCAA championship and emerging sport. Rifle and
  women's flag football are not in it.
- Earlier versions gave a team coverage of 96.9%. That number compared 57 of the 131 sport, gender
  and division groups with 2026-27 sponsor lists. In the 74 groups with a 2025-26 list, 6,323
  of the 6,578 teams listed have a roster here (96.1%). The other 57 are the groups of
  basketball, beach volleyball, football, golf, lacrosse, rowing, soccer, tennis, indoor and
  outdoor track, and volleyball.
- The documents said that every field was validated against the sponsor lists. Only the teams
  were compared with them.
- The documents took a blank for a field that the school does not publish. A blank means that the
  value was not captured. 2,973 teams have no bio value for any athlete, and some of their pages
  were probably not reached.
- The documents took a missing statistics row for an athlete who did not play. 966 of the 9,279 teams
  in the ten sports have no statistics row at all. The README has the numbers by sport, and the
  numbers for goalkeepers and pitchers.
- In ice hockey `minutes` counts minor penalties. The documents called it goalie minutes. They also did
  not say that most positive values of `plus_minus` are missing.
- In wrestling `weight_lbs` is almost always the weight class and not the body weight.
- `conference` is the school's main conference, also for a team that plays in another league. The
  notes on v2.0.3 say that Notre Dame ice hockey has a Big Ten label. The file has Atlantic Coast
  Conference there.
- The codebooks of the 28 sports described the files as they were before v2.1.1. They are now written
  from the files. They give the teams, the share of rows with a value and the meaning of each
  statistics column.
- The README and the datasheet said the rosters were collected in season. Most were collected
  from 9 June to 8 July 2026, after the seasons had ended. Most Division I basketball lists are
  from April 2026. Of the 810 replaced lists, 809 were read from 18 to 23 December 2026, four of them as
  archive copies made between November 2025 and February 2026. The other one, Millersville men's
  basketball, is from April. Bios and statistics are from 13 August 2026. On the replaced lists the bio
  fields came with the new list, and on 63 of them the statistics are from 21 and 22 December 2026.
- The notes on v2.1.0 below say that all 28 sports were signed off with about 25 athletes checked in
  each and no wrong value found. By its log the check compared about 3,000 values of some 330
  athletes, 22 to 29 in each of the ten sports with statistics and 64 in the other 18 together. The
  wrong values it found were fixed. It did not test whether every list shows the 2025-26 team, and it
  missed the 482 lists above.
- The documents said that the collection code is released. Neither the code nor the log of the checks
  is public.
- The documents said that a check for personal details had found nothing. It looked only for e-mail
  addresses and phone numbers, and it was not complete.
- The documents said that the withheld estimates of race and income cannot be reconstructed from the
  files. The estimates are in no file, but anyone can make such estimates from names and hometowns.
- The documents said that this research is exempt from review by an ethics board. No board has
  reviewed the dataset or decided that.
- The use guidance was called a condition of use. It is a request, because CC0 has no conditions.
- `LEGAL_NOTES.md` described *Meta v. Bright Data* as a ruling on the Computer Fraud and Abuse Act. It
  is about contract terms. It gave *hiQ v. LinkedIn* as a holding, and that ruling was on a preliminary
  injunction. The notes now also say that law outside the United States was not reviewed.
- The notes on v2.0.3 name six provisional members of the NCAA. The NCAA lists ten for 2025-26, and nine of
  them are in the file. A correction there has the names.
- Athletes with one name were called mononym athletes. On most of their lists the school gives only
  last names.
- The README said that the soccer paper used v2.0.4. It used v2.0.5.
- The names of six athletes are taken out of the documents, and the README and `index.html` no longer
  repeat results of the two papers.

## v2.1.2 — 2026-12-22 (67 rows removed)

This version removes 67 rows because their text suggests the listings were not for
student-athletes. The match was on text, and nobody checked each person. The maintainer
started the removal. The rows are gone from every data file and from the sample.
Their IDs are retired.

| | v2.1.1 | v2.1.2 |
|---|---:|---:|
| Roster rows | 513,655 | 513,588 |
| Bio sidecar rows | 373,817 | 373,800 |
| Sample rows | 10,000 | 9,997 |
| Season-stats rows | 205,132 | 205,132 |

No other row changed. The team and school counts are the same. Sixteen sports lost at least one row.
The ethics, disclosure and opt-out documents now say that such listings are removed when found.

**Removals ledger:** v2.1.2, 67 rows.

## v2.1.1 — 2026-08-14 (bio-sidecar split; same day as v2.1.0)

Structural change only — **no data values changed**. The six sparse bio
columns (`major`, `previous_school`, `height_raw`, `height_in`, `weight_raw`,
`weight_lbs`) moved out of the combined roster file into a compact sidecar:

- **Roster file** `data/ncaa_all_sports_rosters_2025-26_enriched.{parquet,csv}`
  — now **21 columns** (identity + team + hometown), 513,655 rows.
- **Bio sidecar** `data/ncaa_athlete_bio_2025-26.{parquet,csv}` — `athlete_id`
  + the six bio columns; **373,817 rows** (athletes with ≥1 published bio
  field; 72.8%). Within the sidecar the fields are much denser than they were
  in the wide file (height 85.5%, major 42.4%, weight 41.3%).
- Join on `athlete_id`; per-sport `by_sport/` slices carry the 21-column
  roster schema. Rationale: the bio fields are sparse by publication
  convention — splitting them keeps the roster file lean and makes the
  missingness structure explicit.

**Docs errata (2026-08-14, post-release):** the reconciliation notes atop the
28 `by_sport/*/CODEBOOK.md` files now state the post-split reality (21-column
slices; bio fields in the sidecar) — their sign-off bodies still describe the
pre-split 27-column layout. `OFFICIAL_COMPARISON.md` headline and per-sport
dataset counts refreshed to the shipped v2.1.1 files. No data files changed.

## v2.1.0 — 2026-08-14 (named + enriched)

*Some statements in this section were later found wrong; see "Documents" under v2.1.3.*

The dataset is now **named and enriched**. Schema change: **19 → 27 columns**
(column order locked; the 19 v2.0.x columns are unchanged and keep their
semantics; as of v2.1.1 the six bio columns live in the bio sidecar and the
roster file carries 21). New per-sport **season-stats sidecar files** for 10 sports. The
consolidated file path **changes** to
`data/ncaa_all_sports_rosters_2025-26_enriched.parquet` (+ `.csv`); per-sport
slices remain `by_sport/<sport>/all.parquet`.

| | v2.0.5 | v2.1.0 |
|---|---:|---:|
| Athletes | 514,696 | **513,655** |
| Schools | 1,087 | **1,087** |
| Sports | 28 | **28** |
| Columns | 19 | **27** |
| Names | withheld | **public** |
| Season-stats files | — | **10 sports · 205,132 rows** |

v2.1.0 splits: Men 290,510 / Women 223,145 · D1 185,086 / D2 124,660 /
D3 203,909 · origin domestic 459,068 / international 43,853 / unknown 10,734.

### What's new

- **Names public.** `first_name` / `last_name` ship on every row. Rationale:
  names are school-published facts on public roster pages — publishing them
  makes every record verifiable against its `source_url` and linkable, while
  adding nothing beyond what the cited page prints.
- **8 new columns:** `first_name`, `last_name`, `major`, `previous_school`,
  `height_raw`/`height_in`, `weight_raw`/`weight_lbs`. Raw + parsed pairs ship
  together so parsing is auditable.
- **Season-stats sidecars** — `by_sport/<sport>/stats.{parquet,csv}`, columns
  sport-specific **by design**, joined to rosters on `athlete_id`. 205,132
  athletes (39.9%) have a stat row. Per-sport rows: soccer 42,750 · football
  34,982 · baseball 27,470 · basketball 26,818 · lacrosse 24,789 · volleyball
  17,767 · softball 17,160 · ice_hockey 6,345 · field_hockey 5,439 ·
  water_polo 1,612.
- **Coverage of the new columns:** first_name 100%, last_name 99.5% (2,542
  mononym athletes carry no last name), height 62.2%, weight 30.0%,
  major 30.9%, previous_school 19.5% (high_school carries over at 92.5%).
  **Missingness is a publication convention** — schools choose what their
  rosters print (women's weight is ~0% in many sports by convention: softball
  0%, field hockey 0%; football publishes it at 89.3%). Columns are never
  dropped for low coverage.

### Row-count change: 514,696 → 513,655 (−1,041 junk rows)

All inherited from the v2.0.x source data, found during enrichment:

| Class | Rows | What it was |
|---|---:|---|
| Dual-render duplicates | 845 | One platform ("firehawk" template) rendered rosters twice; the second render produced duplicate rows with `_N`-suffixed `athlete_id`s |
| Header artifacts | 196 | Table headers scraped as athletes (e.g. a `Ht.` column header as a name) |

### Fixed-rows ledger

All defects inherited from v2.0.x source data; every change is logged.
Name repairs total **1,972 rows** (comma-swaps + jersey-number fixes +
trailing commas + 1 manual); the null-literal class repairs non-name fields.
(`metadata.json` reports `fix_jersey_number: 487` because it counts the 80
recovered height/weight values as separate ledger entries alongside the 407
name fixes.)

| Fix class | Rows |
|---|---:|
| `"Last," / "First"` comma-swaps rejoined in correct order | 1,562 |
| Jersey number mashed into the name field, removed | 407 |
| — of which height/weight recovered from mashed UCLA baseball strings | +80 values |
| Junk null-literal strings (`<NA>`, `nan`, `N/A`, `null`) replaced with real nulls (mostly `weight_raw` in acro & tumbling / STUNT) | 2,142 |
| Trailing-comma strips | 2 |
| Manual correction (WNE track) | 1 |

Additionally, 4 stats-sidecar rows whose `athlete_id` belonged to removed
duplicate rows were dropped from the sidecars (they have no roster row to
join to).

**One deliberate keep:** two athletes in Beloit men's ice hockey have one name. Their IDs
differ only in the ending `_2`. Both rows stay.

### Verification

All 28 sports individually signed off before release:

- **Internal battery** per sport (id uniqueness, parity, coverage, label
  integrity).
- **Adversarial live-page workflow** per sport: 9–11 agents re-checking ~25
  stratified athletes per sport against live roster pages — ~3,000 field checks
  total, **zero wrong-value findings** (the only misses were under-capture:
  fields the pipeline left blank, never fields it got wrong).
- **External record-book cross-checks** for the stats sports.

The per-sport verification log is maintained in the build repository (not
shipped with the dataset).

### Known limitations

- WMT-platform schools (Stanford, UCLA, Penn State): partial bio-column coverage.
- Some Sidearm goalkeeper/pitching stat lines are JS-only and missing from the
  stats sidecars.
- Presto's combined "Sacks-YDS" football stat column ships unsplit.
- Track-family enrichment rejoin 83.3–83.5% (bio columns blank for the
  unmatched remainder in cross country / indoor / outdoor track).
- Ice-hockey goalie minutes unreliable.
- `track_indoor` / `track_outdoor` share source rows by design — never blindly
  dedupe across sports.

### Removals (opt-out ledger)

Per-record removal is honored on request, without question: email
**dharits3@gmail.com** (see `OPT_OUT.md`), target turnaround **14 days**.
Removals are committed to the data files and recorded here, per version.

See the removals ledger at the top.

### Files in this release

300 files (301 including `MANIFEST.json` itself), ~586 MB (v2.1.1 split trimmed
the redundant bio columns out of every roster file). Full per-file row counts
and sha256 checksums: `MANIFEST.json`.

### Citation

Shah, Dharit (2026). *NCAA All Sports Rosters 2025-26: An Individual-Level
Dataset Across All Divisions* (Version 2.1.0) [Data set]. Hugging Face.
https://doi.org/10.57967/hf/9512

Top level:

| Path | Rows |
|---|---:|
| `data/ncaa_all_sports_rosters_2025-26_enriched.parquet` | 513,655 |
| `data/ncaa_all_sports_rosters_2025-26_enriched.csv` | 513,655 |
| `samples/ncaa_rosters_sample_10000.csv` | 10,000 |
| `samples/school_sport_summary.csv` | 19,603 |
| `samples/sport_summary.csv` | 28 |
| `samples/data_dictionary.csv` | 27 |
| `metadata.json` · `MANIFEST.json` · `LICENSE` · `CITATION.cff` · `README.md` · `RELEASE_NOTES.md` · governance docs | — |

`by_sport/<sport>/` — every sport ships `CODEBOOK.md`, `all.csv`,
`all.parquet`, and per-gender division slices (`<gender>/all.csv`, `d1.csv`,
`d2.csv`, `d3.csv`; a division file exists only where the division fields teams
— e.g. no men's gymnastics `d2.csv`). The 10 stats sports add `stats.csv` +
`stats.parquet`. Per-sport roster rows sum to the consolidated 513,655.

| Sport | Genders | Roster rows | Stats rows |
|---|---|---:|---:|
| acro_tumbling | W | 1,099 | — |
| baseball | M | 38,033 | 27,470 |
| basketball | M+W | 32,614 | 26,818 |
| beach_volleyball | W | 1,678 | — |
| bowling | W | 804 | — |
| cross_country | M+W | 28,178 | — |
| equestrian | W | 1,017 | — |
| fencing | M+W | 1,212 | — |
| field_hockey | W | 6,300 | 5,439 |
| football | M | 72,512 | 34,982 |
| golf | M+W | 13,447 | — |
| gymnastics | M+W | 2,031 | — |
| ice_hockey | M+W | 7,529 | 6,345 |
| lacrosse | M+W | 29,221 | 24,789 |
| rowing | W | 5,763 | — |
| rugby | W | 824 | — |
| skiing | M+W | 500 | — |
| soccer | M+W | 54,537 | 42,750 |
| softball | W | 20,661 | 17,160 |
| stunt | W | 1,046 | — |
| swimming | M+W | 20,808 | — |
| tennis | M+W | 14,019 | — |
| track_indoor | M+W | 60,816 | — |
| track_outdoor | M+W | 64,231 | — |
| triathlon | W | 321 | — |
| volleyball | M+W | 21,394 | 17,767 |
| water_polo | M+W | 2,333 | 1,612 |
| wrestling | M+W | 10,727 | — |
| **Total** | | **513,655** | **205,132** |

### Unchanged

- School set (1,087) and sport set (28).
- The 19 v2.0.x columns and their semantics.
- Governance posture: the research tier (BISG race, income/SES, tract, mobility
  joins) is research-only, in no distributed file, never will be, and is not
  reconstructable from released fields. PII audit clean.
- License CC0 1.0 (citation requested; no NIL/publicity grant).
- DOI **10.57967/hf/9512** (same HF repo — cite with version **2.1.0**).

---

## v2.0.5 — 2026-08-06 (city-only roster origin fix)

Data-quality fix on the public **19-column** tier. **No rows added or removed**
(514,696), **no schema change**.

| | v2.0.4 | v2.0.5 |
|---|---:|---:|
| Athletes | 514,696 | **514,696** |
| Schools | 1,087 | **1,087** |
| Domestic | 452,348 | **459,317** |
| International | 51,210 | **44,241** |
| Unknown | 11,138 | **11,138** |

### What changed

- **False-international fix (6,969 public-tier rows):** the same `classify_origin`
  flaw behind the v2.0.4 territory fix also mislabeled US athletes at schools whose
  rosters print hometowns **city-only** ("Columbus" with no state), island-style
  ("Honolulu, O'ahu"), or as a "City, St. / High School" mash. Concentrated at ~15
  schools (SUNY Cortland, the five Ohio Athletic Conference schools, UW-Oshkosh,
  UW-La Crosse, Olivet, Eastern Connecticut State, Cal State LA / Dominguez Hills,
  Hawaii, East Carolina, Coastal Carolina, UNC Greensboro, and a long tail). Rows now
  `origin=domestic` with `hometown_state` resolved via Census gazetteer match against
  the school's state (falls back to unique national match / major-city map; 51 rows
  are domestic with state left blank where the state is not determinable).
- **Method:** gazetteer-driven detection over all 51,210 international rows; per-rule
  dispositions with country-name and foreign-capital exclusions; a 26-row stratified
  sample was verified against live roster pages (25 confirmed US towns, 1 refuted —
  which reverted the whole "bare country name at schools that print domestic hometowns
  with states" class, e.g. "Mexico" at Dickinson = the country, not Mexico, PA).
  Genuinely international clusters (Simon Fraser (BC), the Lincoln Missouri Jamaica
  track pipeline, District of Columbia's Caribbean rosters, etc.) are untouched.
  Full audit trail: `patch_false_international_manifest.json` /
  `false_intl_dispositions.csv` in the build tree.
- **`by_sport/`** slices and per-sport release CSVs patched from the same dispositions.

### Unchanged

- Row count, schema, de-identification posture.
- DOI **10.57967/hf/9512** (cite with version **2.0.5**).

---

## v2.0.4 — 2026-07-18 (territory origin + docs)

Data-quality fix on the public **19-column** tier. **No rows added or removed**
(514,696), **no schema change**.

| | v2.0.3 | v2.0.4 |
|---|---:|---:|
| Athletes | 514,696 | **514,696** |
| Schools | 1,087 | **1,087** |
| Domestic | 452,198 | **452,348** |
| International | 51,360 | **51,210** |

### What changed

- **US territory origin/state:** athletes whose `hometown_raw` clearly indicates
  American Samoa, Guam, U.S. Virgin Islands, Northern Mariana Islands, or Puerto Rico
  but shipped as `origin=international` with empty `hometown_state` are now
  `origin=domestic` with the matching USPS territory code (`AS`/`GU`/`VI`/`MP`/`PR`).
  **150** public-tier rows corrected. British Virgin Islands (incl. Tortola / Road Town /
  Anegada / Virgin Gorda) stay `international`.
- **`by_sport/`** convenience slices rebuilt from the corrected master.
- **CODEBOOK:** `conference` documentation updated to reflect full population (removed
  stale "~68% / weakest field" language left over from pre-v2.0.3 builds). Version header
  bumped to 2.0.4.

### Unchanged

- De-identification posture (no names).
- Public column set and semantics (territory codes were already in the USPS set; Puerto
  Rico was already mostly correct).
- DOI **10.57967/hf/9512** (cite with version **2.0.4**).

---

## v2.0.3 — 2026-07-14 (audit correction; data tip 2026-07-17)

*Some statements in this section were later found wrong; see "Documents" under v2.1.3.*

Comprehensive dataset + join audit on the public **19-column** tier. Schools
cross-checked against the official NCAA directory and web-verified for the 2025-26
season. **Schema unchanged.**

| | v2.0.2 | v2.0.3 |
|---|---:|---:|
| Athletes | 515,085 | **514,696** |
| Schools | 1,089 | **1,087** |
| Public columns | 19 | 19 |

### Why −389 athletes / −2 schools

Removed out-of-scope institutions that were **not NCAA members competing under NCAA
sponsorship in 2025-26**:

| School | Reason | Rows |
|---|---|---:|
| Shawnee State | Competing as NAIA that year | 172 |
| Johnson & Wales University Charlotte | NCAA exploratory / USCAA | 217 |

**Kept** six NCAA provisional members (Jamestown, Roosevelt, Point Park, Carlow, Regent,
Middle Georgia State). Johnson & Wales **Providence** remains (NCAA).

*Correction, December 2026: the [NCAA's list of 26 September 2025](https://ncaaorg.s3.amazonaws.com/research/sportpart/2025-26RES_NCAAMembershipBreakdown.pdf)
has ten provisional members. Nine are in this file: the six above, Menlo, the University of California, Merced,
and Penn State Brandywine. The tenth is Johnson & Wales University Charlotte, whose 217 rows were removed
in v2.0.3. It is provisional in its first year, like Regent, which was kept, so the removal was not
consistent. The rows are not in this version either.*

### What else changed

- **Conference labels** web-verified for 2025-26, including Notre Dame (per-sport
  ACC / Big Ten hockey / Independent football), SUNY Brockport → Empire 8, SUNY Canton →
  SUNYAC, Upper Iowa → GLVC, Penn College → United East, Vermont State Lyndon → North
  Atlantic, Salve Regina → NEWMAC, Norwich → GNAC, Utica → Empire 8, Marywood → Atlantic
  East.
- **High-school recovery** on public `high_school` (source-page restores where blank);
  analysis-tier `hs_category` patches applied in the private research build (not shipped
  here).
- Prior v2.0.2 conference spelling normalizations retained.
- **`by_sport/`** convenience slices rebuilt from the corrected master (203 CSVs;
  gender×division leaves sum to 514,696).
- Conference is **fully populated** (Shawnee State's intentional blank rows are gone with
  the school).

### Unchanged

- De-identification posture (no names).
- Public column set and semantics.
- DOI **10.57967/hf/9512** (cite with version **2.0.3**).

---

## v2.0.2 — 2026-07-14 (conference label normalization)

Cosmetic conference-label normalization on the public **19-column** tier. **No rows added
or removed** (515,085), **no schema change**, **no other field changed** — only six
conference spellings from different source feeds were normalized to their canonical
official names:

| Was | Now | Rows |
|---|---|---:|
| `Old Dominion Athletic Conf.` | `Old Dominion Athletic Conference` | 6,112 |
| `Southern California Intercollegiate Athletic Conf.` | `Southern California Intercollegiate Athletic Conference` | 4,893 |
| `Southern Intercol. Ath. Conf.` | `Southern Intercollegiate Athletic Conference` | 4,083 |
| `Atlantic 10 conference` | `Atlantic 10 Conference` | 597 |
| `Sunbelt Conference` | `Sun Belt Conference` | 416 |
| `New England Wrestling Assn` | `New England Wrestling Association` | 28 |

`Southern Conference` (D1) and `Southern Athletic Association` (D3) are **left distinct** —
they are genuinely different leagues. DOI **10.57967/hf/9512** (cite with version **2.0.2**).

## v2.0.1 — 2026-07-13 (label correction)

*Some statements in this section were later found wrong; see "Documents" under v2.1.3.*

Conference/division label corrections on the public **19-column** tier after a full
**2025-26** re-verify. **Schema unchanged.**

| | v2.0 | v2.0.1 |
|---|---:|---:|
| Athletes | 515,393 | **515,085** |
| Schools | 1,089 | 1,089 |
| Public columns | 19 | 19 |

### Why −308 athletes

**Louisiana Christian University** (NAIA) roster rows had been mixed into the Louisiana /
UL Lafayette scrape path via `lcwildcats.net`. Those **308** rows are removed. No other
schools were dropped for this release.

### What else changed

- **Conference labels** corrected for 2025-26 vintage: stale realignment names and
  core-collision / join errors filled or fixed. Conference is now populated for
  **≈99.97%** of rows (empty only where intentional — see below).
- **Division labels** corrected where mislabeled; public `division` is the authoritative
  D1/D2/D3 field.
- **`by_sport/`** convenience slices rebuilt from the corrected master (203 CSVs;
  gender×division leaves still sum to the full master).

### Known intentional exceptions (not bugs)

| Case | Notes |
|---|---|
| **Shawnee State** | Empty `conference` (172 rows). NCAA D2 member competing as NAIA in 2025-26 — no NCAA conference affiliation that year. *(Removed entirely in v2.0.3.)* |
| **Independents** | `Independent` is correct for full independents including **Notre Dame**, **Maranatha Baptist**, and **Salem WV**, and for athletes on sport-specific independent schedules. |

### Unchanged

- De-identification posture (no names).
- Public column set and semantics.
- DOI **10.57967/hf/9512** (cite with version **2.0.1**).

---

## v2.0 — 2026-07-08

*Some statements in this section were later found wrong; see "Documents" under v2.1.3.*

Individual-level roster data for **all 28 NCAA championship/emerging sports**, all three
divisions (D1/D2/D3), both genders, athletic year **2025-26** — the first year under the
House v. NCAA settlement (roster limits, revenue sharing, NIL).

- **515,393 athletes** across **1,089 schools** (~91.8% of officially reported NCAA
  participations; 96.9% of sponsor-list teams; 98.5% of D1).
- **De-identified** (no names, no contact info). Every field is an institution-published
  roster fact from official college athletics sites, validated against NCAA sponsor lists.
- **Public tier:** 19 columns. **Analysis tier:** 54 columns (adds Census town income,
  high-school public/private/religious classification, College Scorecard / mobility joins) —
  research-only; not distributed in this GitHub tree.

### Canonical record & DOI

- DOI: **10.57967/hf/9512** — https://doi.org/10.57967/hf/9512
- Hugging Face (record of origin): https://huggingface.co/datasets/dharits3/ncaa-college-athlete-rosters-2025-26
- Kaggle (mirror): https://www.kaggle.com/datasets/shahdha/ncaa-all-sports-rosters-2025-26

### What's in v2.0

- High-school public/private/religious classification (NCES CCD + PSS; fuzzy (name, state)
  match, threshold ≥85, ~98% precision; resolved 394,447 / 76.5%).
- Census-validated town income & population (ACS 2022; r=0.97 with the original field;
  correctly re-scaled small-town population).

### License

CC0-1.0 (public domain). Roster facts are not copyrightable (Feist v. Rural). Please do not
attempt re-identification. Per-record removal honored on request: dharits3@gmail.com.

### Citation

Shah, Dharit (2026). *NCAA All Sports Rosters 2025-26: An Individual-Level Dataset Across All
Divisions* (Version 2.0) [Data set]. Hugging Face. https://doi.org/10.57967/hf/9512
