# Danovaro vs. Halpern Cumulative Impact Audit

Reanalysis supporting a response to:

> Danovaro et al. (2025) "Assessing the success of marine ecosystem restoration using meta-analysis." *Nature Communications* 16:3062. https://doi.org/10.1038/s41467-025-57440-2

## What this repository contains

| File | Description |
|------|-------------|
| `halpern_extraction_v2.Rmd` | Full analysis — data extraction, diagnostics, figures, regression, power analysis |
| `dataset_PRD.xlsx` | Danovaro et al. (2025) Supplementary Dataset 1 (restoration sites, reported cumulative impact values) |
| `halpern_extraction_results.csv` | Extracted Halpern raster values at each restoration site (output of the Rmd) |

## Core question

Do zero-coded cumulative impact values in Danovaro et al. represent genuine low-impact sites, or extraction errors arising from land/NA placement in the Halpern raster?

## Data sources

- **Danovaro et al. (2025)** — Supplementary Dataset 1, *Nature Communications* 16:3062
- **Halpern et al. (2015)** — Global cumulative human impact raster, *Nature Communications* 6:7615. KNB repository: https://doi.org/10.5063/F19Z92TW (Package 5: all 19 stressors, 2013). **Not included here due to file size — download directly from KNB.**

## How to run

1. Download the Halpern raster (`global_cumul_impact_2013_all_layers.tif`) from the KNB link above and place it in the same directory.
2. Install R packages:
```r
install.packages(c("terra", "readxl", "dplyr", "tidyr", "ggplot2", "sf",
                   "tidyterra", "maps", "scales", "pwr", "ggspatial", "patchwork"))
```
3. Knit `halpern_extraction_v2.Rmd` in RStudio, or run:
```r
rmarkdown::render("halpern_extraction_v2.Rmd")
```

## Key finding

A substantial proportion of sites coded as cumulative impact = 0 in Danovaro et al. return non-zero values in the Halpern 2015 raster under both exact-cell and bilinear interpolation extraction. Map diagnostics confirm many of these sites fall on land or raster NA cells, indicating georeferencing or extraction error rather than genuinely low human impact.

## Citation

If you use this code or data, please cite both the original papers above and this repository.
