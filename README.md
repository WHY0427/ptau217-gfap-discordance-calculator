# p-tau217–GFAP Discordance Score Calculator

[Open the calculator](https://why0427.github.io/ptau217-gfap-discordance-calculator/). The 2026-12-24 model version reproduces the quadratic p-tau217–GFAP discordance score used in the revised manuscript. Earlier calculator versions used linear models.

## Input scales

- **CHASE.** Enter the original Inspirer DX plasma p-tau217 and GFAP concentrations in pg/mL. The calculator applies log₂ to both values.
- **ADNI.** Enter the NPQ values for pTau-217 and GFAP from the NULISAseq CNS Disease Panel 120 as supplied. NPQ is already on the log₂ scale.
- Use age in years, sex, and cognitive status (CN or MCI) at baseline.

## Score calculation

The manuscript fitted separate quadratic Tukey bisquare models in CHASE (n = 1,006) and ADNI (n = 1,053). Each model estimates GFAP from centered p-tau217, its square, age, sex, and baseline cognitive status. Female sex and CN are the reference categories.

The calculator uses the fitted model and the fixed residual mean and sample standard deviation for the selected cohort. The score equals the observed minus expected GFAP residual, minus the cohort residual mean, divided by the cohort residual standard deviation. This calculation stays on the fitted model scale. The expected CHASE GFAP value is displayed in pg/mL after back-transformation.

## Intended use

The score is a continuous research measure calibrated to the cohort and assay. Use this version to reproduce scores from the revised manuscript. Calculations run locally in the browser.
