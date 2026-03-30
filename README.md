# Consumer-Segmentation-Clustering-Analysis
A market segmentation study using Hierarchical (Ward's) and K-Means clustering to identify and profile consumer segments for the organic food sector in R.

# 🥗 Consumer Segmentation & Market Profiling: The Ixmør Case

## Project Overview
This project performs a data-driven market segmentation for **Ixmør**, a brand in the organic sandwich spread sector. The goal was to validate a managerial hypothesis regarding two target segments (Sustainability-oriented and "Foodies"). Using cluster analysis, the study reveals that the market structure is significantly different and more opportunity-rich than initially expected.

## 🛠️ Methodological Workflow
The analysis implements a robust segmentation pipeline in **R**:

* **Data Preparation**: Filtered invalid survey responses and standardized product preference variables (Taste, Fattiness, Salt, etc.) using Z-scores.
* **Hierarchical Clustering**: Applied Ward.D2 method with Euclidean distances to identify the optimal number of segments ($k=3$) via Scree plots and Dendrogram analysis.
* **Algorithm Refinement**: Used centroids from Hierarchical clustering as starting seeds for a non-hierarchical **K-Means** algorithm to optimize segment membership.
* **Validation**: Cross-validated the 3-cluster solution using **Model-Based Clustering (Mclust)** and the Bayesian Information Criterion (BIC).
* **Profiling**: Tested segment differences using **ANOVA** (for Age) and **Pearson's Chi-square** tests (for Gender and Geography).

## 📈 Key Statistical Findings
* **Market Size**: The two primary target segments represent over **70%** of the market, far exceeding the manager's 40% estimate.
* **Segment Profiles**:
    * **Cluster 1 (Uninvolved)**: Low interest across all product attributes.
    * **Cluster 2 (Foodies)**: Driven by indulgence; they prefer high **Taste (4.25)**, **Fattiness (4.88)**, and **Salt (5.15)**. Contrary to expectations, this group is predominantly **male**.
    * **Cluster 3 (Sustainability-Oriented)**: Prioritize **Recycling (4.74)** and **Bio-content (4.80)**. This segment is significantly older (by ~7 years).
* **Targeting Variables**: Age and Gender are critical differentiators, while **Geographic Area is not significant** ($p=0.74$).

## 💡 Strategic Recommendations
* **Pivot "Foodie" Positioning**: Shift messaging from "healthy" to "taste and indulgence" for this segment.
* **Gender Correction**: Adapt branding for the Foodie segment to reflect its male-dominated demographic.
* **National Distribution**: Since geography is irrelevant, sustainability-focused products should be distributed nationally (both urban and rural).
* **Prioritize High-Value Segments**: Focus marketing spend on Foodies and Sustainability segments (70% of market) while deprioritizing the "Uninvolved" group.

## 💻 Tech Stack
* **Language**: R
* **Key Libraries**: `cluster`, `mclust`, `dplyr`, `MASS`, `RColorBrewer`
