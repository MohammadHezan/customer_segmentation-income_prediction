# Income Prediction and Customer Segmentation (Data Mining with WEKA)

Datasets (UCI Machine Learning Repository, CC BY 4.0):
- [Adult / Census Income](https://archive.ics.uci.edu/dataset/2/adult): classification and association rules
- [Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii): customer clustering

## Structure

| Folder | Contents |
|---|---|
| `data/raw/` | Original downloads, never edited |
| `part1_preprocessing/` | Cleaning, integration, reduction, transformation (one folder per dataset) |
| `part2_association_rules/` | Apriori and FP-Growth |
| `part3_classification/` | Decision trees |
| `part4_clustering/` | k-Means and hierarchical clustering |
| `part5_deliverables/` | Report and presentation |

Inside each part: `weka/` holds that part's ARFF files, `results/` the WEKA output,
`models/` saved models and `screenshots/` the figures.

## Part 1 outputs

| File | Description |
|---|---|
| `adult_clean.arff` | Cleaned Adult data |
| `adult_nominal.arff` | Discretized version |
| `adult_normalized.arff` | Numeric attributes scaled to 0-1 |
| `adult_sample20.arff` | 20% stratified sample |
| `customers_raw.arff` | One row per customer: Frequency, Monetary, Recency |
| `customers_scaled.arff` | Log-transformed and standardized |

## Status
- [x] Part 1: Preprocessing
- [ ] Part 2: Association rules
- [ ] Part 3: Classification
- [ ] Part 4: Clustering
- [ ] Part 5: Report and presentation
