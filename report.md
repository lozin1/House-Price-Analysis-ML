# Capstone Project Report
**Course:** ML Foundations Bootcamp
**Author:** Ahmed Rami AlGhamdi
**Dataset:** Ames Housing — `AmesHousing.csv`
**Target:** `SalePrice`
**Date:** 2026

---

## 1. Introduction

This project analyses the **Ames Housing dataset** — 2,930 residential property sales
in Ames, Iowa, with 82 features covering lot characteristics, building quality, room counts,
neighbourhood, and sale details.

**Central question:** *Which features most strongly predict a home's sale price,
and what patterns emerge when we explore the data visually?*

The pipeline covers three phases: cleaning messy raw data, engineering new informative
features, and visualising patterns to draw actionable insights.

---

## 2. Cleaning Summary

| Problem | Columns Affected | Fix Applied |
|---|---|---|
| Categorical NAs meaning "None" | Pool QC, Fireplace Qu, Alley, Garage Type, Bsmt Qual, +9 | Filled with string `'None'` |
| Numeric NAs meaning zero | Mas Vnr Area, Garage Area, Bsmt SF columns | Filled with `0` |
| Lot Frontage NAs (486 rows) | Lot Frontage | Filled with median per Neighbourhood |
| Wrong dtype — MS SubClass | Integer → category code | Cast to `str` |
| Wrong dtype — Mo Sold | Integer month → category | Cast to `str` |
| Outliers in SalePrice | SalePrice | Capped at 99th percentile (~$446k) |
| Electrical (1 missing) | Electrical | Filled with mode (`SBrkr`) |
| Duplicate rows | All columns | Checked — none found |

After cleaning: **2,930 rows, 82 columns**, zero nulls in critical columns.
All steps are wrapped in a reusable `clean_data()` function with 3 automated validation checks.

---

## 3. Feature Engineering Summary

| Feature | Type | Why It's Useful |
|---|---|---|
| `Zone_*` (one-hot) | Encoding | Zoning affects land use and price ceiling |
| `SaleCond_*` (one-hot) | Encoding | Sale condition affects price comparability |
| `Kitchen Qual Enc` | Ordinal (0–5) | Clear order: Po < Fa < TA < Gd < Ex |
| `Lot Area Scaled`, `Gr Liv Area Scaled` | Standard Scaling | Brings features to comparable scale |
| `Price_Per_SqFt` | Domain ratio | Normalises price by size; reveals value efficiency |
| `Total_Baths` | Domain aggregate | Combines 4 bath columns into one buyer metric |
| `Qual_x_Area` | Interaction term | Quality × area captures the "luxury premium" |
| `Lot Area Log` | Log transform | Reduces right skew in lot area |
| `Age Group` | Binning | Groups Year Built into 5 intuitive categories |

Highly correlated pairs (r > 0.95) were identified and one column per pair was dropped.

---

## 4. Key Findings

### Finding 1 — Quality is the strongest predictor of price

The correlation heatmap shows `Overall Qual` as the top feature (r ≈ 0.80).
Each step up the quality scale adds roughly **$20k–$40k** to the median price.
The engineered `Qual_x_Area` interaction ranks even higher, confirming that quality
amplifies the value of square footage.

### Finding 2 — Neighbourhood creates a 2–3× price gap

Average sale prices by neighbourhood range from ~$85k to over $300k.
This gap is not fully explained by size — it reflects school districts,
amenities, and prestige. Any model must include neighbourhood as a feature.

### Finding 3 — High-quality homes dominate above-median prices

**~98.6% of homes rated Overall Quality ≥ 8 exceed the overall median price.**
Quality rating alone is a reliable screening criterion for identifying above-median properties.

---

## 5. What I Would Do Next

1. **Build a regression model** — try Linear Regression and Random Forest to predict `SalePrice`
2. **Log-transform SalePrice** as the target — the right skew would reduce RMSE
3. **Encode remaining categoricals** — `Neighborhood`, `Exterior 1st`, and others
4. **Cross-validate** — use k-fold CV for a robust RMSE estimate
