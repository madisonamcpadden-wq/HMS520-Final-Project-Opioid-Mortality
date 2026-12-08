# HMS520 Final Project - Interpretation Notes

## Research questions 
1. How did the percentage of overdose deaths involving heroin and synthetic opioids change from 2015 to 2025 in Washington, Ohio, and the United States?
2. When did synthetic opioid involvement first exceed heroin involvement in each location with complete data, and did western locations shift later than eastern ones?
3. How does the timing of this shift in Washington compare with Ohio, the United States, and the other locations with complete data?

Changes from the proposal are listed in README.

## Crossover results
- Every western location (NM, OR, UT, WA) crossed in 2020. Every other location crossed by 2017.
- WA crossed four years after OH and the US.
- Within-year estimates (`crossover_time`, earliest to latest)
    - GA, MA, SC, TN (2015 or earlier)
    - MD 2015.14
    - OH 2015.26
    - NY 2015.33
    - VA 2015.33
    - US 2015.51
    - CT 2015.82
    - YC 2015.99
    - DC 2015.99
    - IL 2016.78
    - **WA 2019.07**
    - NM 2019.22
    - OR 2019.67
    - UT 2019.81
- **Caveats:**
    - 2020 is also the first year of COVID, when overdose deaths rose sharply. These data alone can't separate the two.
    - GA, MA, SC and TN had already crossed by 2015, so their real crossover may be earlier, and the East-West difference may be larger than measured. 
    - The within-year estimates assume a straight line between annual totals. They show order, not calendar dates.
- Washington's crude overdose death rate was flat (about 16 per 100,000) in 2015–2019 and rose every year after crossover to 44.2 in 2023. The timing lines up, but 2020 was also the first COVID year, so these data can't show cause.

## East-to-west spread
- **Hypothesis**: synthetic opioids (mainly fentanyl) replaced heroin in eastern states first and reached western states later. This comes from my practice experience in Washington and is supported by the literature.
- **Literature:**
    - Kline et al. (2024) found that the synthetic opioid wave was still in its early stages in 2021 in many western states,
    - Mattson et al. (2021) found the West had the lowest share of overdose deaths involving synthetic opioids in 2019 (26.4%), but the largest relative increase in age-adjusted synthetic opioid death rates from 2018 to 2019 (67.9%).
- **Early sign in this data**: in 2015, synthetic opioids were a much smaller share of overdose deaths in western states (WA 5.9%, OR 6.6%, NM 8.3%, UT 9.7%) than in Ohio (37.3%).
- **How it's tested:** crossover time for each complete location (Step 8), the average difference between western and other locations, the heat map sorted by crossover, and an exploratory linear regression of crossover time on state longitude.
- **Results:** western locations reached crossover about 4 years later on average (2019.4 vs 2015.5). The longitude regression gives about 1 year later per 10 degrees west (R² = 0.87).
- **Time to peak gap:** Western locations crossed about four years later (crossover year 2020) but reached their peak gap around 2023 like most others, so their time from crossover to peak gap was shorter. In WA and OH, the rise right after crossover looks similarly steep; OH then kept rising slowly for longer. Figure 2 only shows WA, OH, and US, so whether other locations follow the same pattern isn't tested in this analysis. 
- **Within the West:** WA and OR crossed a few months before UT. One possible explanation, not tested here: larger drug markets or major transport routes on the coast may have received fentanyl sooner. With only four western states, this is an observation, not a finding.
- **Caveats:**
    - Only four western locations have complete data, and several large states (including CA) are excluded, so the West is thinly represented.
    - With just 14 states, the regression is descriptive, not proof.
    - The states fall into two groups, East and West, with only IL in between, so the regression supports that the West was later, but can't show a steady westward spread. 
    - Longitude is a rough stand-in for "east vs west"; drug supply routes don't follow longitude exactly.
    
## Recent decline (2024–2025)
- After 2023, overdose deaths fell sharply. In the US, all overdose deaths fell about 34% from 2023 to 2025, while synthetic-involved deaths fell about 48%, so synthetic opioids' share dropped from 69% to 54%.
- This shows as lighter 2024–2025 tiles in many locations in Figure 1.
- What the remaining deaths involved (e.g., stimulants without fentanyl) isn't tested here.
- 2025 counts are the most provisional and may rise.

## Heroin decline and undercounting
- Heroin involvement has fallen to very low levels in recent years as fentanyl has replaced it in the drug supply ([KFF](https://kff.org/6bd0d3c)). In this data, heroin-involved deaths are reported as 0 in four states (MT, ND, RI, and SD, none of which are among the 16 analysis locations) and only 10 in Oregon by 2025.
- What this means for the analysis:
    - The crossover is a one-time transition. After it, the `gap` mostly reflects rising synthetic involvement, not changes in heroin.
    - Small heroin counts are noisy, and more are suppressed (1–9 deaths), so heroin percentages in later years are less precise. Heroin-only missing values in later years are suppressed values, not poor data quality.
    - Heroin is likely undercounted on death certificates, because it breaks down into morphine quickly and heroin-specific markers are often not detected ([Public Health Reports](https://journals.sagepub.com/doi/full/10.1177/0033354919878429); [AJPH](https://pmc.ncbi.nlm.nih.gov/articles/PMC5944879)). If heroin involvement was undercounted, crossovers may actually come somewhat later than estimated.
    
## Future analysis
- **Adding incomplete states:** many may be missing data only in recent years because heroin fell below 10 deaths (suppressed), as with IA (2024) and ME (2025). If a state's only missing values are suppressed heroin values after its crossover, it's still possible to tell when the crossover happened. Since 2020, all 53 cases where heroin was the only missing value were suppressed counts, not low-quality data (see `check-heroin-only-missing` in [`02_data_analysis.Rmd`](R/02_data_analysis.Rmd)).
    - Next step: list each state's missing years and type (suppressed vs low quality). States with only late, suppressed missing values could be added in a sensitivity analysis, widening coverage beyond the 16 complete locations.
    - Missing values flagged as low data quality, especially in early years near a crossover, would still need methods beyond this analysis, because the true value is unknown.

Code to try later (lists each state's missing years and type):

```r
missing_years <- annual_wide %>%
  filter(state != "US", is.na(heroin) | is.na(synth)) %>%
  mutate(type = ifelse(suppressed_heroin | suppressed_synth, "suppressed", "low quality")) %>%
  group_by(state) %>%
  summarise(missing_years = paste(sort(unique(year)), collapse = ", "),
            n_suppressed  = sum(type == "suppressed"),
            n_low_quality = sum(type == "low quality")) %>%
  arrange(n_low_quality)

print(missing_years, n = Inf)
```
    
- **Monthly crossover:** the raw data has rolling 12-month totals for every month. Finding the first month synthetic opioids' share passed heroin's would give actual crossover months instead of within-year estimates.
- **Speed of rise:** compare how fast synthetic opioids' share rose after crossover across all 16 locations (e.g., years from crossover until `gap` reached 50), to test whether the WA vs OH pattern holds more broadly.
- **Stimulants:** check the psychostimulants indicator (T43.6) to see whether stimulant-involved deaths without fentanyl explain part of synthetic opioids' falling share in 2024–2025. It would need its own missingness check.