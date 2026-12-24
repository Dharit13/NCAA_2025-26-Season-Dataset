# Files in samples/ (v2.1.3)

| File | What it has |
|---|---|
| `ncaa_rosters_sample_10000.csv` | 9,950 rows of the roster file. Of the 10,000 rows drawn for an earlier version, the others are no longer in the file |
| `data_dictionary.csv` | Every column of the roster and bio files, with the share of rows that have a value |
| `sport_summary.csv` | Athletes, teams, schools and shares for each sport |
| `school_sport_summary.csv` | Athletes and international athletes on each team |
| `lists_without_season.csv` | The 2,427 lists whose link names no season or whose season is `unknown`, and what shows their season |
| `changes_v2.1.3_by_list.csv` | The 3,646 lists that were replaced or corrected since v2.1.2, and how |

A list is the roster of one team: one school, sport and gender. Neither of the last two files names an athlete.

## lists_without_season.csv

`athletes` is the size of the list and `season` its label in the dataset. `undated_athletes` counts those whose link names no season or whose season is `unknown`, and `link` is that link. On 26 lists this is only a part of the team, because the others have a link with the season. `shown_by` says why the list has its label:

| `shown_by` | Reason | Lists |
|---|---|---:|
| season page | At least 90% of the athletes on the basketball team's 2025-26 page, or in its statistics, are on the list | 864 |
| next page | Most of the athletes who are also on the school's page for the next team are a class higher there | 19 |
| project records | The page showed 2025-26 when it was collected, or the athletes match another 2025-26 list of the team or the school | 543 |
| roster feed | The list comes from a roster feed whose season title was checked | 393 |
| archive copy | The list comes from an archive copy made between July 2025 and June 2026. The link has the date of the copy | 158 |
| classes | Three or more athletes are in the same class on the school's other lists whose link names 2025-26, and they are at least two thirds of the athletes who have a class on both | 309 |
| statistics | Two or more first-year athletes have 2025-26 statistics | 85 |
| April file | The basketball list has the names of a file saved on 16 April 2026, and at least 11 athletes. This is the weakest reason | 32 |
| no 2025-26 page found | Season `unknown`: the 2025-26 page was looked for in December 2026 and not found | 10 |
| athletes fit another year | Season `unknown`: the classes of the athletes fit another year, or may | 3 |
| nothing on file | Season `unknown`: nothing on file shows the season of this basketball list | 11 |

`class_higher_than_elsewhere` is `yes` on 2 lists. On each it rests on one athlete who is also on another school's list with the season in its link and is a class higher here. That is weak evidence that the list is from 2026-27.

## changes_v2.1.3_by_list.csv

Each column after `gender` is a number of rows:

| Column | What it counts |
|---|---|
| `rows_before`, `rows_after` | Athletes in v2.1.2 and in v2.1.3 |
| `collect_list_out`, `collect_list_in` | Rows out and in where the list was read again from the school's 2025-26 page |
| `replace_next_year_out`, `replace_next_year_in` | Rows out and in where a 2025-26 list from the project's files replaced the 2026-27 team |
| `replace_list_out`, `replace_list_in` | Rows out and in where a corrected list from another build replaced the list |
| `season_unknown` | Rows with `athletic_year` and `season` changed to `unknown` |
| `rows_removed` | Rows removed from a list that was not replaced, such as table headings, second copies, athletes of another season and listings from the removals ledger |
| `text_removed` | Text columns made empty or shorter, because the text was a placeholder, a label or a word of the page, belonged in another column or was a personal detail |
| `fix_gender_from`, `fix_gender_to` | Women moved from the men's list to a women's list of their own |
| `fix_division` | `division` corrected |
| `fix_conference` | `conference` changed from Summit League to The Summit League |
| `fix_school_name` | `school` changed from University of New England to New England |
| `fix_season_label` | `season` changed from `2025` to `2026` |
| `fix_link` | `source_url` corrected |
| `fix_hometown_column` | Hometown moved from `high_school` to the hometown columns |
| `fix_origin_us` | `origin` changed from `international` to `domestic` |
| `fix_origin_unclear` | `origin` changed from `international` to `unknown` |
| `fix_origin_other` | Other changes of `origin` |
| `fix_state` | `hometown_state` corrected on rows that were already `domestic` |
| `fix_last_name`, `fix_name_order` | Names moved between `first_name` and `last_name` |
| `fix_class_column` | Position and class taken from page text in `position_raw` |
| `fix_class_text` | Hometown and school removed from `class_year_raw`. The class or the graduation year is there instead where the page gives it |
| `add_heights` | Heights moved from `position_raw` to the bio file |
| `fix_code` | Web codes such as `&amp;` decoded |
| `fix_name_mark` | Marks such as `(Captain)` removed after a last name |
| `add_statistics` | Rows added to the statistics file from the August 2026 collection. Rows that came with a list from another build are not counted |
| `fix_statistics_name` | Names corrected in the statistics file |

`rows_removed` and `text_removed` put several reasons together, and the table does not say which one applies to a list. A list that was replaced or removed can have other athletes, so its old `athlete_id`s may be gone. The [release notes](../RELEASE_NOTES.md) explain each change.
