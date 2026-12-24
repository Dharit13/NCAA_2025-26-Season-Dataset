# Ethics Self-Review — NCAA All Sports Rosters 2025-26

**Ethics review for the cross-sport master dataset. Current release: v2.1.3 —
513,449 athlete rows, 1,086 schools, 28 sports, built 2026-12-24.** Reviewer:
Dharit Shah (dharits3@gmail.com), independent researcher, no institutional
affiliation. This document **is** the ethics review — see Part I §4 for why
that is the honest framing rather than a gap.

Structure: **Part I** carries forward the v2.0.5 review (written 2026-07-07
against the de-identified release) with its dispositions intact; statements
that v2.1.0 supersedes are marked inline rather than silently rewritten.
**Part II** is the dated named-release addendum: v2.1.0 makes
`first_name`/`last_name` public columns, and that decision is reviewed on its
own terms there. **Part III** reviews the errors found in December 2026.
Companion: [DISCLOSURE_RISK.md](DISCLOSURE_RISK.md).

---

# Part I — v2.0.5 review, carried forward

Structured around the four concerns Zimmer (2010) raised against the T3
"Tastes, Ties, and Time" Facebook release — the canonical case of an
IRB-approved, "anonymized" roster-like dataset that was re-identified and
withdrawn. Each section states the concern, how it applies here, and the
disposition.

## 1. Consent

**None was obtained.** No athlete was asked, and no athlete was notified. That
is stated plainly, as the Gebru et al. datasheet standard expects for
scraped-web data — the honest answer is "No," not a rationalization dressed as
consent.

Release proceeds anyway, on three grounds:

- **Institution-published facts.** The facts about an athlete in the public release
  are those that the athlete's own school published on its official athletics site,
  roster-by-roster, as a condition of the athlete's public-facing
  participation in NCAA sport. The dataset collects what schools chose to
  publish. It adds only what is read from the listed hometown, `origin` and in some
  rows the state.
- **De-identified public tier.** *[Superseded in v2.1.0 — names are now
  public columns; see Part II. The remainder of this ground survives: per-
  athlete BISG race predictions are research-only and are never distributed
  in any tier.]*
- **Opt-out.** Any athlete (or school) may request removal of their row(s);
  the process is documented in [OPT_OUT.md](OPT_OUT.md) and honored
  per-record. Consent is not retroactively manufactured by this — opt-out is
  a mitigation, not a substitute — but it gives affected individuals a
  working lever, which T3's subjects never had.

## 2. Contextual expectations of privacy

Nissenbaum's test: does moving the information violate the **norms of the
context in which it was shared**? College athletes expect their roster entry —
name, position, class, hometown, high school, height/weight where the school
lists them — on the public athletics site, in game programs, in media guides,
and in press coverage. Public listing is the norm of this context, not a
breach of it.

What release changes about the context, honestly assessed:

| Contextual shift | Assessment |
|---|---|
| **Aggregation** (one school's page → 513,449 rows) | Real shift: cross-school queries become trivial. But the aggregate reveals population patterns, not new facts about a person. Re-examined for the named release in Part II §7. |
| **SES/geography enrichment** (research tier — never distributed) | Joins are place-level aggregates only — facts about the *school* and the *hometown city*, not the person. No distributed file has them. |
| **Research framing** (fan context → demographic research) | The purpose shifts from following a team to studying access and stratification in college sport. The one genuinely sensitive derived attribute (BISG race prediction) is confined to research-only files precisely because attaching an inferred race to a locatable individual *would* breach contextual integrity. |

**Disposition:** the context shift is acknowledged and bounded. Apart from
`origin` and the state of some hometowns, the public release has nothing about an
athlete that their own school did not publish. The enrichment adds context about *places and institutions*, not people, and
does not ship.

## 3. Anonymization strategy

*[Superseded in v2.1.0. The v2.0.5 position was: the public tier is
"de-identified, not anonymized," quasi-identifiers are retained because they
are the research value, and linkage to the source page recovers the name
trivially. That analysis — re-identification is minutes-deep by design — is
precisely what Part II relies on when it concludes de-identification bought
friction, not protection. There is no anonymization claim in v2.1.0; rows are
identified by design and the assessment lives in
[DISCLOSURE_RISK.md](DISCLOSURE_RISK.md).]*

T3's fatal error was claiming anonymity while shipping quasi-identifiers.
v2.0.5 shipped the quasi-identifiers and claimed only de-identification;
v2.1.0 ships the names and claims nothing it does not do.

## 4. Competence and process of ethics review

- **No IRB.** The author is an independent researcher with no institutional
  affiliation. No ethics board has reviewed this dataset or decided whether it
  is exempt from review. An approval would not settle the ethical questions
  either: T3 *had* IRB approval and still failed.
- **This document is the review.** Its competence rests on the named
  frameworks it applies — Zimmer (2010), Nissenbaum contextual integrity,
  Gebru et al. datasheets, Google Data Cards (Human & Sensitive Attributes;
  Intentionality, covering inferred attributes like BISG), and the ICPSR
  disclosure-review model — rather than on institutional sign-off it cannot
  obtain and will not simulate.
- **Standing decisions this review certifies** (as amended by Part II): BISG
  outputs research-only, never distributed; SES/income, census-tract, and
  mobility joins research-only, never distributed; aggregates in publications
  N<10-suppressed; per-record removal path in place before DOI minting.
- **Revisit:** this review is re-run at each annual release, and before that on any
  trigger: a new field, source or sidecar, a change
  in what is withheld, several years in one file, an opt-out dispute, evidence of misuse, or
  a personal detail or wrong listing found in a published version.

## 5. Minors

Some first-year athletes are **17 at fall enrollment**. Schools publish their
roster entries regardless of age — the NCAA public-roster norm does not carve
out 17-year-olds, and neither the scrape nor the release can distinguish them:
**no date of birth is collected or carried in any tier**. Age is therefore not
a field-level risk, but it raises the stakes of the standing mitigations, and
it is one reason the sensitive-attribute line — no per-athlete race
predictions distributed, ever — is absolute rather than negotiable.
*[v2.1.0 raises these stakes again — minors are now named. Part II §6.]*

## 6. The T3 lesson, applied

- **"Already public" does not discharge obligations.** Zimmer's core holding,
  adopted here in full. The public-facts argument in §1 carries weight only
  *because* it travels with the sensitive-attribute firewall, suppression
  rules, opt-out, and this review. Publicness is the starting point of the
  analysis, not the end of it. Part II §7 re-argues this for the named
  release, where it bites hardest.
- **School names** are retained. In a named release they add no way to identify a
  person.

---

# Part II — Named-release addendum (v2.1.0), 2026-08-14

v2.1.0 makes `first_name` and `last_name` public columns and adds `major`,
`previous_school`, and height/weight fields, plus season-stats sidecars for 10
sports (205,132 athletes, 39.9%). This addendum reviews that decision. It was
the author's decision, and this review's job is to state the
grounds honestly and stress-test them, not to ratify them by reflex.

## 1. Rationale

Two grounds, in order of weight:

1. **Names are school-published facts.** Every name in the release appears on
   a public athletics roster the athlete's own institution published, beside
   the same fields the row carries. The release adds `origin`
   and, on 6,477 rows whose hometown text names no state, the state.
2. **Named records enable legitimate linkage.** Transfer tracking, honors and
   awards, draft and professional outcomes — the research uses that motivate
   a roster dataset — require joining records across sources by name.
   v2.0.5's de-identification structurally blocked them while providing, by
   its own assessment, only minutes of protection per row.

## 2. The public-facts standard

The facts about athletes in the release come from public athletics roster, bio
and stats pages. No inferred or joined attribute of a person ships, with one
exception: `hometown_state` and `origin` are read from the listed hometown and
can be wrong. On 6,477 rows the hometown text names no state, and a gazetteer
gives it. `division` and `conference` are facts about the team.
A check of every text column except `source_url` looks for pronouns, contact
details, handles, links and dates. Up to v2.1.2 it was narrower, and v2.1.3
removes details that it had missed.

## 3. Precedent

Named distribution of exactly these facts is the industry and scholarly norm:

- **Commercial/reference:** Sports-Reference and College Basketball
  Reference, ESPN, 247Sports, and the NCAA's own stats portals publish named
  rosters, biographical roster facts, and season statistics for the same
  athletes, at larger per-athlete depth (photos, recruiting rankings) than
  this release.
- **The source institutions themselves:** every school athletics site
  publishes name + position + class + hometown + high school + height/weight
  as its standard public product.
- **Academic:** named athlete datasets — historical roster compilations,
  draft and outcome panels built from the same reference sites — are in
  routine scholarly use.

Precedent is not self-justifying (Part I §6: "already public" is a starting
point). Its role here is narrower: it establishes that the *norms of the
context* (Nissenbaum) treat named roster facts as public reference material,
and that this release does not create a novel exposure category.

## 4. Proportionality

What v2.1.0 adds to the world, versus what it risks:

- **No new sensitive attributes.** The delta over v2.0.5 is names plus four
  roster-card facts (major, previous school, height, weight — eight schema
  columns counting raw/parsed pairs) and stats
  sidecars — all already public per athlete. The delta over *the open web* is
  `origin` and some states per athlete. The release is an aggregation of already-public
  pages, minus their photos, bios, contact routes, birthdates, and jersey
  numbers.
- **The risk added is bulk accessibility, not new facts** — analyzed in
  [DISCLOSURE_RISK.md](DISCLOSURE_RISK.md) §4. The mitigations target that
  risk specifically: no contact vectors to make a list actionable, no
  sensitive attributes to make it discriminatory, an opt-out to make it
  revocable per person, and a public ledger to make removals auditable.
- The proportionality claim, stated as a claim: the release's marginal risk
  channel (bulk operations on names) is bounded by controls aimed at exactly
  that channel, while its marginal value (population-scale, linkage-capable
  roster research) cannot be had any other way. This review judges the
  balance acceptable; it does not pretend the risk side is empty.

## 5. The affirmative line: race and income stay research-only

Naming rows makes the sensitive-attribute firewall **more** load-bearing, not
less, and this addendum re-certifies it as absolute: **BISG race/ethnicity
predictions, home-community income/SES measures, census-tract identifiers,
and Scorecard/Opportunity Insights mobility joins are never distributed** in
any file, and no released column derives from them
([DISCLOSURE_RISK.md](DISCLOSURE_RISK.md) §3). Attaching an inferred race or
an SES estimate to a *named* individual is the outcome every control in this
project exists to prevent. Third parties can run their own inference on names
— a property of names no release can revoke — but this project will not be
the distributor, the endorser, or the convenience layer for it.

## 6. Minors and people who were not athletes

- **Early enrollees:** some listed athletes are 17; no DOB is carried, so
  they are named but not distinguishable. The controls that protect them are
  the same absences that protect everyone (no DOB, no contact info, no
  photos) plus a guardian-operable opt-out.
- **People who were not athletes:** Rosters sometimes list people who were not student-athletes. Versions 2.1.0 and 2.1.1 kept
  those listings as published. That decision is withdrawn: from v2.1.2 they are removed when found.
  The dataset carries no flag for them.
  A guardian can report any that remain ([OPT_OUT.md](OPT_OUT.md)).

## 7. The Zimmer objection, taken head-on

The strongest objection to v2.1.0 is Zimmer's (2010): *"the data is already
public" does not justify redistribution*, because aggregation and context
shift change what the data is. This release does not dodge the objection by
reciting publicness; it answers it in three parts:

1. **What aggregation actually changes here is accessibility, not
   publicity.** Each fact was deliberately published to the open web by the
   athlete's institution — publicity is not created by this release. What the
   release creates is a collapse in search cost: from 1,086 sites to one
   query; from per-page reading to bulk enumeration. That is a real,
   morally relevant change — it is simultaneously the entire research value
   and the entire marginal risk — and pretending it is neutral because "the
   facts were public" would repeat T3's mistake in a new key.
2. **T3's specific failures are not replicated.** T3 claimed anonymity it
   could not deliver, shipped non-public attributes (private-network data
   gathered by insiders), and offered subjects no recourse. v2.1.0 claims no
   anonymity; keeps the sensitive tier out of
   every file; and offers standing, guardian-operable recourse with a
   public ledger. The Zimmer critique lands on datasets that *add* exposure
   while denying it; this release's added exposure is named, measured
   (DISCLOSURE_RISK §4), and mitigated where it can be.
3. **The mitigations are matched to the delta.** Since the delta is bulk
   accessibility of names, the controls are: no contact vectors (a list
   cannot reach anyone), no sensitive or inferred attributes in any file
   (§5 says what others can still do with names), no photos/DOBs (a list
   does not become a dossier), opt-out with 14-day target propagating to all
   platforms (any person can leave), and the removals ledger (the leaving is
   verifiable). What remains — enumerability itself — is accepted and
   recorded as residual risk (DISCLOSURE_RISK §7), because the only controls
   that would remove it are un-naming or non-release.

## 8. Opt-out as an ongoing consent mechanism

No consent was obtained (Part I §1); that fact does not improve with time.
What v2.1.0 changes is the weight the opt-out must carry: for a named
release, opt-out functions as the standing, ongoing consent mechanism — every
listed person (or their guardian) can leave every later version, no questions
asked. This covers the combined file, the per-sport files, the bio and stats
sidecars, and the samples, on all three
distribution platforms, recorded in a public ledger
([RELEASE_NOTES.md](RELEASE_NOTES.md), Removals). It remains a mitigation,
not consent — but it is now the release's central individual control, and its
14-day target and cross-platform propagation are commitments this review
treats as release-blocking if broken.

---

# Part III — Review after the errors found in December 2026

*Written on 24 December 2026 for v2.1.3. It covers this document and [DISCLOSURE_RISK.md](DISCLOSURE_RISK.md).*

## 1. What was found

- Some text cells had personal details that do not belong in a roster file.
- 105 rows were listings whose text suggests that they were not for student-athletes. 67 were removed in v2.1.2 and 38 in v2.1.3.
- At least 482 of the 19,603 lists had the 2026-27 team under the label 2025-26. So the file named people for a season in which some of them were not on the team. The schools' 2026-27 pages that could be compared have 14,459 athletes in their first year. In v2.1.2, 687 of them were on the list of the same sport labelled 2025-26. In v2.1.3 it is 74. This count leaves out track. 54 first-year athletes from the cross country pages are on an indoor track list in v2.1.3, and 55 on an outdoor one.
- Five lists had an older team, such as women's cross country at Miles with the one of 2023, and 13 rows of a sixth were from 2011-12. They are removed.

The first version came out on 8 July 2026.

## 2. What the review of August 2026 missed

It relied on a check for personal details that looked only for e-mail addresses and phone numbers, and that was not complete. It accepted listings of people who were not student-athletes because the schools had published them. v2.1.2 ended that. It did not ask whether each list shows the season on its label.

## 3. What is still public

The versions before v2.1.3 still have these errors. They will be taken down on Hugging Face, GitHub and Kaggle once v2.1.3 is out. Hugging Face may have to help with this, because the dataset has a DOI. After that, results from an older version can no longer be repeated from the public files. This includes the soccer paper, which used v2.0.5. Copies that other people made cannot be called back.

In v2.1.3 a few dozen cells have part of a biography, and about 270 have a club age group such as U17. These cells stay. The biography texts are about degrees, schools and sport, and the age group belongs to a former team, as the school gives it. On 79 lists one to three people have no class, hometown or position (111 rows), and some of them may not be athletes. The rows do not show which ones, so they stay too.

6,175 lists in eight sports were compared with the players who have statistics for 2025-26, and one of these lists is in doubt. A random sample of 387 lists was compared with the schools' 2025-26 pages, and none of them has another year's team in v2.1.3. Of the 8,189 lists that neither the 2026-27 pages nor the statistics cover, probably no more than about 5% do.

## 4. What changes in the rules

- Before each release a program looks for pronouns, social-media handles, e-mail addresses, phone numbers, links and dates in every text column except `source_url`. A version with such a find is not published.
- The program also looks for text that suggests that a listing is not for a student-athlete. Such listings are removed when found and stay out of later versions.
- A list has a season only if its page, its link or other records show it. Otherwise the season is `unknown`.
- Before each release a random sample of lists is compared with the schools' pages for that season. For v2.1.3 programs read these pages on 22 December 2026 for 387 lists in 28 sports. No person has checked the comparison. Later samples have at least 60 lists. If all 60 are right, fewer than 5% of the lists are wrong, with 95% confidence. A version that only removes rows needs no sample, so that removals are not held up.

## 5. Decisions

- Names stay public, for the reasons in Part II §1. The comparisons that found the wrong lists also need the names.
- The schools are not told, and so the people concerned are not either. The data came from the schools' own public pages, v2.1.3 no longer has what was found, and the older versions come down.
- No request for removal and no complaint came in from 14 August to 24 December 2026.
- Next review: with the 2026-27 release, or earlier on a trigger in Part I §4.

Approved by Dharit Shah, 24 December 2026.

---
*Part I written 2026-07-07 against the v2.0.x de-identified releases; carried
forward with superseding annotations. Part II written 2026-08-14 against the
v2.1.0 build (513,655 rows / 1,087 schools / 28 sports). Next
scheduled review: 2026-27 release; earlier on any trigger in Part I §4.*

*December 2026: v2.1.3 corrects errors that matter for this review. Personal details that did not
belong in text columns are removed, and so are listings whose text suggests that they were not for
student-athletes. At least 482 lists that had the 2026-27 team in every version from v2.0 to v2.1.2
are replaced. The older versions still have these errors, so please use this version and not an older
copy. The review of these finds is in Part III.*
