# Data Dictionary

## Source

- **Dataset:** CDC National Center for Health Statistics, *VSRR Provisional Drug Overdose Death Counts* ([data.cdc.gov/d/xkb8-kh2a](https://data.cdc.gov/d/xkb8-kh2a))
    - **Snapshot:** pulled December 4, 2026; saved as `data/raw/vsrr_overdose_2026-12-04.csv` (88,182 rows). All analysis uses this file.
    - **Counts are provisional** and assigned by place of death (occurrence), not residence. The most recent year (2025) is the most likely to change as data are finalized.
- **Population (Washington only):** Washington Office of Financial Management (OFM) April 1 population estimates, used for crude death rates in `wa_rates.csv`
    - 2015–2019: [2010–2020 intercensal estimates](https://ofm.wa.gov/data-research/population-demographics/estimates/archive/), saved as `data/raw/ofm_april1_pop_2010_2020_intercensal.xlsx`
    - 2020–2025: [April 1 official estimates, 2026 release](https://ofm.wa.gov/data-research/population-demographics/estimates/april-1-official/), saved as `data/raw/ofm_april1_pop_2020_2026.xlsx`

## Raw data: columns used

| Column | Meaning |
|---|---|
| `state` | Two-letter location code (see Location codes below) |
| `year` | Calendar year |
| `month` | Month name. Each row is a 12-month total ending in that month; only **December** rows are used, so each value equals the calendar-year total. |
| `indicator` | What is being counted (see Indicators below) |
| `data_value` | Reported count. `NA` when suppressed or not shown due to low data quality. |
| `footnote` | Explains why a value is missing ("Data suppressed (<10)" or "Data not shown due to low data quality") |

Columns not used: `period`, `percent_complete`, `percent_pending_investigation`, `state_name`, `footnote_symbol`, `predicted_value` (reported values are used, not predicted values).

## Indicators used

| Short name in code | Indicator label in data |
|---|---|
| `ind_total` / `total` | Number of Drug Overdose Deaths |
| `ind_heroin` / `heroin` | Heroin (T40.1) |
| `ind_synth` / `synth` | Synthetic opioids, excl. methadone (T40.4) |

T40.1 and T40.4 are ICD-10 codes for drugs listed on the death certificate. One death can involve more than one drug, so it can be counted under both heroin and synthetic opioids.

## Location codes

| Code | Meaning |
|---|---|
| Two-letter state codes | US states (e.g. `WA`, `OH`) |
| `DC` | District of Columbia (its own location) |
| `NY` | New York State **excluding** New York City |
| `YC` | New York City (registers its own deaths; reported separately from `NY`) |
| `US` | National total (50 states, DC and NYC; excludes Puerto Rico). Used as a benchmark. |
| `PR` | Puerto Rico — excluded (not part of the US total) |
| `LA` | Louisiana — excluded (no drug-specific data) |

## Missing values

- **Suppressed:** the count was 1–9 and hidden for privacy. The true value is known to be small but not zero.
- **Low data quality:** the count was not shown; the true value is unknown.
- Missing values are never treated as zero. The analysis uses only the 16 locations with no missing heroin or synthetic opioid values in any year (2015–2025).

---

## Clean files (`data/clean/`)

All created by `R/02_data_analysis.Rmd` (Step 11).

### `analysis_table.csv`

The main analysis dataset: 16 complete locations plus `US`, 2015–2025 (187 rows, one per location and year).

| Column | Meaning |
|---|---|
| `state` | Location code |
| `year` | Calendar year |
| `total` | All drug overdose deaths |
| `heroin` | Overdose deaths involving heroin |
| `synth` | Overdose deaths involving synthetic opioids (excl. methadone) |
| `heroin_pct` | `heroin / total × 100` — % of all overdose deaths involving heroin |
| `synth_pct` | `synth / total × 100` — % of all overdose deaths involving synthetic opioids |
| `gap` | `synth_pct − heroin_pct`, in percentage points. Negative = heroin's share higher; positive = synthetic opioids' share higher. |

`heroin_pct` and `synth_pct` can add to more than their combined share of deaths, because one death can involve both.

### `crossover_estimates.csv`

One row per location (17 rows: 16 locations plus `US`), sorted from earliest to latest crossover.

| Column | Meaning |
|---|---|
| `state` | Location code |
| `year_after` | First year `gap` was positive (synthetic opioids' share higher) |
| `gap_after` | `gap` in `year_after` |
| `year_before` | Last year `gap` was negative (heroin's share higher). `NA` for GA, MA, SC, TN, which were already past crossover in 2015. |
| `gap_before` | `gap` in `year_before` |
| `crossover_time` | Estimated point where `gap` crossed 0, by linear interpolation between `year_before` and `year_after`. Shows order, not a calendar date. Set to 2015 for GA, MA, SC, TN (true crossover may be earlier). |
| `first_synth_year` | Crossover year: first year `gap` > 0 (same as `year_after`) |
| `region` | Census region (`Northeast`, `Midwest`, `South`, `West`). DC = South, YC = Northeast. `NA` for `US`. |
| `west` | `TRUE` for western locations (NM, OR, UT, WA); `FALSE` otherwise; `NA` for `US` |

### `time_to_peak_gap.csv`

One row per location (17 rows), sorted by `years_to_peak_gap`.

| Column | Meaning |
|---|---|
| `state` | Location code |
| `west` | `TRUE` for western locations |
| `crossover_time` | As above |
| `peak_gap_year` | Year `gap` was largest |
| `years_to_peak_gap` | `peak_gap_year − crossover_time`: time from crossover to the largest `gap`. Measures time to peak gap, not speed of rise. For GA, MA, SC, and TN, this may be an underestimate. |
| `peak_gap` | Largest `gap` value (percentage points) |

### `wa_rates.csv`

Washington's crude overdose death rate, 2015–2025 (11 rows).

| Column | Meaning |
|---|---|
| `year` | Calendar year |
| `total` | All drug overdose deaths in Washington (VSRR) |
| `population` | Washington population, OFM April 1 estimate |
| `rate_per_100k` | `total / population × 100,000`. Crude rate, not age-adjusted (VSRR has no deaths by age). |

### `comparator_ranking.csv`

Shows how the comparison state was chosen (10 rows). Eligible states: complete data, heroin count higher than synthetic opioids in 2015, excluding `US`, `DC` and `YC`. Sorted by 2015 synthetic opioid share, highest first; the top state (Ohio) is the comparator.

| Column | Meaning |
|---|---|
| `state` | State code |
| `heroin` | 2015 overdose deaths involving heroin |
| `synth` | 2015 overdose deaths involving synthetic opioids |
| `synth_pct` | 2015 % of all overdose deaths involving synthetic opioids |

### `missing_by_location.csv`

Shows how the 16 complete locations were chosen (51 rows: states, DC and YC; excludes `US`, `PR`, `LA`). Sorted by `pct_missing`.

| Column | Meaning |
|---|---|
| `state` | Location code |
| `heroin_missing` | Number of years (of 11) with heroin missing |
| `synth_missing` | Number of years (of 11) with synthetic opioids missing |
| `n_missing` | `heroin_missing + synth_missing` |
| `pct_missing` | `n_missing / 22 × 100` (22 = 11 years × 2 drugs) |

### `missing_years_by_state.csv`

Added after the presentation. One row per location with any missing heroin or synthetic opioid value (35 rows; excludes `US`, `PR`, `LA`), sorted by `n_low_quality`. Counts location-years, not values.

| Column | Meaning |
|---|---|
| `state` | Location code |
| `missing_years` | Years with heroin or synthetic opioids missing |
| `n_suppressed` | Missing location-years where at least one value was suppressed (1–9 deaths) |
| `n_low_quality` | Missing location-years where values were not shown due to low data quality |