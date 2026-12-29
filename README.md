# District-level WASH vulnerability in Bangladesh

A clustering analysis of water, sanitation and hygiene (WASH) services across the 64 districts of Bangladesh, using the 2019 Multiple Indicator Cluster Survey (MICS).

B.S. project in Applied Statistics, Institute of Statistical Research and Training (ISRT), University of Dhaka, March 2026. Supervised by Nasrin Lipi, Assistant Professor.

[Read the report](Project_report_Doha.pdf) · [R Markdown source](analysis.Rmd) · [Knitted output](analysis.pdf)

<p align="center">
  <img src="figures/wash-map.png" width="480" alt="Map of Bangladesh by district. Vulnerable districts concentrate along the southern coast, the south-east and the north-centre; relatively secure districts are mostly in the north-west and centre-west.">
</p>

## Findings

- Two groups describe the districts well. Among solutions with two or more clusters, the Gap statistic with the 1-SE rule selects k = 2. If a single cluster is allowed, the rule prefers k = 1, so the split is a modelling choice, as the report explains in its limitations.
- With fuzzy C-means and a 0.10 threshold, 28 districts are vulnerable, 33 are relatively secure, and 3 are transitional: Narayanganj, Rajshahi and Shariatpur.
- K-means and fuzzy C-means agree closely. Ward's method agrees less.

| Methods compared | Adjusted Rand index | Normalized mutual information |
| :-- | --: | --: |
| K-means and fuzzy C-means | 0.94 | 0.90 |
| Ward and K-means | 0.71 | 0.68 |
| Ward and fuzzy C-means | 0.65 | 0.63 |

District averages vary widely:

| Indicator (% of households) | Mean | Lowest district | Highest district |
| :-- | --: | --: | --: |
| Improved drinking water | 74.8 | 31.3 | 99.1 |
| Improved sanitation | 62.0 | 39.6 | 86.0 |
| Basic handwashing facility | 55.0 | 27.8 | 86.8 |
| All three combined | 32.5 | 11.0 | 60.1 |

These results describe the 2019 survey period and depend on the indicators chosen.

## Reproduce the analysis

The survey microdata cannot be shared here. Request the Bangladesh 2019 dataset from [UNICEF MICS](https://mics.unicef.org/surveys).

1. Put these files in the repository folder:
   - MICS modules: `hh.sav`, `hl.sav`, `wm.sav`, `ch.sav` and `fs.sav`
   - District boundaries: `gadm41_BGD_2.json` from [GADM](https://gadm.org/download_country.html)
   - `district_name_lookup.xlsx`, with GADM district names in column 1 and the analysis names in column 2
2. Install the packages:

   ```r
   install.packages(c(
     "aricode", "cluster", "dplyr", "e1071", "factoextra", "fmsb", "ggplot2", "haven",
     "knitr", "mclust", "pheatmap", "readxl", "rmarkdown", "sf", "stringr", "tidyr"
   ))
   ```

3. Render the document:

   ```r
   rmarkdown::render("analysis.Rmd")
   ```

## Citation

> Doha, J. A. (2026). *District-Level WASH Vulnerability Typology in Bangladesh Using MICS 2019: A Comparative Clustering Analysis.* Undergraduate project report, ISRT, University of Dhaka.
