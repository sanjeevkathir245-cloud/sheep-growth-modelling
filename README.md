# Sheep Growth Modelling: Industry WIL Project (Python)

**Work Integrated Learning (WIL) project** for **MATH2191 Applied Research Project**, Master of Analytics, RMIT University (2026). It used real live-weight records supplied by the **Australian Sheep Improvement Program (ASIP)**.

> This repo is a project summary only. The dataset belongs to the industry partner and is not published here.

## Problem
Breeders need to know how sheep grow from birth to maturity, and which growth traits can be improved through breeding (sire selection) rather than management.

## Data
Live-weight records for **1,425 Australian sheep** (713 ewes and 712 wethers), measured at several ages.

## My role
I **co-coordinated the 4-person team** and was responsible for **data cleaning, preprocessing and growth-model implementation**.

## Approach
- Cleaned and prepared the longitudinal weight-age data.
- Fitted **4 non-linear growth models**: Brody, Von Bertalanffy, Logistic and Gompertz.
- Compared them using **R², AIC, BIC and RMSE**, separately for ewes and wethers.
- Estimated **heritability** of growth traits: weight at 100 days (W100), average daily gain from day 42 to 100 (ADG42_100), mature weight (A), growth rate (K) and time to 50% of mature weight (T50).

## Key findings
- Wethers gained about **20.0 kg** on average, compared with **8.9 kg** for ewes, so growth targets should be set separately for each sex.
- **Brody** fitted ewes best (R² 0.80, RMSE 3.87) and **Von Bertalanffy** fitted wethers best (R² 0.85). No single model is optimal for every group.
- **W100 and ADG42_100 had the highest heritability**, making them the best targets for breeding selection. Mature weight, K and T50 were influenced more by environment.

## Recommendations
- Prioritise W100 and ADG42_100 in sire-selection programs.
- Use regular weighing plus growth-curve modelling to forecast weight development and identify superior breeding animals.

## Tools
Python (non-linear least squares fitting), model comparison (R², AIC, BIC, RMSE), genetic parameter analysis, report writing and stakeholder presentation.

## Team
Sanjeev Kathir Akilan, Kong Hung Li, Sanjay Asula and Animesh Tyagi. Academic supervisor: Dr Shuwen Hu, RMIT University.
