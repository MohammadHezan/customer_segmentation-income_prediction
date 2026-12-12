# Part 1: Data Preparation

## 1. Datasets

| | Adult (Census Income) | Online Retail II |
|---|---|---|
| Source | [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/2/adult) | [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii) |
| License | CC BY 4.0 | CC BY 4.0 |
| Content | Census records of individuals | Sales of a UK online retailer, December 2009 to December 2011 |
| Raw size | 48,842 rows, 14 attributes and a class | 1,067,371 transaction lines, 8 attributes |
| Used for | Classification (income above $50K) and association rules | Customer clustering |

**Why these datasets.** Adult has a clear class label, mixed numeric and categorical attributes, missing values and two source files that disagree in format. Online Retail II has no label, which suits clustering, and contains real problems: missing customer IDs, cancelled orders and non-product lines. It is large enough that data reduction is necessary.

## 2. Adult

Tools: a text editor and the WEKA Explorer.

### 2.1 Integration
`adult.data` (32,561 rows) and `adult.test` (16,281 rows) were combined into one file of 48,842 rows. The test file needed correction first:

- Its class labels ended with a dot (`>50K.`), which would have created extra classes.
- It had a space after each comma, so WEKA read `Private` and ` Private` as different values and did not recognise `?` as missing.

### 2.2 Cleaning
| Problem | Treatment |
|---|---|
| 3,620 rows (7.4%) with missing values in `workclass` (2,799), `occupation` (2,809) and `native_country` (857) | `ReplaceMissingValues` (most frequent value) |
| Duplicate rows | `RemoveDuplicates`: 53 rows removed, leaving 48,789 |

**Limitation.** `workclass` and `occupation` are usually missing together, so filling them with the most frequent value may assign a job to people who did not report one. A separate `Unknown` category is an alternative.

**Outliers.** Capital gain and loss are zero for most people, so interquartile-range methods flag most non-zero values as extreme. These rows are real cases and are related to high income, so they were kept. 244 rows have a capital gain of 99,999, which appears to be a placeholder for a very high amount.

### 2.3 Reduction
| Action | Reason |
|---|---|
| Removed `fnlwgt` | A census sampling weight, not a property of the person |
| Removed `education_num` | Repeats `education` |
| Removed `capital_gain` and `capital_loss` | Replaced by `capital_net` |
| `native_country` merged into `United-States` (44,647) and `Other` (4,142) | Most records are from the United States |
| Stratified 20% sample with `supervised.instance.Resample` | 9,757 rows with the same class ratio |

Duplicates were removed before dropping `fnlwgt`. Rows that look identical afterwards are different people and were kept.

**Attribute ranking** (`InfoGainAttributeEval` with `Ranker`):

| Rank | Attribute | Information gain |
|---|---|---|
| 1 | capital_net | 0.170 |
| 2 | relationship | 0.165 |
| 3 | marital_status | 0.157 |
| 4 | age | 0.096 |
| 5 | education | 0.092 |
| 6 | occupation | 0.073 |
| 7 | hours_per_week | 0.057 |
| 8 | sex | 0.037 |
| 9 | workclass | 0.018 |
| 10 | race | 0.008 |
| 11 | native_country | 0.001 |

All attributes were kept for now. `race` and `native_country` carry very little information.

### 2.4 Transformation and discretization
| Action | Detail |
|---|---|
| Feature construction | `capital_net = capital_gain - capital_loss` (`AddExpression`) |
| Discretization | `supervised.attribute.Discretize`: `age` (11 ranges), `hours_per_week` (6), `capital_net` (42). Needed for ID3 |
| Normalization | `Normalize`: numeric attributes scaled to 0-1 |

Supervised discretization uses the class to choose cut points. Applying it to the whole dataset before cross-validation can make accuracy look slightly optimistic.

**Result:** 48,789 rows, 11 attributes and the class `income` (37,108 `<=50K`, 76.1%; 11,681 `>50K`, 23.9%).

## 3. Online Retail II

Tools: Excel Power Query and the WEKA Explorer. Power Query was used because the two sheets together exceed Excel's limit of 1,048,576 rows per sheet.

### 3.1 Integration
The sheets `Year 2009-2010` and `Year 2010-2011` were combined with **Append Queries** (1,067,371 lines).

### 3.2 Cleaning
| Removed | Approximate lines |
|---|---|
| Exact duplicates | 34,000 |
| Missing `Customer ID` | 235,000 |
| Cancelled invoices (starting with `C`) | 18,000 |
| Postage, fees and other non-product codes | 2,800 |

The cleaned table has **776,639 lines**. It still contains 60 lines with a price of zero. They add nothing to spending but can count towards purchase frequency.

### 3.3 Aggregation, feature construction and reduction
The transaction lines were grouped into **one row per customer** (5,853 customers):

| Feature | Definition |
|---|---|
| Recency | Days from the last purchase to 10 December 2011 |
| Frequency | Number of distinct invoices |
| Monetary | Total of quantity × price |

This reduces 776,639 lines to 5,853 rows. `Customer ID` was removed before modelling because it is only a label.

### 3.4 Transformation
All three features are skewed. `Monetary` ranges from 0 to 580,987 with a median of 856.

1. **Log transform**, `log(A+1)` with `MathExpression`, to reduce the skew.
2. **Standardization** with `Standardize`, so each feature has mean 0 and standard deviation 1 and contributes equally to distances.

**Outliers.** After transformation, `InterquartileRange` (factor 3) flags only one customer, on `Monetary`. No customer was removed.

![Customer features before transformation](figures/before_transformation.svg)

*Figure 1: customer features before transformation (5,853 customers).*

![Customer features after transformation](figures/after_transformation.svg)

*Figure 2: customer features after log transform and standardization.*

## 4. Output files

| File | Rows | Use |
|---|---|---|
| `adult_clean.arff` | 48,789 | Classification |
| `adult_nominal.arff` | 48,789 | ID3 and association rules |
| `adult_normalized.arff` | 48,789 | Normalization result |
| `adult_sample20.arff` | 9,757 | Sampling result |
| `customers_raw.arff` | 5,853 | Interpreting clusters |
| `customers_scaled.arff` | 5,853 | Clustering |
