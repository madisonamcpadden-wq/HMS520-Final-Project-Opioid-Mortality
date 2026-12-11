# Decisions Log

## Data
- Data pulled from the CDC VSRR API on Dec 4, 2026 (88,182 rows) and saved to `data/raw/vsrr_overdose_2026-12-04.csv`. All analysis uses this snapshot.
- The download chunk is set to `eval = FALSE` so knitting never re-downloads or overwrites the snapshot.
- December rows are used because each is the 12-month total ending in December, which equals the calendar year (2015–2025).
- Reported values (`data_value`) are used, not `predicted_value`.
- Denominator is "Number of Drug Overdose Deaths", not "Number of Deaths" (all causes).

## Locations
- US: kept as the national benchmark, but excluded from location-level summaries so it isn't counted twice.
- NY / YC: NY excludes New York City, which registers its own deaths and is reported separately as YC. Confirmed by checking that all states, DC, and YC sum to the 2015 US total (52,623); without YC the sum is 959 short. NYC is kept as its own location (TA recommendation, Dec 4). "NY" means New York outside NYC.
- PR: excluded. Adding it puts the sum 32 above the US total, so it isn't part of the US figures.
- DC: included as its own location; it registers its own deaths and isn't part of any state. Excluded when choosing a comparator, so Washington is compared with another state (decided Dec 4, before running the comparator selection).
- LA: excluded from all drug analyses and filtered out when building the analysis table. It reports only total deaths, overdose deaths, and percent with drugs specified.

## Missing values
- 289 of 1,122 heroin/synthetic values (2015–2025, states + DC + NYC(YC)) are missing: 226 "low data quality" (unknown) and 63 "suppressed (<10)" (known to be 1–9; 61 heroin, 2 synthetic).
- Seven heroin values are reported as exactly 0 (MT, ND, RI, SD, 2022–2025); CDC states these are real and not missing values. Apart from these, the smallest reported count is 10, confirming suppression covers 1–9.
- **Decision:** Missing values are never treated as zero. Suppressed values are 1-9 deaths, not 0. Low-quality values are unknown. Setting suppressed or low-quality values to 0 could understate that drug's share, and a missing heroin value set to 0 could make crossover look earlier than it was. 
- Missing-data patterns (`VIM::aggr()`): all overdose death totals (`total`) never missing; heroin missing in ~30% of location-years, synthetic in ~20%; 69% complete. When synthetic is missing, heroin almost always is too.
- **Result:** 16 locations have no missing heroin or synthetic values in any year: CT, DC, GA, IL, MA, MD, NM, NY, NYC (YC), OH, OR, SC, TN, UT, VA, WA.

## Analysis scope
- Regression on yearly trends dropped from the original proposal: the research questions are about when the shift happened, not how fast shares changed each year, so crossover timing is modeled directly with an exploratory regression of crossover time on longitude (see [Methods](#methods)).
- Timing analysis limited to the 16 locations with complete data (TA recommendation, Dec 4), because handling missing values would need methods beyond the scope of this analysis.
- Iowa ("IA") and Maine ("ME") each have one missing value (4.55%), under a 5% threshold, but are excluded to keep the rule simple: even one missing value in another location could fall at the crossover and make it hard to tell when the crossover happened. Both crossed in 2015, so including them would only add two more early locations. Only locations with zero missing values are included.
- Limitation: several large states (CA, TX, FL, PA) have substantial missing data, so the 16 locations aren't representative of the whole country.

## Comparison state 
- Rule (set before running): among states where heroin's share was higher than synthetic's in 2015, excluding US, DC and NYC, pick the one with the highest synthetic share. This gives the earliest-shifting state that still had a crossover to measure.
- **Result:** Ohio (37.3% synthetic share in 2015). Washington had the lowest share among the 10 eligible states (5.9%).
- GA, MA, SC, and TN were not eligible: synthetic involvement already equaled or exceeded heroin's in 2015, so their crossover is "2015 or earlier."
- The US total serves as the middle benchmark between an early-shifting state (Ohio) and a late-shifting one (Washington).

## Methods
- **Crossover year:** the first year `gap` (`synth_pct` minus `heroin_pct`) is positive.
- **Within-year timing (`crossover_time`):** linear interpolation between the last year heroin's share was higher and the first year synthetic's was. Estimates show order, not calendar dates.
- GA, MA, SC and TN had already crossed by 2015, so their estimate was set to 2015. Their true crossover may be earlier, so the East-West difference may be larger than measured. 
- Annual (December) totals are used instead of monthly 12-month totals, to match the missingness checks. Monthly timing is listed under [Possible extensions](#possible-extensions).
- West vs everywhere else: Census regions are too broad to compare individually. All non-western locations in this analysis are east of the Mississippi River.
- **East-to-west test:** exploratory linear regression of crossover time on state longitude (`state.center`). Longitude is the approximate geographic center of each state, from R's built-in `state.center` dataset. DC, NYC and US have no longitude, so it uses 14 states. A mixed model was considered but not used because each location has only one crossover, not several observations per location.
- Washington crude overdose death rates per 100,000 (2015–2025) added as context, using WA OFM April 1 population estimates. Washington only; VSRR provides counts, not rates.

## Possible extensions
- **Middle-shift comparison state:** add a comparison state from the middle of the 2015 ranking (e.g., Illinois). It would be chosen after seeing the results, so it would be labeled that way.
- **Include more states:** the `missing-years-by-state` check (added after the presentation) found 7 states whose only missing values are suppressed, and several western states missing only early years. The simplest first step is IA and ME (pct_missing < 5 instead of n_missing == 0): each has one suppressed heroin value in a late year (IA 2024, ME 2025), and both were already past crossover in 2015, so including them would add two more early locations without changing the East–West pattern. The heat map would need na.value = "grey85" to show the missing cells.
- **Monthly crossover:** the raw data has a rolling 12-month total for every month. Finding the first month synthetic opioids' share passed heroin's would give an actual crossover month instead of an estimate between two years, and would show whether locations cross in the same order. It would need its own missingness check on the monthly rows.
- **Death rates for all locations:** join Census population estimates to compare overdose death rates per 100,000 across locations. VSRR provides counts only.