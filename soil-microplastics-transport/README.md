# Global Soil Microplastic Transport & Environmental Covariates

Data-mining and unsupervised clustering analysis of global soil microplastic records (`2005–2026`), accompanying the paper *"Data Mining and Unsupervised Clustering of Global Soil Microplastic Transport and Environmental Covariates"*.

---

## Repository Contents

```text
soil-microplastics-transport/
├── Soil_Microplastics_Analysis.xlsx   # 11-sheet Excel workbook
└── README.md                          # Project documentation and workbook guide
```

---

## Project Scope & Methodology

Compiled environmental datasets combine heterogeneous field protocols, uneven covariate reporting, and non-independent multi-sample studies. This workflow evaluates 6,197 records across 4,901 sampling sites, 297 studies, and 49 countries in Microsoft Excel:

1. **Data Preparation & Log Scaling:** Transforms corrected soil microplastic abundance to address extreme right skew, derives surface vs. subsurface depth tiers and four depth bands, flags fine vs. coarse minimum detection cutoffs, and standardizes `Study_Key` identifiers.
2. **Cohort & Within-Study Hypothesis Testing:** Compares depth strata and land-use categories (one-way ANOVA and tie-corrected Kruskal–Wallis test) across both the complete-case subset (`Clean_Subset`) and full valid cohorts, alongside paired surface-vs.-subsurface contrasts evaluated with a Wilcoxon signed-rank test.
3. **Missing-Data & Confounder Diagnostics:** Audits field completeness by depth stratum, tracks sample attrition across five filtering tiers (Tier 0 through Tier 4), and evaluates minimum particle size cutoffs and four depth bands.
4. **Deterministic $k$-Means Clustering:** Runs two-pass Lloyd k-means clustering on standardized features in `Clean_Subset`: **Model A (3D)** using depth, log abundance, and soil pH, and **Model B (5D)** adding SOC/SOM and clay percentage.

---

## Key Takeaways

- **Resolving the Depth Paradox (Simpson's Paradox):** Strict complete-case filtering shows lower subsurface abundance than surface soil, whereas pooling all valid depth-abundance records reverses the direction. Within the 43 multi-depth studies, 72.09% show lower counts deeper down. Pooled subsurface averages are inflated by fine-detection studies and by 90.4% subsurface row loss when requiring soil pH.
- **Land-Use Attrition:** Complete-case filtering drops Forest Land and Wetlands entirely, leaving Cropland and Grassland as the primary remaining groups.
- **Clustering Structure:** Model A (3D) peaks at k = 2, separating surface and deep subsoil profiles. Model B (5D) peaks at k = 5, distinguishing Acidic High-Clay and High-SOC surface clusters alongside Alkaline Sandy, Neutral Loamy, and Deep Subsoil groups.

---

## Workbook Guide (`Soil_Microplastics_Analysis.xlsx`)

| # | Sheet Name | Purpose |
| :- | :--- | :--- |
| 1 | `information` | Master dataset and helper columns. |
| 2 | `characteristics` | Companion particle-size, shape, and polymer percentage table. |
| 3 | `Clean_Subset` | Complete-case records with cleaned soil covariates, z-scores, depth-fit checks, and ranks. |
| 4 | `Full_Dataset_Analysis` | Full-cohort depth tests and 6-category land-use tests. |
| 5 | `Land_Use_Summary` | Complete-case 4-category land-use summary, ANOVA, and Kruskal–Wallis tests. |
| 6 | `Non-Parametric_Analysis` | Complete-case surface vs. subsurface rank-based comparison. |
| 7 | `Metadata_Diagnostics` | Missingness by depth, 5-tier filtering ladder, and 4 depth bands. |
| 8 | `Within_Study_Analysis` | Paired study-level surface vs. subsurface contrasts and Wilcoxon signed-rank test. |
| 9 | `Model_A_Clustering` | 3D deterministic two-pass k-means and silhouette calculations. |
| 10 | `Model_B_Clustering` | 5D deterministic two-pass k-means and silhouette calculations. |
| 11 | `Visualizations` | Charts linked to analytical summary tables. |

---

## Source Data

- **Source Dataset:** Wu, P., et al. (2026). *A global dataset of soil microplastics (2005–2026)*. Zenodo. https://doi.org/10.5281/zenodo.20806151
