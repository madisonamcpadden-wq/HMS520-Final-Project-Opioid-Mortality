# When Synthetic Opioids Overtook Heroin: Timing of the Shift in US Overdose Deaths, 2015-2025

**Author:** Madison McPadden\
**Course:** HMS 520, Autumn 2026\
**Individual Project:** Option 3 (analysis of a dataset using R)\
**Original proposal:** [proposal.md](proposal.md) (submitted November 30, 2026)\

## Project Overview
This project uses CDC provisional overdose death data to estimate when synthetic opioids (mainly fentanyl) passed heroin in the share of overdose deaths, in each location with complete data, and with a focus on Washington state. Here, the term "synthetic opioids" means the CDC category for synthetic opioids other than methadone (ICD-10 T40.4), which is mainly driven by illegally made fentanyl. 

The analysis compares two **shares** for each location and year: the percentage of all drug overdose deaths involving heroin, and the percentage of all drug overdose deaths involving synthetic opioids. One overdose death can involve multiple drugs, so the two shares can overlap. 

The central measure is the **crossover**: the point at which the share of overdose deaths involving synthetic opioids became larger than the share of overdose deaths involving heroin. 

This project compares Washington with both Ohio and the United States, and tests whether the shift reached western states later than eastern ones. 

## Background
Drug overdose deaths in the United States more than doubled from 52,623 in 2015 to a peak of 109,413 in 2022. In 2022, about 68% (74,829) of overdose deaths involved synthetic opioids. Deaths have since fallen nationwide, to 70,646 in 2025 (provisional).

In Washington, overdose deaths more than tripled, from 1,109 in 2015 to a peak of 3,512 in 2023, a year after the national peak. In 2023, about three in four (2,687) involved synthetic opioids. From 2023 to 2025, overdose deaths fell about 34% nationally but only about 15% in Washington.

The opioid epidemic is often described in three waves: prescription opioids, followed by heroin, then synthetic opioids (primarily fentanyl). The timing and impact of these waves have differed across states.

- **[Kline et al. (2024)](https://doi.org/10.1371/journal.pone.0309938)** modeled state-level opioid overdose death rates from 1999 to 2021 and found that the heroin wave began between 2010 and 2014 and the synthetic opioid wave between 2014 and 2021, depending on the state. Eastern states generally had earlier and more severe waves, while in many western states the synthetic opioid wave appeared to be in its early stages at the end of the study period.
- **[Mattson et al. (2021)](https://doi.org/10.15585/mmwr.mm7006a4)** found that synthetic opioids were involved in 51.5% of US overdose deaths in 2019. The West had the lowest share (26.4%) but the largest relative increase in age-adjusted synthetic opioid death rates from 2018 to 2019 (67.9%). Their use of the percentage of overdose deaths involving a drug is the basis for the shares used here.

This project extends that work by:
- using provisional data through 2025, after both studies ended
- comparing heroin and synthetic opioids using the same measure: their share of overdose deaths
- estimating when the crossover happened in each location with complete data
- comparing Washington directly with Ohio and the United States

The crossover marks when synthetic opioids replaced heroin as the more common of the two, a descriptive milestone in the transition from the heroin wave to the synthetic opioid wave. It does not statistically estimate the start of the synthetic opioid wave, as Kline et al. did with changepoints.

## Research questions
1. How did the percentage of overdose deaths involving heroin and synthetic opioids change from 2015 to 2025 in Washington, Ohio, and the United States?
2. When did synthetic opioid involvement first exceed heroin involvement in each location with complete data? Did western locations shift later than eastern ones?
3. How does the timing of the shift in Washington compare with Ohio, the United States, and other locations with complete data? 

## Key findings 
- **The West shifted later.** Crossover occurred around 2015-2016 in most eastern locations (except for 2017 in IL) and in 2020 in the four western locations (WA, NM, OR, UT), about 4 years later on average. 
- **Washington crossed about 4 years after Ohio and the United States.** Heroin's share in Washington stayed steady (about 26–28%) through 2019. Synthetic opioids' share rose every year and climbed fastest after crossover, reaching about three in four overdose deaths in 2023.
- **Gap was largest around 2023 in most locations.** The difference between the two shares (`gap`) was largest around 2023 in most locations and narrowed beginning in 2024-2025. 
- **States farther west generally crossed over later**, by about 1 year for every 10 degrees of longitude. However, the states form two distinct groups (East and West) rather than a gradual progression, so the findings suggest a later shift in the West rather than a steady westward spread over time. 
- **Washington's overdose death rate rose after crossover.** It was about 16 deaths per 100,000 people from 2015 to 2019 and increased each year to 44.2 in 2023. It fell to 36.6 in 2025.

These findings show when the shift happened, but do not answer why. In addition, all four western locations (WA, NM, OR, UT) crossed over in 2020, the first year of the COVID-19 pandemic, so this analysis can't separate the two. 

## Data

- **CDC VSRR Provisional Drug Overdose Death Counts** ([data.cdc.gov/d/xkb8-kh2a](https://data.cdc.gov/d/xkb8-kh2a)), downloaded December 4, 2026. The analysis uses annual (December 12-month) totals for 2015–2025 for three indicators:
    - all drug overdose deaths
    - deaths involving heroin (T40.1)
    - deaths involving synthetic opioids other than methadone (T40.4)
- **Washington Office of Financial Management (OFM) April 1 population estimates**, used only to calculate Washington's death rates: [2010–2020 intercensal estimates](https://ofm.wa.gov/data-research/population-demographics/estimates/archive/) (2015–2019) and the [April 1 official estimates, 2026 release](https://ofm.wa.gov/data-research/population-demographics/estimates/april-1-official/) (2020–2025).

Column definitions, location codes, and how missing data was handled are documented in [`data/data_dictionary.md`](data/data_dictionary.md).

## Methods
1. **Prepare the data.** 
    - Keep December 12-month totals (one per calendar year) for 2015–2025 and the three indicators listed under Data. 
    - Exclude Puerto Rico (not part of the US total) and Louisiana (no drug-specific data). 
    - Calculate each location's heroin and synthetic opioid shares, and `gap` (synthetic share minus heroin share).
2. **Choose locations.** Keep the 16 locations with no missing heroin or synthetic opioid values in any year, plus the US as a benchmark. Missing values are never treated as zero.
3. **Choose a comparison state.** Among complete states where heroin's share was still higher in 2015, pick the one with the highest synthetic opioid share (Ohio). The rule was set before reviewing results.
4. **Find the crossover.** 
    - Crossover year: the first year `gap` is positive.
    - Timing within the year: estimated by linear interpolation. This assumes `gap` changed at a steady rate between the year before crossover and the crossover year, and finds the point where it reached zero.
    - Synthetic opioids' share was already higher in 2015 in GA, MA, SC, and TN, so their estimate is set to 2015.
    - A check confirms no location's `gap` went back below zero after crossover (that is, no location returned to a higher heroin share).
5. **Compare East and West.** Compare the average crossover time of western locations (WA, NM, OR, UT) with all others, and fit an exploratory linear regression of crossover time on state longitude (14 states, excluding DC and YC (New York City)).
6. **Describe what followed.** Find the year each location's `gap` was largest and the time from crossover to that peak.
7. **Add context for Washington.** Calculate crude overdose death rates per 100,000 using Washington OFM population estimates.

Data loading and initial data checks are in [R/01_data_pull.Rmd](R/01_data_pull.Rmd). The analysis, including checks on location selection and crossover timing, is in [R/02_data_analysis.Rmd](R/02_data_analysis.Rmd). The reasoning behind each choice is in [`decisions_log.md`](decisions_log.md).

## Repository contents
```
HMS520-Final-Project-Opioid-Mortality/
├── README.md                  project overview (this file)
├── proposal.md                original project proposal
├── decisions_log.md           analysis decisions and their rationale
├── interpretation_notes.md    interpretation of results, limitations, future analysis
├── R/
│   ├── 01_data_pull.Rmd       loads and checks the data
│   └── 02_data_analysis.Rmd   builds analysis tables, estimates timing, creates figures
├── data/
│   ├── data_dictionary.md     column and code definitions
│   ├── raw/                   original data files
│   └── clean/                 results tables (CSV)
├── output/figures/            figures (PNG)
└── presentation/              final presentation slides
```

## How to reproduce
 
1. Clone the repository and open `HMS520-Final-Project-Opioid-Mortality.Rproj` in RStudio.
2. Install the required packages once (developed with R 4.6.2):
   ```r
   install.packages(c("dplyr", "tidyr", "ggplot2", "here", "VIM", "usmap"))
   ```
3. Run `R/01_data_pull.Rmd`, then `R/02_data_analysis.Rmd`.
   - Both files read the saved data in `data/raw/`, so no data is downloaded again.
   - File paths are set with the `here` package, so the project runs from any location.
4. Results are saved to `data/clean/` and figures to `output/figures/`.
 
R and package versions are recorded with `sessionInfo()` at the end of each file.

## Figures
 
| File | Description |
|---|---|
| `fig1_crossover_heatmap.png` | For each location and year, which share was higher (heroin or synthetic opioids) and by how much |
| `fig2_wa_oh_trends.png` | Heroin and synthetic opioid shares over time in Washington, Ohio, and the US |
| `fig3_crossover_longitude.png` | Estimated crossover time by state longitude, with regression line |
| `fig4_crossover_map.png` | Map of estimated crossover time by state |
| `fig5_wa_death_rates.png` | Washington's overdose death rate by year, colored by which drug had the higher share |
| `missingness.png` | Share of missing heroin, synthetic opioid, and total death values, and how often they're missing together (`02_data_analysis.Rmd`, `missingness-plot` chunk, Step 7) |
 
## Changes from the proposal
 
The [proposal](proposal.md) planned an analysis of heroin and synthetic opioid shares across states, crossover timing, comparisons with Washington, visualizations, and exploratory regression. All of these were completed, with the following changes:
 
- **Scope:** most states are missing some heroin or synthetic opioid values, so the analysis is limited to the 16 locations with complete data in every year.
- **Comparison state:** Ohio was selected using a rule set before reviewing results: among complete states where heroin's share was still higher in 2015, the one with the highest synthetic opioid share.
- **Timing within the year:** added to the crossover year so locations that crossed in the same year could be compared and crossover time could be averaged and used in the regression (see Methods).
- **Regression:** a regression on yearly trends was replaced by a regression of crossover time on longitude, because the research questions focus on timing.
- **Additions:** a US map of crossover timing, the time from crossover to the largest difference between shares, and Washington death rates for context.
 
Each decision and its rationale is recorded in [`decisions_log.md`](decisions_log.md).
 
## Possible extensions
 
- **Include more states:** since 2020, every case where heroin was the only missing value (53 in all) was a suppressed count, not low-quality data. States missing only late, suppressed heroin values, such as Iowa and Maine, could be added. Code to list each state's missing years is in the `missing-years-by-state` chunk of [R/02_data_analysis.Rmd](R/02_data_analysis.Rmd)..
- **Monthly timing:** the data include 12-month totals for every month, which could help identify the month of crossover.
- **Speed of the shift:** compare how quickly synthetic opioids' share rose after crossover across all locations.
- **Death rates for all locations:** add population data to compare death rates, not only shares.
- **Stimulants:** add deaths involving psychostimulants such as methamphetamine to help explain the decline after 2023.
- **Different comparison state:** edit the selection rule in the `choose-comparison-state` chunk of [R/02_data_analysis.Rmd](R/02_data_analysis.Rmd).
 
## Limitations
 
- CDC counts are provisional and may change, especially for 2025.
- Heroin is likely undercounted on death certificates, because it breaks down into morphine quickly and heroin-specific markers are often not detected ([Public Health Reports](https://journals.sagepub.com/doi/full/10.1177/0033354919878429); [AJPH](https://pmc.ncbi.nlm.nih.gov/articles/PMC5944879)).
- One death can involve both drugs, so the two shares overlap, and shares are not population-based death rates.
- Only 16 locations have complete data, leaving much of the central US unrepresented.
- Annual totals cannot identify the exact month of crossover.
- All four western locations crossed over in 2020, the first year of the COVID-19 pandemic, so the later western shift can't be separated from effects of the pandemic. 

## References
 
- Centers for Disease Control and Prevention, National Center for Health Statistics. *VSRR Provisional Drug Overdose Death Counts* [Data set]. [https://data.cdc.gov/d/xkb8-kh2a](https://data.cdc.gov/d/xkb8-kh2a). Downloaded December 4, 2026.
- Horon, I. L., Singal, P., Fowler, D. R., & Sharfstein, J. M. (2018). Standard death certificates versus enhanced surveillance to identify heroin overdose–related deaths. **American Journal of Public Health**, 108(6), 777–781. [https://doi.org/10.2105/AJPH.2018.304385](https://doi.org/10.2105/AJPH.2018.304385)
- Kline, D., Hepler, S. A., Krawczyk, N., Rivera-Aguirre, A., Waller, L. A., & Cerdá, M. (2024). A state-level history of opioid overdose deaths in the United States: 1999–2021. *PLOS ONE, 19*(9), e0309938. [https://doi.org/10.1371/journal.pone.0309938](https://doi.org/10.1371/journal.pone.0309938)
- Mattson, C. L., Tanz, L. J., Quinn, K., Kariisa, M., Patel, P., & Davis, N. L. (2021). Trends and geographic patterns in drug and synthetic opioid overdose deaths — United States, 2013–2019. *MMWR, 70*, 202–207. [https://doi.org/10.15585/mmwr.mm7006a4](https://doi.org/10.15585/mmwr.mm7006a4)
- Washington State Office of Financial Management. April 1 official population estimates (2026 release) and 2010–2020 intercensal estimates.
- Walley, A. Y., Bernson, D., Larochelle, M. R., Green, T. C., Young, L., & Land, T. (2019). The contribution of prescribed and illicit opioids to fatal overdoses in Massachusetts, 2013–2015. *Public Health Reports, 134*(6), 667–674. [https://doi.org/10.1177/0033354919878429](https://doi.org/10.1177/0033354919878429)
