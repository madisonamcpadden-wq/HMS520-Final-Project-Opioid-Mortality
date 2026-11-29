# HMS520-Final-Project-Proposal

**Working Title**: The Changing Role of Synthetic Opioids in US Overdose Deaths, 2015-2025: A State-Level Analysis  
**Author:** Madison McPadden  
**Course:** HMS 520 — Autumn 2026  
**Team:** Individual project  
**Format:** Option 3 — Analysis of a dataset using R  

## Background

The opioid overdose epidemic is commonly described as occurring in three waves involving prescription opioids, heroin, and synthetic opioids. However, the timing and severity of these waves have differed across states.

[Kline et al. (2024)](https://doi.org/10.1371/journal.pone.0309938) identified later increases in synthetic opioid mortality across many western states. [Mattson et al. (2021)](https://doi.org/10.15585/mmwr.mm7006a4) found that although the West had the lowest percentage of overdose deaths involving synthetic opioids in 2019 (26.4%), it experienced the largest relative increase in age-adjusted synthetic opioid mortality rates between 2018 and 2019 (67.9%).

This project will build on these findings by examining more recent data, with particular attention to Washington State.

## Project Goal and Research Questions

Examine changes in the percentage of overdose deaths involving heroin and synthetic opioids other than methadone across US states from 2015 through 2025.

- How has involvement of each drug category changed over time and across states?
- What was the first observed year in which synthetic opioid involvement exceeded heroin involvement in each state?
- How do changes in Washington compare with those in other states and the United States overall?

## Dataset and Variables

This project will use the [CDC Vital Statistics Rapid Release (VSRR) Provisional Drug Overdose Death Counts](https://data.cdc.gov/d/xkb8-kh2a) dataset, focusing on December observations representing 12-month reporting periods from 2015 through 2025 for states with sufficient available data and the United States overall.

**Indicators:**
- All drug overdose deaths
- Heroin-involved deaths (T40.1)
- Synthetic opioid-involved deaths, excluding methadone (T40.4)

**Primary outcome:** Percentage of all drug overdose deaths involving each drug category, calculated separately for heroin and synthetic opioids.

**Potential predictors:**
- Year
- State
- Drug category

## Planned Methodology

- Import, clean, filter, and reshape the dataset using R.
- Assess data completeness, identify missing or suppressed values, and establish criteria for including states and years.
- Calculate drug involvement percentages and identify first observed crossover years.
- Create visualizations comparing changes over time and across states, highlighting Washington and national trends.
- Conduct exploratory regression analyses, with the specific approach determined after examining the data.
- Interpret findings in relation to existing research and discuss data and methodological limitations.
- Document the analysis using readable, reproducible, and adaptable R code.

The GitHub repository will include all analysis scripts, visualizations, and final presentation materials.

## Project Timeline

|Dates|Planned Activities|
|---|---|
|November 28–30|Literature review and proposal|
|December 1–3|Data cleaning and wrangling|
|December 4–6|Analysis, visualization, and modeling|
|December 7–8|Interpretation and code documentation|
|December 9|Finalize presentation and repository|
|December 10|Present final project|

## References

Centers for Disease Control and Prevention, National Center for Health Statistics. (n.d.). *VSRR Provisional Drug Overdose Death Counts* [Data set]. Retrieved November 28, 2026, from [https://data.cdc.gov/d/xkb8-kh2a](https://data.cdc.gov/d/xkb8-kh2a)

Kline et al. (2024). A state-level history of opioid overdose deaths in the United States: 1999–2021. _PLOS ONE, 19_(9), e0309938. [https://doi.org/10.1371/journal.pone.0309938](https://doi.org/10.1371/journal.pone.0309938)

Mattson et al. (2021). Trends and geographic patterns in drug and synthetic opioid overdose deaths — United States, 2013–2019. _MMWR, 70_, 202–207. [https://doi.org/10.15585/mmwr.mm7006a4](https://doi.org/10.15585/mmwr.mm7006a4)