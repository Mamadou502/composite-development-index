# A composite development index for 127 countries: PCA, clustering and discriminant analysis

[Français](README.fr.md) | **English**

Multivariate data analysis project (R), 2nd year of the Statistical Analyst programme, ENSAE Pierre Ndiaye, Dakar, March 2026.
Author: **Ahamed MAMADOU ABDOUL-KARIM**. Supervisor: Mr Thierno Ibrahima BARRY.

## Goal

Summarise 14 economic and demographic indicators (growth, structure of GDP, access to water, mobile phones, Internet, infant mortality, age structure, rural population…) into **a single index**, the IDES (Economic and Social Development Index), for 127 countries, then check that the index separates coherent groups of countries.

## Approach

**1. Standardised PCA** (FactoMineR). Kaiser criterion, cumulative inertia and elbow rule: 2 axes kept, summarising **65.5%** of the information.

| Axis | Eigenvalue | Variance | Reading |
|---|---|---|---|
| Axis 1 | $\lambda_1$ | 52.9% | level of socio-economic development |
| Axis 2 | $\lambda_2$ | 12.6% | economic structure (industry and exports against services) |

**2. Building the index** in 4 steps, for each country $i$ and each variable $k$:

Min-max normalisation (variables with a negative direction are reversed):

$$I_{ik} = \frac{x_{ik} - \min_i x_{ik}}{\max_i x_{ik} - \min_i x_{ik}} \in [0, 1]$$

Index for each axis $\alpha \in \lbrace 1, 2 \rbrace$, weighted by the contributions of the variables to the axis:

$$I_{i\alpha} = \sum_{k=1}^{14} \omega_{\alpha k}  I_{ik} \qquad \text{with} \qquad \omega_{\alpha k} = \frac{\text{contrib}(\alpha, k)}{\sum_{l=1}^{14} \text{contrib}(\alpha, l)}$$

Aggregation weighted by the eigenvalues:

$$IC_i = \frac{\lambda_1}{\lambda_1 + \lambda_2}  I_{i1} + \frac{\lambda_2}{\lambda_1 + \lambda_2}  I_{i2} = 0.808  I_{i1} + 0.192  I_{i2}$$

Final normalisation:

$$\text{IDES}_i = \frac{IC_i - \min_j IC_j}{\max_j IC_j - \min_j IC_j} \in [0, 1]$$

**3. Clustering** of countries: hierarchical clustering (Ward) on the factor coordinates. The number of clusters is chosen with the level indices, the inertia jumps and the **silhouette coefficient**:

$$s(i) = \frac{b(i) - a(i)}{\max\lbrace a(i),  b(i) \rbrace}$$

where $a(i)$ is the mean distance from $i$ to the countries of its own cluster and $b(i)$ the mean distance to the nearest other cluster. Consolidation with **K-means** (25 starts), a concordance table between the two methods, and the most typical country of each cluster.

**4. Validation by linear discriminant analysis** (MASS): stratified 80% training / 20% test split, then leave-one-out cross-validation.

## Main results

- The ranking matches reality: Sweden, Luxembourg, Switzerland and Denmark at the top; Niger, Ethiopia, the Central African Republic and Mali at the bottom.
- **3 clusters** of countries: agricultural economies with low development (37 countries), developing service-based economies (61), developed service economies (29).
- Discriminant analysis recovers the clusters with **91.7%** correctly classified on the test sample and **95.3%** in cross-validation.

## Repository contents

```
code/indice_composite_ACP.Rmd   full R Markdown code (PCA, index, clustering, K-means, LDA)
rapport/                        final report (PDF, in French)
```

At the top of the `.Rmd` file, `afficher <- TRUE` produces the full report with every table and chart; `afficher <- FALSE` produces the short version (5 pages) required for the course.

## Data

The file `Projet_AS2_2026.xlsx` (sheet `TP1_ACP_F`) was provided for the course and is not included here. To reproduce, place it next to the `.Rmd` file.

Packages: `readxl`, `dplyr`, `tibble`, `ggplot2`, `knitr`, `FactoMineR`, `factoextra`, `corrplot`, `RColorBrewer`, `cluster`, `dendextend`, `MASS`, `caret`.
