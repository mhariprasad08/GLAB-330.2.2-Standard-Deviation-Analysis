# GLAB 330.2.2 — Standard Deviation Analysis

**Author:** Michael Hariprasad  
**Date:** December 16, 2026  
**Dataset:** Monthly Books Read by Learners ($X$, $N = 8$)  
**Tool:** Microsoft Excel  

## Overview
This project calculates the **population variance ($\sigma^2$)** and **population standard deviation ($\sigma$)** for the number of books read across eight learners ($X = [2, 4, 4, 4, 5, 5, 7, 9]$) around a mean ($\mu$) of **5 books**.

## Methodology
1. **Deviation ($X - \mu$):** Subtracted the mean (`5`) from each learner's books read (`X`), confirming that the deviations sum to `0`.
2. **Squared Deviation ($(X - \mu)^2$):** Squared each deviation to eliminate negative values and emphasize larger differences from the mean, summing to **32**.
3. **Population Variance ($\sigma^2$):** Divided the sum of squared deviations (`32`) by the full population size (`8`), resulting in **4**.
4. **Population Standard Deviation ($\sigma$):** Took the square root of the population variance ($\sqrt{4}$), resulting in **2**.

*Note on Formulas & Population vs. Sample:* Live table calculations use structured Excel Table references (`Table2[@...]`), while the formula display column shows cell-coordinate equivalents (e.g., `=(B5-C5)^2`) for quick scanning. Because the dataset covers all 8 learners ($N = 8$), population formulas ($\sigma^2$ and $\sigma$) are used rather than sample formulas.

## Summary Results

| Metric | Value | Notes / Formula Logic |
| :--- | :---: | :--- |
| **Count ($N$)** | 8 | Total learners in dataset (`B5:B12`) |
| **Mean ($\mu$)** | 5 | Average books read (`40 / 8`) |
| **Sum of Squared Deviations** | 32 | Sum of `(X - μ)²` across all 8 learners |
| **Population Variance ($\sigma^2$)** | 4 | `32 / 8` |
| **Population Standard Deviation ($\sigma$)** | 2 | `√4` |

**Key Takeaway:** The population standard deviation ($\sigma$) for the number of books read is **2 books**, with a mean ($\mu$) of **5 books** across all 8 learners. This means that, on average, each learner's number of books read deviates from the mean by 2 books.

## Repository Contents
* `GLAB_330.2.2_Standard_Deviation.xlsx` — Completed Excel workbook with data table, formula documentation, summary statistics, and notes.
* `README.md` — Project overview, methodology, and summary findings.
