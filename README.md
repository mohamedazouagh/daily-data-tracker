# daily-data-tracker

A small data pipeline that runs every day and builds its own dataset over time:

- **Weather in Breda** (max/min temperature, rain, sunshine) from [Open-Meteo](https://open-meteo.com/) (CC BY 4.0)
- **EUR exchange rates** (USD, GBP, CHF, TRY) from the ECB via [Frankfurter](https://www.frankfurter.app/)

Pure Python standard library for the pipeline; `pytest` for tests.

```bash
python -m tracker.run fetch            # store yesterday's data (safe to re-run)
python -m tracker.run fetch 2026-09-01 # backfill a specific day
python -m tracker.run report           # rebuild the stats below + chart
python -m pytest
```

## Max temperature, last 60 days

Solid green: daily max · dashed blue: trailing 7-day average (appears once 7 days are stored).

![Max temperature trend](data/temp_max.svg)

## Stats

<!-- stats:start -->
**Days tracked:** 84 weather · 60 FX

- Average max temperature: **12.1 °C**
- Warmest day: **26.2 °C** · Coldest max: **0.6 °C**
- Last 7 days vs. the 7 before (avg max): **10.0 °C** vs. 8.6 °C (+1.4 °C)
- Total rain: **211.8 mm** · Dry days: **31**
- Coldest night: **-4.8 °C** on 2026-11-27
- First frost: **-1.2 °C** on 2026-11-10
- First frost-risk night (min below 3 °C): **1.6 °C** on 2026-11-06 (week 45), 22 such nights so far
- Warmest night: **17.8 °C** on 2026-09-30
- Largest day/night range: **13.4 °C** on 2026-09-25
- Sunniest day: **11.1 h** on 2026-09-25 · Average sunshine: **5.8 h/day**
- Wettest day: **28.7 mm** on 2026-10-23
- Wettest day's share of all rain: **14%** (28.7 mm on 2026-10-23)
- Share of rain from the 3 wettest days: **33%** (2026-10-23 28.7 mm, 2026-11-17 20.7 mm, 2026-10-24 20.4 mm)
- Rain intensity (wet days only): **4.0 mm/day** over 53 wet days
- Rainiest week: **68.3 mm** (2026-10-20 → 2026-10-26)
- Longest dry streak: **7 days** (2026-11-22 → 2026-11-28)
- Longest wet run: **12 days** (2026-10-16 → 2026-10-27), 82.9 mm at 6.9 mm/day
- Wettest run by total rain: **82.9 mm** over 12 days (2026-10-16 → 2026-10-27)
- Wet spells of 3+ days: 9; latest **1.2 mm/day** over 5 days (2026-12-17 → 2026-12-21) vs. 3.1 mm/day over 4 days (2026-12-09 → 2026-12-12), lighter
- Dry spells of 3+ days: 4 (lengths 3, 5, 3, 7); latest **7 days** (2026-11-22 → 2026-11-28) vs. 3 days (2026-11-04 → 2026-11-06), longer
- Sunshine during dry spells (avg h/day): 2026-09-25 → 2026-09-27 9.9 h · 2026-10-02 → 2026-10-06 10.2 h · 2026-11-04 → 2026-11-06 8.6 h · 2026-11-22 → 2026-11-28 7.3 h
- Sunshine during wet spells (avg h/day): 2026-09-28 → 2026-10-01 7.5 h · 2026-10-07 → 2026-10-11 8.1 h · 2026-10-16 → 2026-10-27 5.9 h · 2026-11-01 → 2026-11-03 2.3 h · 2026-11-10 → 2026-11-13 5.8 h · 2026-11-15 → 2026-11-21 3.5 h · 2026-12-02 → 2026-12-04 0.8 h · 2026-12-09 → 2026-12-12 3.3 h · 2026-12-17 → 2026-12-21 3.1 h
- Dry vs. wet spell sunshine: **+3.9 h/day** (8.7 h over 18 dry-spell days vs. 4.8 h over 47 wet-spell days)
- Dry vs. wet spell temperature: days **-0.5 °C** (11.9 vs. 12.5 °C max), nights **-3.1 °C** (3.8 vs. 6.9 °C min) over 18 dry-spell and 47 wet-spell days
- Current run: **5 wet days in a row** since 2026-12-17
- Longest warm streak (max > 20 °C): **7 days** (2026-09-25 → 2026-10-01)
- Wettest weekday so far: **Friday** (4.0 mm on average over 13 days)
- Sunniest weekday so far: **Thursday** (6.6 h on average over 12 days)
- Cloudiest weekday by sunshine share: **Wednesday** (54% of possible sun on average over 12 days)
- Mildest nights by weekday: **Wednesday** (7.4 °C average min over 12 days)
- Coldest days by weekday: **Saturday** (10.9 °C average max over 13 days)
- Widest day/night range by weekday: **Tuesday** (7.3 °C average max − min over 11 days)
- Day/night range by week: 9.8 → 9.9 → 8.2 → 6.9 → 4.4 → 5.6 → 6.3 → 6.9 → 6.3 → 4.8 → 2.9 → 4.4 → 3.7 °C; latest week (2026-12-15 → 2026-12-21) **3.7 °C** vs. 9.8 °C in the first, narrowing
- Sunshine by week: 8.8 → 9.2 → 8.9 → 7.4 → 6.0 → 5.3 → 6.9 → 5.6 → 4.7 → 5.8 → 0.5 → 2.2 → 3.2 h/day; latest week (2026-12-15 → 2026-12-21) **3.2 h/day** vs. 8.8 h in the first, darker
- Sunshine as share of daylight by week: 75% → 81% → 81% → 70% → 59% → 55% → 75% → 63% → 55% → 70% → 6% → 28% → 41%; latest week (2026-12-15 → 2026-12-21) **41%** of possible sun vs. 75% in the first, cloudier
- Nights by week (avg min): 11.8 → 11.9 → 9.1 → 9.7 → 8.5 → 7.0 → 3.3 → 1.5 → 2.2 → -2.6 → 5.1 → 4.2 → 6.3 °C; latest week (2026-12-15 → 2026-12-21) **6.3 °C** vs. 11.8 °C in the first, colder
- Frost-risk nights by week (min below 3 °C): 0 → 0 → 0 → 0 → 0 → 0 → 3 → 5 → 5 → 6 → 1 → 1 → 1; latest week (2026-12-15 → 2026-12-21) **1 of 7 nights**
- Frost nights by week (min below 0 °C): 0 → 0 → 0 → 0 → 0 → 0 → 0 → 1 → 2 → 5 → 0 → 0 → 0; latest week (2026-12-15 → 2026-12-21) **0 of 7 nights** vs. 1 frost-risk
- Dry days by weekday: Mon 5/12 · Tue 4/11 · Wed 5/12 · Thu 3/12 · Fri 5/13 · Sat 6/13 · Sun 3/11
- Weekend vs. weekday rain: **2.8 mm/day** over 24 weekend days vs. 2.4 mm/day over 60 weekdays
- Weekend vs. weekday sunshine: **6.1 h/day** over 24 weekend days vs. 5.6 h/day over 60 weekdays
- Weekend vs. weekday max temperature: **11.3 °C** over 24 weekend days vs. 12.4 °C over 60 weekdays (-1.1 °C)
- Weekend vs. weekday night (min) temperature: **5.2 °C** over 24 weekend days vs. 6.2 °C over 60 weekdays (-1.1 °C)
- Rain vs. sunshine correlation: **r = -0.20**

Last 7 days (Breda):

| Date | Max °C | Min °C | Rain mm | Sun h |
|---|---|---|---|---|
| 2026-12-21 | 8.4 | 2.9 | 0.1 | 6.67 |
| 2026-12-20 | 8.7 | 3.0 | 0.7 | 0.29 |
| 2026-12-19 | 10.5 | 6.4 | 3.3 | 1.95 |
| 2026-12-18 | 11.2 | 7.9 | 0.4 | 1.72 |
| 2026-12-17 | 9.2 | 6.6 | 1.6 | 5.09 |
| 2026-12-16 | 10.5 | 8.2 | 0.0 | 6.71 |
| 2026-12-15 | 11.4 | 8.8 | 0.0 | 0.0 |

Latest EUR rates (2026-12-21): USD 1.0707 · GBP 0.83743 · CHF 0.9277 · TRY 55.0748

Change vs. 2026-12-18: USD +0.03% · GBP +0.11% · CHF -0.17% · TRY +0.07%

Change since tracking started (2026-09-25): USD -6.10% · GBP -2.68% · CHF -1.78% · TRY -1.30%

Biggest single-day move since tracking started: CHF -1.67% on 2026-10-02

Best and worst 5-business-day move:

- USD: best **+1.20%** (2026-10-28 → 2026-11-04) · worst **-2.01%** (2026-11-10 → 2026-11-17)
- GBP: best **+0.59%** (2026-12-09 → 2026-12-16) · worst **-1.24%** (2026-09-28 → 2026-10-05)
- CHF: best **+1.52%** (2026-11-25 → 2026-12-04) · worst **-1.78%** (2026-09-30 → 2026-10-07)
- TRY: best **+1.58%** (2026-10-28 → 2026-11-04) · worst **-1.64%** (2026-11-10 → 2026-11-17)

Realised volatility (std. dev. of daily moves, 59 moves): USD 0.35% · GBP 0.18% · CHF 0.39% · TRY 0.35%

10-move volatility, first window → latest: USD 0.41% → 0.25% (calmer) · GBP 0.21% → 0.16% (calmer) · CHF 0.63% → 0.21% (calmer) · TRY 0.39% → 0.26% (calmer)

Calmest → choppiest over the latest 10 moves: GBP 0.16% < CHF 0.21% < USD 0.25% < TRY 0.26% (calmest: **GBP**)

Longest calm USD stretch (no daily move above 0.5%): **20 business days** (2026-10-07 → 2026-11-03)

Weekend gaps vs. weekdays (avg absolute move):

- USD: **0.35%** over 13 gaps vs. 0.27% over 46 weekday moves (gaps larger)
- GBP: **0.18%** over 13 gaps vs. 0.14% over 46 weekday moves (gaps larger)
- CHF: **0.24%** over 13 gaps vs. 0.30% over 46 weekday moves (gaps smaller)
- TRY: **0.31%** over 13 gaps vs. 0.26% over 46 weekday moves (about the same)

<!-- stats:end -->

## Roadmap

- [ ] Monthly summary notebook (pandas)
- [x] Rain vs. sunshine correlation
- [x] Weekday vs. weekend exchange-rate gaps
- [x] Weekend-gap vs. weekday moves for GBP, CHF and TRY too
- [ ] Month-over-month change of each EUR rate once two month-ends are stored
- [x] Day-over-day % change for each EUR rate
- [x] Rolling 7-day average temperature in the chart
- [x] Biggest single-day FX move since tracking started
- [x] Longest dry-day streak in Breda
- [x] Longest warm streak (max temperature above 20 °C)
- [x] Coldest night (lowest min temperature) and its date
- [x] Largest day/night temperature range (max − min) and its date
- [x] Sunniest day and average daily sunshine hours
- [x] Wettest day (most rain) and its date
- [x] Warmest night (highest min temperature) and its date
- [x] Longest stretch without a USD/EUR move above 0.5%
- [x] Rainiest week (highest 7-day rolling rain total)
- [x] Week-over-week change in average max temperature
- [ ] Monthly averages table (max/min temperature, rain, sunshine) once a full month is stored
- [x] First autumn frost: earliest night with min temperature below 0 °C
- [ ] Count of frost nights per month once winter data comes in
- [x] Average weekday rain: which day of the week is wettest so far
- [x] Sunshine by weekday: which day of the week gets the most sun on average
- [x] Dry-day share per weekday (how often each day of the week stays at 0 mm)
- [x] Cumulative change of each EUR rate since the first stored day
- [x] Best and worst week for each EUR rate (largest 5-business-day move)
- [x] Realised volatility per EUR rate (standard deviation of daily % moves)
- [x] Rolling 10-day volatility per EUR rate to see whether markets are calming down
- [x] Volatility ranking: which currency has been the calmest over the latest 10 moves
- [ ] Volatility ranking history: how often each currency has been the calmest at month-end
- [x] Average rain on wet days only (rain intensity, ignoring dry days)
- [x] Heaviest-rain share: what fraction of all rain fell on the single wettest day
- [x] Share of rain from the 3 wettest days (how concentrated rainfall is overall)
- [x] Weekend vs. weekday rain: average mm on Saturdays/Sundays against Monday–Friday
- [x] Weekend vs. weekday sunshine: do Saturdays/Sundays get more sun than Monday–Friday
- [x] Current dry or wet run: how many days in a row the latest weather has lasted
- [x] Weekend vs. weekday temperature: are Saturdays/Sundays warmer than Monday–Friday
- [x] Longest wet run (consecutive days with rain) next to the longest dry streak
- [x] Weekend vs. weekday night (min) temperature
- [x] Wettest run by total rain: the consecutive wet days that together brought the most mm
- [x] Average rain per day within wet runs (how intense the longest spells are)
- [x] Warmest weekday for nights: which day of the week has the mildest average min temperature
- [x] Wet-run intensity history: is each new long spell heavier or lighter than the last
- [x] Dry-spell history: how long each dry spell of 3+ days lasted and whether they are getting shorter
- [x] Dry-spell sunshine: average sun hours during each dry spell of 3+ days
- [x] Wet-spell sunshine: average sun hours during each wet spell of 3+ days, next to the dry ones
- [x] Dry vs. wet spell sunshine gap: how many more sun hours a day the dry spells get on average
- [x] Dry vs. wet spell temperature: are dry spells warmer by day and colder at night than wet ones
- [ ] Dry vs. wet spell temperature history: does the night-time gap grow as autumn nights get longer
- [x] Coldest weekday for days: which day of the week has the lowest average max temperature
- [x] Day/night range by weekday: which day of the week has the widest average max − min spread
- [x] Day/night range trend: is the weekly average max − min spread shrinking as autumn goes on
- [x] Sunshine by week: weekly average sun hours to see how fast the days are getting darker
- [x] Sunshine by week vs. day length: share of the astronomically possible sun hours each week
- [x] Cloudiest weekday by sunshine share (removes the day-length effect from the weekday sun ranking)
- [ ] Cloudiest weekday history: does the same weekday stay cloudiest as more weeks come in
- [x] Nights by week: weekly average min temperature to see how fast the nights are cooling
- [x] Week of the first frost-risk night (min below 3 °C) once nights keep dropping
- [x] Frost-risk nights per week (min below 3 °C) to see how fast they become common
- [x] Frost nights per week (min below 0 °C) next to the frost-risk count once frosts start
- [ ] Frost share of frost-risk nights: how often a night below 3 °C actually drops below 0 °C, per week
