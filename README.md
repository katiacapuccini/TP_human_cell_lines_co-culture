# TP_human_cell_lines_co-culture
Analysis of Treponema pallidum growth dynamics across multiple host cell systems and strains. Includes mixed-effects modelling, non-parametric testing, and time-course visualisation of attached vs floating fractions. Reproducible R pipelines for statistical analysis and figure generation.

---

## Data

The `Data/` folder contains raw and processed datasets used throughout the analysis:

- Cell line growth experiments (supporting and non-supporting systems)
- Planktonic vs attached fraction measurements
- Strain comparison datasets (SS14, Nichols)
- Time-course measurements across multiple days/weeks

---

##  Analysis workflow

The analysis is organised into modular R Markdown scripts:

### `01_growth_motility_yield_analysis.Rmd` --> contains code for Figure 1 and Supplementary Figure 2
- Data import and cleaning
- Reshaping from wide to long format
- Standardisation of cell line and strain labels

### `02_supporting_vs_non_supporting_cell_lines.Rmd` --> contains code for Figure 2
- Time-course analysis of *T. pallidum* growth
- Calculation of means, standard errors, and scaled abundance
- Initial visualisation of growth dynamics

### `03_planktonic_fraction_analysis.Rmd` --> contains code for Supplementary Figure 3
- Comparison of attached vs planktonic fractions
- Wilcoxon tests across time points
- Statistical annotation of plots

### `03_strain_growth_comparison.Rmd` --> contains code for Supplementary Figure 4
- Comparison of SS14 vs Nichols strain growth dynamics
- Log-transformed growth modelling
- Mixed linear or linear modelling across time

---


## Requirements

- R ≥ 4.0
- tidyverse
- ggplot2
- lme4
- emmeans
- rstatix
- patchwork


