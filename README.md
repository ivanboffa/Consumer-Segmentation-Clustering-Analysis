# Consumer Segmentation: the Ixmør Case

Market segmentation for Ixmør, a brand of organic sandwich spreads, using hierarchical and k-means clustering in R. Individual assignment for the course Statistical Learning (MSc Marketing Analytics & Data Science, University of Groningen, 2026).

## Problem

Management expected two target segments, sustainability-oriented consumers and "foodies", together making up about 40% of the market. The assignment was to test that assumption with survey data and describe the segments that actually exist.

## Method

- Removed invalid survey responses and standardised the product preference variables (taste, fattiness, salt, recycling, organic content and others) as z-scores.
- Ran hierarchical clustering (Ward's method, Euclidean distance) and chose three clusters from the scree plot and dendrogram.
- Used the hierarchical cluster centres as starting points for k-means to refine segment membership.
- Checked the three-cluster solution with model-based clustering (Mclust, BIC).
- Profiled the segments with ANOVA for age and chi-square tests for gender and region.

## Results

The two target segments together account for more than 70% of the market, well above management's estimate.

- Uninvolved: low interest in all product attributes.
- Foodies: care most about taste (4.25), fattiness (4.88) and salt (5.15). Unlike management assumed, this segment is mostly male.
- Sustainability-oriented: care most about recycling (4.74) and organic content (4.80), and are on average about seven years older than the other segments.

Age and gender differ significantly between segments; region does not (p = 0.74).

## Recommendations

- Position the product for foodies on taste and indulgence rather than health, and adjust the communication to a mainly male audience.
- Distribute the sustainability line nationally, since region does not separate the segments.
- Concentrate the marketing budget on the two target segments and give the uninvolved segment low priority.

## Repository

```
code/segmentation_analysis.R   data preparation, clustering, validation and profiling
docs/report.pdf                written report
```

R packages: cluster, mclust, dplyr, MASS, RColorBrewer.
