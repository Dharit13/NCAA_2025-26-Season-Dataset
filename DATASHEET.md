# Datasheet — NCAA All Sports Rosters 2025-26 (v2.1.3)

A datasheet (after Gebru et al., *Datasheets for Datasets*) for the cross-sport master
release: individual-level rosters for **28 NCAA sports** (all but rifle and women's flag
football), all three divisions, both genders, one athletic year (2025-26). Companion documents in this
release: [data/CODEBOOK.md](data/CODEBOOK.md), [by_sport/README.md](by_sport/README.md),
[OFFICIAL_COMPARISON.md](OFFICIAL_COMPARISON.md), [LICENSE](LICENSE),
[metadata.json](metadata.json), [MANIFEST.json](MANIFEST.json). The governance
documents (ethics review, disclosure-risk analysis, legal notes, opt-out process) were
rewritten for v2.1.0, updated since, and are part of this release.

All counts below are from **v2.1.3** (2026-12-24; `metadata.json`), which is the build of 2026-08-14 with
the removals and corrections in [RELEASE_NOTES.md](RELEASE_NOTES.md).

**What changed in v2.1.0.** The dataset is now **named**: `first_name` and `last_name`
are public columns. Six enrichment columns were added (`major`, `previous_school`,
`height_raw`/`height_in`, `weight_raw`/`weight_lbs`), and **10 sports gained per-sport
season-stats sidecar files** joined on `athlete_id`. Row count moved 514,696 → **513,655**
(−1,041 junk rows removed; see §4). The public schema is **27 columns** (the 19
v2.0.5 public columns + 8 new), shipped as of v2.1.1 in two joinable files: a
**21-column roster file** (identity + team + hometown) and the **bio sidecar**
`data/ncaa_athlete_bio_2025-26` carrying the six sparse bio columns for the
377,844 athletes who have a value in one of them.

---

## 1. Motivation

**For what purpose was the dataset created?** No public individual-level dataset covers
NCAA athletes across every sport and division with **origin** information (hometown, high
school). Existing data are scattered, Division-I-biased, and name-centric. This dataset was
built to enable research on the **geography and socioeconomics of access to college
athletics** — talent pipelines, recruiting reach, prep-school channels, divisional
stratification — for the whole NCAA in one year. The NCAA published its totals
for 2025-26 in October 2026. They have no individual records.

**Why is v2.1.0 a named release?** Two reasons. (1) Names are
**school-published facts**: they appear on the same public, logged-out roster pages as
the other facts about the athlete, published by the athlete's own institution in a directory-like form.
The v2.0.x de-identified posture withheld names while shipping quasi-identifiers
(school + sport + position + class + hometown + high school) that already resolved most
rows to a unique athlete on the public source page pointed to by `source_url` — a
protection that was largely formal. (2) Names enable **external linkage** — to transfer
portals, professional drafts, record books, later seasons, and other public sports data —
which is where much of the research value of an athlete-level census lies. No
estimate of race, income or anything similar is distributed (§2, §6). The use guidance asks users
not to evaluate or rank individuals and not to use their identities commercially (§5). It cannot
be enforced under CC0. Every listed athlete can have their rows removed (§7).

**Who created the dataset and on behalf of which entity?** Dharit Shah
(dharits3@gmail.com), independent researcher. No institution, no team.

**Who funded the creation of the dataset?** No funding. Personal project; compute and
scraping ran on personal hardware.

**Any other comments?** The unit of release is the athletic year 2025-26. For 266 rows
on 24 lists the season is not confirmed, and `athletic_year` and `season` are `unknown`.
Some of those lists probably have another year's team.

---

## 2. Composition

**What do the instances represent?** One row = one athlete on one sport's 2025-26 roster,
as published on the athlete's own school's official athletics website. An athlete on two
sports' rosters (e.g. cross country + track) appears once per sport, with per-sport
`athlete_id`s — the same convention the NCAA uses in its participation reports.

**How many instances are there in total?** **513,449 rows** (Men 290,409 / Women 223,040)
across **1,086 schools** and 28 sports; D1 185,637 / D2 124,624 / D3 203,188. Origin:
domestic 461,256 / international 40,780 / unknown 11,413. Per-sport row counts are in
`metadata.json` and the coverage table below. One deliberate redundancy: **`track_indoor`
and `track_outdoor` share source rows** — schools publish one track & field roster; the
indoor sport is materialized from the shared scrape and independently reconciled against
the indoor sponsor lists (distinct `tfi_`/`tfo_` ids). Never dedupe across sports blindly.

**Does the dataset contain all possible instances or is it a sample?** It attempts the
census of published rosters. Coverage against the NCAA's own participation figures is
decomposed, not hand-waved, in [OFFICIAL_COMPARISON.md](OFFICIAL_COMPARISON.md): the gap
is missing teams, published-roster vs reported-squad-size (compliance
counts include walk-ons and mid-season cuts never published on the website), and pages
that had lost players by the summer of 2026.
Selection skews: missing teams concentrate in small non-D1 programs; unpublished squad
members (disproportionately walk-ons) are absent by construction.

**What data does each instance consist of?** **27 columns** across the roster
file + bio sidecar (v2.1.1 split; join on `athlete_id`): the 19 v2.0.5 public
columns (`athlete_id`, `sport`, `athletic_year`, `season`, `division`, `gender`,
`conference`, `school`, `position_raw`, `position_group`, `class_year_raw`,
`class_standing`, `hometown_raw`, `hometown_city`, `hometown_state`, `origin`,
`high_school`, `high_school_is_academy`, `source_url`) plus 8 new: `first_name`,
`last_name`, `major`, `previous_school`, `height_raw`, `height_in`, `weight_raw`,
`weight_lbs`. In the roster file `first_name` and `last_name`
follow `athlete_id` (see [samples/data_dictionary.csv](samples/data_dictionary.csv)
for the exact order); raw + parsed pairs ship together by policy
(`height_raw`/`height_in`, `weight_raw`/`weight_lbs`). Full semantics in
[data/CODEBOOK.md](data/CODEBOOK.md).

**Stats sidecars (new in v2.1.0).** 10 sports additionally ship a per-sport season-stats
file `by_sport/<sport>/stats.{parquet,csv}` with **sport-specific columns by design** —
stat vocabularies differ per sport and are never merged into one wide file. Sidecars join
to the main file on `athlete_id`. **205,689 athletes have a stat row: 72.1% of those in the ten sports,
40.1% of all.** See
[by_sport/README.md](by_sport/README.md) and each sport's `by_sport/<sport>/CODEBOOK.md`.

**Per-sport coverage** (share of rows non-null; from
[samples/sport_summary.csv](samples/sport_summary.csv)):

| Sport | Athletes | height % | weight % | major % | prev. school % | Stats rows |
|---|---:|---:|---:|---:|---:|---:|
| acro_tumbling | 1,098 | 55.5 | 0.0 | 33.2 | 10.2 | — |
| baseball | 38,029 | 91.8 | 78.5 | 32.7 | 34.5 | 27,470 |
| basketball | 32,861 | 90.0 | 37.1 | 30.9 | 31.1 | 27,359 |
| beach_volleyball | 1,680 | 83.6 | 0.0 | 27.2 | 32.2 | — |
| bowling | 792 | 40.4 | 0.0 | 34.8 | 15.3 | — |
| cross_country | 28,146 | 30.2 | 5.5 | 31.0 | 13.3 | — |
| equestrian | 1,017 | 26.3 | 0.0 | 36.5 | 14.6 | — |
| fencing | 1,209 | 42.7 | 9.2 | 28.6 | 0.4 | — |
| field_hockey | 6,275 | 80.1 | 0.0 | 44.9 | 11.7 | 5,439 |
| football | 72,477 | 90.5 | 89.5 | 25.7 | 23.4 | 34,982 |
| golf | 13,585 | 40.6 | 9.2 | 30.3 | 19.8 | — |
| gymnastics | 2,032 | 58.0 | 1.6 | 24.1 | 18.9 | — |
| ice_hockey | 7,524 | 87.6 | 45.2 | 14.7 | 35.8 | 6,345 |
| lacrosse | 29,167 | 87.3 | 41.6 | 40.1 | 13.7 | 24,789 |
| rowing | 5,671 | 44.6 | 0.7 | 26.7 | 4.9 | — |
| rugby | 823 | 57.5 | 0.0 | 17.6 | 4.5 | — |
| skiing | 499 | 23.0 | 4.6 | 27.7 | 14.6 | — |
| soccer | 54,427 | 85.3 | 27.5 | 36.9 | 24.8 | 42,759 |
| softball | 20,650 | 82.3 | 0.0 | 35.1 | 23.0 | 17,160 |
| stunt | 1,026 | 34.4 | 0.0 | 25.2 | 25.9 | — |
| swimming | 20,783 | 34.0 | 5.0 | 30.7 | 9.6 | — |
| tennis | 14,114 | 53.3 | 8.8 | 33.8 | 17.7 | — |
| track_indoor | 60,716 | 24.3 | 4.7 | 27.5 | 11.9 | — |
| track_outdoor | 64,128 | 25.1 | 5.0 | 28.3 | 12.6 | — |
| triathlon | 315 | 39.0 | 0.0 | 30.2 | 7.6 | — |
| volleyball | 21,341 | 90.7 | 4.4 | 37.4 | 22.6 | 17,767 |
| water_polo | 2,338 | 73.1 | 22.9 | 41.1 | 17.2 | 1,619 |
| wrestling | 10,726 | 33.5 | 49.6 | 33.6 | 15.1 | — |

Overall: `first_name` 99.5%, `last_name` >99.9% (some schools publish one name only),
`height_in` 62.8%, `weight_lbs` 30.3%, `major` 31.2%,
`previous_school` 19.7%, `high_school` 92.6%.

**Is there a label or target associated with each instance?** No. This is an
observational roster dataset, not a prediction task.

**Is any information missing from individual instances?** Yes, where the page does not
give it or the collection did not reach the page (§2a). Missing values are empty strings in CSV, typed nulls in
Parquet.

**Are relationships between individual instances made explicit?** `athlete_id` joins each
row to its sport's stats sidecar. There is no ID for a person. An
athlete has one ID in each sport. The IDs of the indoor and the outdoor track row of one athlete are
the same after the prefix. Users can link the other sports by name, within the use guidance in §5.

**Are there recommended data splits?** No task splits. Natural analysis strata (`sport`,
`division`, `gender`) are explicit columns; `by_sport/` carries per-gender and
per-division CSV splits.

**Are there any errors, sources of noise, or redundancies?** Yes: (1) the track
indoor/outdoor shared-row design above; (2) roster-page noise — schools vary in position
vocabularies, hometown formatting, and class notation; raw fields are preserved alongside
standardized ones; (3) `previous_school` is source-labeled and heterogeneous (college /
junior or club team / high school, depending on the school — see the codebook); (4) two
athletes in Beloit men's ice hockey share a name, and the ID of the second one ends in `_2`; (5) the
[known limitations](README.md#known-limitations) in the README, such as 966 teams without any statistics
row.

**Is the dataset self-contained, or does it link to external resources?** Self-contained.
`source_url` points to the originating roster page (live, Wayback snapshot, or school
roster API) for provenance; those pages may change or disappear, which does not affect
the data.

**Does the dataset contain data that might be considered confidential?** No. The facts about
the athletes were published by their institutions on public athletics websites that need no login.

**Does the dataset contain data that might be offensive, insulting, threatening, or
otherwise cause anxiety?** No.

**Does the dataset identify any subpopulations?** By `gender` (the team's competition
gender, as published) and `origin` (domestic/international, derived from the published
hometown). Age is not present; `class_standing` is academic, not demographic.

**Is it possible to identify individuals from the dataset?** **Yes — directly. v2.1.0 is
a named release.** `first_name`/`last_name` are public columns, as published by each
athlete's institution. This replaces the v2.0.x de-identified posture, whose
quasi-identifiers already resolved most rows to a unique athlete on the public source
roster (see §1 for the rationale). What the dataset adds is aggregation and linkability,
not new facts about any individual. The opt-out in §7 is the control for this, and the use guidance
in §5 is a request.

**Does the dataset contain data that might be considered sensitive in any way?** **Not in
the distributed files.** No race/ethnicity, religion, health, financial, biometric, or
contact data. Locked governance policy: **BISG race/ethnicity predictions, income/SES,
Census-tract, and mobility-report-card joins are research-only and appear in no
distributed file.** Published race/ethnicity results are aggregates with N<10
suppression. Every text column except `source_url` is checked for pronouns, social-media handles,
e-mail addresses, phone numbers, links and dates. v2.1.3 removes
details that earlier checks had missed.

---

## 2a. What a missing value means

A blank means that the value was not captured. Often the school does not publish it. The clearest
case is women's weight. Of the 223,040 women 653 have one, 609 of them in wrestling, and
nobody in softball, field hockey or women's volleyball does. Football has a weight on 89.5% of rows.
Wrestling has a weight on 49.6% and a height on 33.5%, because the pages give the weight class.
Football, baseball, basketball and ice hockey have a height on 88% to 92% of rows, and swimming, cross
country and track on 24% to 34%.

The file cannot tell an unpublished value from a page that the collection of August 2026 did not
reach. 2,973 of the 19,595 teams have no bio value for any athlete. In the ten sports with
statistics it is 670 teams, and 428 of them also have no statistics, which points to pages that were
not reached.

No column is dropped because few rows have a value.
[samples/sport_summary.csv](samples/sport_summary.csv) has the shares by sport. A difference between
sports or genders in these shares says little about the athletes. Missing values are not random. They
depend on sport, gender, division and website platform.

---

## 3. Collection process

**How was the data associated with each instance acquired?** Scraped from each school's
official athletics website — directly observable, institution-published data. The
athletes themselves reported nothing. v2.1.0 layers a **re-scrape of
school-published roster, bio, and stats pages (13 August 2026)** on top of the v2.0
roster scrape: the v2.0 row universe was retained (minus the junk rows of §4) and each
sport's rosters were re-visited to capture names, bio fields (height, weight, major,
previous school), and season statistics. Sources were server-rendered CMS pages
(predominantly Sidearm Sports and PrestoSports), school roster APIs, and Wayback
Machine snapshots. Every row carries its `source_url`.

**What mechanisms or procedures were used to collect the data, and how were they
validated?** The collection found the athletics website of each school, read the
roster pages, and checked the season, the school and the gender of each page. The teams were
compared with the NCAA's sponsor lists for each sport. The season test did not always work. For golf
and tennis it accepted pages titled "2026-27", and some basketball pages had already moved on to the
next team. v2.1.3 corrects this ([RELEASE_NOTES.md](RELEASE_NOTES.md)). The names, bio fields and
statistics of v2.1.0 were checked in August 2026 in three ways:

1. **Internal battery** — structural, range, and cross-field checks (id uniqueness and
   join integrity, height/weight plausibility ranges, raw↔parsed agreement, per-sport
   stat-column constraints).
2. **Comparison with the live pages** — about 3,000 values of some 330 athletes, 22 to 29 in
   each of the ten sports with statistics and 64 in the other 18 together. The wrong values
   found were fixed.
3. **External record-book cross-checks** — for each stats sport, 4 to 8 athletes checked
   against independent sources (e.g. collegehockeyinc.com, NCAA record books).

These checks did not test whether every list shows the 2025-26 team. v2.1.3 replaced at least
482 lists that had the 2026-27 team. The author keeps the log of the checks. It is not public.
The roster universe itself was benchmarked against the NCAA's published participation
report ([OFFICIAL_COMPARISON.md](OFFICIAL_COMPARISON.md)).

**If the dataset is a sample, what was the sampling strategy?** Not a sample by design —
attempted census of the official sponsor lists, which are for 2025-26 in 17 sports and for
2026-27 in 11 ([OFFICIAL_COMPARISON.md](OFFICIAL_COMPARISON.md)). Non-capture is availability-driven, not
sampled.

**Who was involved in the data collection process and how were they compensated?** The
author alone, unpaid, using LLM-assisted tooling (Claude Code) to write and run the
pipeline.

**Over what timeframe was the data collected?** Most rosters: 9 June to 8 July 2026,
after the seasons had ended. Most Division I basketball lists are from April 2026. Of the 810 lists
replaced in v2.1.3, 809 were read from 18 to 23 December 2026, four of them as archive copies made
between November 2025 and February 2026. The other one, Millersville men's basketball, is from April
2026. Bios and statistics: 13 August 2026. On the replaced lists the bio fields came with the new
list. The statistics of 63 of them were read again on 21 and 22 December 2026, and the others have
those of August. The data are point-in-time roster snapshots plus
season-final statistics, not season-cumulative compliance counts.

**Were any ethical review processes conducted?** Only a self-review. The author is an
independent researcher, and no ethics board has reviewed the dataset or decided whether it is
exempt from review. The self-review used Zimmer's (2010) four concerns
(consent, expectations of privacy, anonymization, competence of the ethics review). It was conducted for v2.0 and revisited
for the named release; it shapes the governance policy in §2 and §6 and the opt-out in
§7.

**Did you collect the data from the individuals directly, or obtain it via third
parties?** Via third parties: the athletes' own institutions, which publish rosters on
their official public websites. The pages need no login. The Ninth Circuit found that the
Computer Fraud and Abuse Act probably does not reach such access (*hiQ v. LinkedIn*, 2022, on a
preliminary injunction). A district court found that logged-out scraping did not breach Meta's terms
(*Meta v. Bright Data*, N.D. Cal. 2024, a contract case). See [LEGAL_NOTES.md](LEGAL_NOTES.md) §3.

**Were the individuals notified about the data collection?** No. The athletes were not
notified. The data are facts their institutions had already published about them in a
directory-like form.

**Did the individuals consent to the collection and use of their data?** No consent was
sought or obtained. Athletes typically consent to their school's publicity practices,
not to third-party aggregation. This is stated plainly rather than excused; the
compensating controls are that no estimate of race or income is distributed (§2), the use guidance
of §5, and the standing removal process of §7.

**If consent was obtained, was a mechanism provided to revoke it?** N/A for consent, but
an **opt-out/removal mechanism exists regardless**: any athlete (or their representative)
can request removal of their row(s) via dharits3@gmail.com, honored in the next published
version.

---

## 4. Preprocessing / cleaning / labeling

**Was any preprocessing/cleaning/labeling of the data done?** Yes. For v2.0, rows that are not
athletes and repeated rows were filtered out, positions, classes and hometowns were put in a standard
form, and the teams were compared with the sponsor lists. v2.1.3 corrects errors that remained
([RELEASE_NOTES.md](RELEASE_NOTES.md)). New in v2.1.0:

- **Junk-row removal (−1,041 rows; 514,696 → 513,655).** 845 platform dual-render
  duplicate rows (identical athletes emitted twice by the "firehawk" template, carrying
  `_N`-suffixed `athlete_id`s) and 196 header-artifact rows (a column header such as
  `Ht.`/`Cl.`/`Wt.` scraped as an athlete name). No real athletes were removed.
- **Name repairs** (all inherited from the v2.0.x source data; every change logged in an
  internal ledger): **1,562** `'Last,'`/`'First'` comma-swap fixes; **407**
  jersey-number-in-`first_name` fixes (real name parsed out of `last_name`; 80
  height/weight values recovered from mashed UCLA baseball bio strings in the same
  pass); **2** trailing-comma strips; **1** manual fix (Western New England
  track).
- **Two athletes with one name** in Beloit men's ice hockey are both kept. The ID of the second one
  ends in `_2`.
- **Null-literal cleanup** — **2,142** junk placeholder strings (`<NA>`, `nan`, `N/A`,
  `null`, `None`) replaced with true nulls: 2,129 `weight_raw` values (concentrated in
  acro & tumbling and STUNT), 12 `high_school`, 1 `hometown_city`. This is why those
  two sports' weight coverage reads 0.0%. Alongside the removed duplicate rows, **4**
  orphaned stats-sidecar rows (ids with no surviving roster row) were dropped.
- **Parsing** — `height_in` (float inches) and `weight_lbs` (integer pounds) parsed from
  the as-published `height_raw`/`weight_raw` strings, which are retained unchanged.

**Was the "raw" data saved in addition to the preprocessed data?** Yes. The author keeps the
raw pages, the CSV files of each school, the run logs and the list of fixes. They are not public.

**Is the software used to preprocess/clean/label the data available?** No. The code
is not public.

---

## 5. Uses

**Has the dataset been used for any tasks already?** Yes, by the author: talent-geography
and SES analyses per sport, and the official-vs-scraped participation benchmark
([OFFICIAL_COMPARISON.md](OFFICIAL_COMPARISON.md)).

**What (other) tasks could the dataset be used for?** Sports-economics and
sociology-of-sport research (access, stratification, Title IX-adjacent participation
analysis); geographic/migration analysis via `hometown_*`; institutional research via
`school` joins to IPEDS/Scorecard; a 2025-26 baseline for longitudinal roster studies;
and — newly practical with names — **record linkage** to transfer portals, drafts,
record books, and future seasons, plus roster-construction and performance analysis via
the stats sidecars.

**Is there anything about the composition or collection that might impact future uses?**
Yes: (1) roster snapshot ≠ compliance squad size ([OFFICIAL_COMPARISON.md](OFFICIAL_COMPARISON.md));
(2) track indoor/outdoor share source rows — pick a unit of analysis before cross-sport
dedup; (3) missing teams skew small/non-D1; (4) a blank means that the value was
not captured (§2a); (5)
`previous_school` is source-labeled, not standardized; (6) position vocabularies are
sport-specific — use `position_group`; (7) stats sidecars are sport-specific by design —
do not union them.

**Are there tasks for which the dataset should not be used?** **Yes:** per-athlete
demographic inference (e.g. name- or geography-based race prediction — the reason BISG
outputs are never distributed); evaluation, ranking, recruiting, or any decision-making
about individual athletes; harassment or contact of athletes; and any commercial use of
athletes' identities (NIL-adjacent uses — the CC0 dedication covers the data compilation
and grants **no** name/image/likeness or publicity rights). These are requests.
They cannot be enforced under CC0.

---

## 6. Distribution

**Will the dataset be distributed to third parties?** Yes — the named public
tier (21-column roster file + bio sidecar) and the 10 per-sport stats
sidecars, as published here. Research-tier
variables (BISG race predictions, income/SES, tract, mobility joins) are **never
distributed in any file** (locked policy).

**How will the dataset be distributed?** On the **Hugging Face Hub** (canonical; CSV +
Parquet, this documentation alongside), DOI **10.57967/hf/9512**, with mirrors of the
data on Kaggle and GitHub.

**When will the dataset be distributed?** v2.1.0, built 2026-08-14. The current version is v2.1.3 (2026-12-24).

**Will the dataset be distributed under a copyright or other IP license?** **CC0 1.0**,
with a **citation request** (not a legal condition). The contents are facts,
uncopyrightable in the US (*Feist v. Rural*). CC0 covers the data compilation only; it
grants no NIL/publicity rights in any athlete's identity. Citation: Shah, Dharit (2026).
*NCAA All Sports Rosters 2025-26: An Individual-Level Dataset Across All Divisions*
(Version 2.1.3) [Data set]. doi:10.57967/hf/9512.

**Have any third parties imposed IP-based or other restrictions on the data?** No. The
underlying facts are not copyrightable; collection was logged-out scraping of public
pages; no terms were agreed to (no login, no clickwrap).

**Do any export controls or other regulatory restrictions apply?** None known under US law.
Other law was not reviewed. FERPA binds institutions and not third-party researchers, and the fields
mirror directory-type information that the institutions chose to publish. See
[LEGAL_NOTES.md](LEGAL_NOTES.md) §1 and §6.

---

## 7. Maintenance

**Who will be supporting/hosting/maintaining the dataset?** The author (Dharit Shah),
via the Hugging Face repository.

**How can the owner/curator/manager be contacted?** dharits3@gmail.com, or issues on the
dataset's Hugging Face page.

**Is there an erratum?** Yes. [RELEASE_NOTES.md](RELEASE_NOTES.md) lists the errors
found, the versions that have them and the version that corrects them.

**Will the dataset be updated?** Yes. (1) New versions with corrections and
removals, such as this one, v2.1.3. (2) A dataset for 2026-27 is planned as a separate release.
The DOI names the repository and not a version. Cite the version number. To reproduce a result, load that
version from the Hugging Face repository by its tag, such as `revision="v2.1.3"`, or by its git revision
if it has no tag.

**If the dataset relates to people, are there applicable limits on the retention of the
data?** None known under US law; other law was not reviewed. There is a standing
**per-record removal process**: any athlete
(or their representative) can request deletion of their rows (dharits3@gmail.com);
removals are applied in the next version via file commits (DOI-compatible), and the
removals ledger in [RELEASE_NOTES.md](RELEASE_NOTES.md) counts them without naming the requester. This matters more, not less, in a named
release.

**Will older versions continue to be supported/hosted/maintained?** The versions before
v2.1.3 will be taken down once v2.1.3 is out, because of the errors that it corrects
([ETHICS_REVIEW.md](ETHICS_REVIEW.md), Part III §3). Later versions stay accessible on Hugging Face as
git revisions. See the limits in [OPT_OUT.md](OPT_OUT.md).

**If others want to extend/augment/build on the dataset, is there a mechanism?** Yes —
CC0 permits anything. Authors of derived works are asked to follow the use guidance in §5 and N<10
suppression for small demographic cells. Contributions/corrections via Hugging Face
discussions or email.
