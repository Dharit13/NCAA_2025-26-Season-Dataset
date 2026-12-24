# How this dataset compares to the NCAA's numbers

For 2025-26 the NCAA counts 20,012 teams and 551,196 athletes in the 28 sports of this dataset.
The dataset has 19,595 teams (97.9%) and 513,449 athletes (93.2%).

**Source:** National Collegiate Athletic Association (2026). NCAA Sports Sponsorship and
Participation Spreadsheet. NCAA Research, October 2026
([Excel file](https://ncaaorg.s3.amazonaws.com/research/sportpart/RES_SportsSponsorshipParticipationRatesReport.xlsx)).
The NCAA counts an athlete once in each sport, and so does this dataset.

Versions up to v2.1.2 used the NCAA's numbers for 2024-25 and gave 91.6% of the athletes. The NCAA
changed its method with the 2025-26 numbers. It now leaves out schools that are not active members,
counts a team in the division of its sport, and lists mixed teams apart. So 91.6% and 93.2% are
not comparable.

## By division

| Division | Teams, NCAA | Teams here | Share | Athletes, NCAA | Athletes here | Share |
|---|---:|---:|---:|---:|---:|---:|
| I | 6,971 | 6,859 | 98.4% | 203,057 | 185,637 | 91.4% |
| II | 4,894 | 4,737 | 96.8% | 138,698 | 124,624 | 89.9% |
| III | 8,147 | 7,999 | 98.2% | 209,441 | 203,188 | 97.0% |
| All | 20,012 | 19,595 | 97.9% | 551,196 | 513,449 | 93.2% |

The NCAA counts 314,460 men, 236,605 women and 131 athletes on five mixed teams. The dataset has 290,409
men and 223,040 women.

## By sport

| Sport | Teams, NCAA | Teams here | Athletes, NCAA | Athletes here | Share of athletes |
|---|---:|---:|---:|---:|---:|
| Football | 662 | 660 | 83,688 | 72,477 | 86.6% |
| Outdoor track and field | 1,841 | 1,780 | 67,945 | 64,128 | 94.4% |
| Indoor track and field | 1,671 | 1,644 | 63,399 | 60,716 | 95.8% |
| Soccer | 1,826 | 1,826 | 58,074 | 54,427 | 93.7% |
| Baseball | 933 | 934 | 40,244 | 38,029 | 94.5% |
| Basketball | 2,126 | 2,133 | 35,220 | 32,861 | 93.3% |
| Lacrosse | 908 | 878 | 30,462 | 29,167 | 95.7% |
| Cross country | 2,015 | 1,942 | 29,469 | 28,146 | 95.5% |
| Volleyball | 1,241 | 1,223 | 23,054 | 21,341 | 92.6% |
| Swimming and diving | 991 | 950 | 22,056 | 20,783 | 94.2% |
| Softball | 968 | 953 | 21,933 | 20,650 | 94.2% |
| Tennis | 1,486 | 1,425 | 15,077 | 14,114 | 93.6% |
| Golf | 1,513 | 1,463 | 14,339 | 13,585 | 94.7% |
| Wrestling | 388 | 390 | 11,280 | 10,726 | 95.1% |
| Ice hockey | 280 | 281 | 7,632 | 7,524 | 98.6% |
| Rowing | 148 | 141 | 6,712 | 5,671 | 84.5% |
| Field hockey | 280 | 280 | 6,438 | 6,275 | 97.5% |
| Water polo | 115 | 111 | 2,475 | 2,338 | 94.5% |
| Gymnastics | 99 | 99 | 2,075 | 2,032 | 97.9% |
| Beach volleyball | 91 | 96 | 1,712 | 1,680 | 98.1% |
| Stunt | 52 | 37 | 1,498 | 1,026 | 68.5% |
| Fencing | 80 | 73 | 1,370 | 1,209 | 88.2% |
| Acrobatics and tumbling | 48 | 41 | 1,308 | 1,098 | 83.9% |
| Rugby | 31 | 30 | 918 | 823 | 89.7% |
| Bowling | 92 | 89 | 891 | 792 | 88.9% |
| Skiing | 68 | 47 | 831 | 499 | 60.0% |
| Equestrian | 21 | 33 | 752 | 1,017 | 135.2% |
| Triathlon | 38 | 36 | 344 | 315 | 91.6% |

## Why the dataset has fewer athletes

1. **The NCAA counts more people on a team.** It counts everyone who was on the roster, squad list or
   eligibility report at any point of the year, who practiced with the team, or who received athletic
   aid. A roster page shows the team on the day the page was read.

   | Athletes per team | NCAA | Here |
   |---|---:|---:|
   | Football, Division I | 137.2 | 109.8 |
   | Football, Division III | 111.2 | 105.9 |
   | Men's basketball, Division I | 15.6 | 15.2 |
   | Men's basketball, Division III | 19.2 | 17.6 |

2. **Teams are missing.** In 84 of the 134 groups of sport, gender and division (the 131 in the file and
   three groups of mixed teams that only the NCAA lists) the dataset has fewer teams than the NCAA, 469 in all. With average squads they would have about 10,100 athletes, which is
   27% of the difference.
3. **Players had left the page.** Most lists were collected in June and July 2026, after the seasons.
   Some pages no longer had all players of the 2025-26 team.

## Sports and teams that do not match

- Rifle (30 teams, 286 athletes) and women's flag football (45 teams, 824 athletes) are not in the dataset.
- In 19 groups the dataset has more teams than the NCAA, 52 in all. Among them are 11 beach volleyball
  teams and 11 equestrian teams in Division III, where the NCAA counts none.

## Teams on the 2025-26 sponsor lists

The teams were also compared by name with the NCAA's lists of schools that sponsor a sport. For 17
sports (74 of the 131 groups in the file) the list is for 2025-26, and 6,323 of the 6,578 teams listed have a
roster here:

| Division | Teams on the 2025-26 lists | With a roster here | Share |
|---|---:|---:|---:|
| I | 2,231 | 2,174 | 97.4% |
| II | 1,571 | 1,491 | 94.9% |
| III | 2,776 | 2,658 | 95.7% |
| All | 6,578 | 6,323 | 96.1% |

The division is the one on the sponsor list. One team has another `division` in the file. The season of
two of the rosters is `unknown`. An audit of v2.0 found these reasons for missing
teams: the newest roster on the site is years old, one page mixes men and women, the site blocks
automated reading, the team is on another league's site (Puerto Rico), or the school publishes no
roster.

For the other 57 groups the list is for 2026-27, so no share is given: basketball, beach
volleyball, football, golf, lacrosse, rowing, soccer, tennis, indoor and outdoor track, and
volleyball. Versions up to v2.1.2 gave 96.9% of the teams and 98.5% of Division I. Those numbers mixed
the two seasons.
