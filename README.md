# Choose Your Own Hypothesis: Predator Fish Invasion on a Riverine Food Web Data Set

## Overview
The dataset used in this project comes from the U.S. Geological Survey (USGS). It focuses on the Susquehanna River in Pennsylvania and examines the presence of invasive Flathead Catfish and their relationship with the river's food web.

#### Purpose
This hypothesis will focus on the relationship between the presence of invasive Flathead Catfish and nitrogen isotope values in Channel Catfish.

## Dataset
* **Source:** [U.S. Geological Survey (USGS) Susquehanna River food web stable isotope dataset](https://www.sciencebase.gov/catalog/item/672b8474d34e16b32e738096) (`sia.dat`)
* **Time Period:** Summer 2022–2023
* **Target Species:** Channel Catfish
* **Grouping Variable:** Flathead Catfish presence (`Y` = present, `N` = absent)
* **Primary Metric:** $\delta^{15}\text{N}$ (stable nitrogen isotope ratio)

## Methodology
Because ecological stable isotope data can exhibit skewness and tail behavior, the analysis evaluates both central tendency metrics using resampling methods (`Y` minus `N`):
1. **Bootstrap Resampling (95% Confidence Intervals):** Estimates uncertainty around both the difference in medians and the difference in means without assuming normality.
2. **Permutation Testing:** Evaluates the null hypothesis of no difference in $\delta^{15}\text{N}$ distributions between `Y` and `N` sites.
3. **BS Audit:** A structured five-step critical review assessing data integrity, metric sensitivity, ecological confounders, magnitude plausibility, and confirmation bias.

## Key Results
* **Two-sided Permutation:** `0.0989` (fails to reject the null hypothesis)
* **Median Difference (`Y` minus `N`):** `0.3800` (95% bootstrap CI: `[0.2000, 0.6000]`)
* **Mean Difference (`Y` minus `N`):** `0.2376` (95% bootstrap CI: `[-0.0462, 0.5019]`)

While the median difference is strictly positive (`0.2000` to `0.6000` units higher at `Y` sites), the mean difference is smaller (`0.2376`) and its 95% confidence interval crosses zero, indicating a modest and somewhat metric-sensitive shift.


## Additional Resources Used
[Forest Service USDA - Food Web Perspectives and Methods For Riverine Fish Conservation](https://research.fs.usda.gov/treesearch/64601)

[NCBI - Trophic Enrichment Factors of Carbon and Nitrogen Isotopic Ratios](https://pmc.ncbi.nlm.nih.gov/articles/PMC8495318/)