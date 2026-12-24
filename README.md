# Wholesale Customer Segmentation Using Agglomerative Clustering

An unsupervised machine-learning project that explores wholesale customer purchasing behaviour and groups customers according to their annual spending across six product categories using Agglomerative Hierarchical Clustering.

## Project Overview

The aim of this project is to identify groups of wholesale customers with similar spending patterns. The analysis uses the Wholesale Customers dataset from the UCI Machine Learning Repository and applies Agglomerative Clustering without using customer-group labels during model fitting.

**Research question:** Can different types of wholesale customers be identified from their spending patterns across product categories using Agglomerative Clustering?

## Project at a Glance

- **Learning type:** Unsupervised learning
- **Algorithm:** Agglomerative Hierarchical Clustering
- **Dataset:** Wholesale Customers (UCI Machine Learning Repository)
- **Customers:** 440
- **Dataset columns:** 8
- **Clustering features:** 6 annual spending categories
- **Selected number of clusters:** 2
- **Final linkage method:** Ward

## Dataset

The dataset contains 440 wholesale customers and eight columns:

- `Channel` — sales channel
- `Region` — customer region
- `Fresh` — annual spending on fresh products
- `Milk` — annual spending on milk products
- `Grocery` — annual spending on grocery products
- `Frozen` — annual spending on frozen products
- `Detergents_Paper` — annual spending on detergents and paper products
- `Delicassen` — annual spending on delicatessen products

The six spending columns are used to form the clusters. `Channel` and `Region` are excluded from clustering and examined afterwards to help describe the resulting groups.

**Dataset source:** [Wholesale Customers — UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/292/wholesale+customers)

The dataset is not included in this repository. Download it from the UCI source and place `Wholesale customers data.csv` in the `data/` folder before running the notebook (update the file path in the notebook if needed).

## Methodology

1. Load and inspect the dataset.
2. Explore the data, including missing values, duplicate rows and descriptive statistics.
3. Examine spending distributions, outliers, correlations and average spending by category.
4. Select the six numerical spending features for clustering.
5. Apply a `log1p` transformation to reduce the effect of large spending values.
6. Standardise the transformed features using `StandardScaler`.
7. Test cluster counts from 2 to 10 using the Silhouette Score.
8. Compare Ward, Complete and Average linkage methods.
9. Fit the final Agglomerative Clustering model and examine cluster sizes and customer profiles.
10. Use `Channel` and `Region` to further describe the clusters.

## Results

### Selecting the number of clusters

The number of clusters was tested from 2 to 10 using Ward linkage. Two clusters achieved the highest Silhouette Score among the tested cluster counts:

| Number of clusters | Silhouette Score |
|---:|---:|
| 2 | **0.258** |
| 3 | 0.255 |
| 4 | 0.202 |
| 5 | 0.203 |
| 6 | 0.171 |
| 7 | 0.163 |
| 8 | 0.148 |
| 9 | 0.155 |
| 10 | 0.122 |

### Comparing linkage methods

With two clusters, the linkage methods produced the following scores:

| Linkage method | Silhouette Score |
|---|---:|
| Ward | 0.258 |
| Complete | 0.322 |
| Average | **0.569** |

Average linkage achieved the highest Silhouette Score. However, the project selected Ward linkage because it produced more balanced group sizes for the intended customer-segmentation analysis. The final choice prioritises practical segment balance rather than the highest Silhouette Score alone.

### Final clusters

The final Ward-linkage model achieved a Silhouette Score of **0.258**, indicating that the two groups have some overlap and are not strongly separated. The table below summarises cluster sizes, mean annual spending (rounded to whole numbers) and the post-hoc `Channel` split:

| Cluster | Customers | Fresh | Milk | Grocery | Frozen | Detergents_Paper | Delicassen | Channel 1 / 2 |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| **Cluster 0** | 178 (40.5%) | 7,561 | **9,338** | **14,247** | 1,429 | **6,215** | 1,484 | 26.4% / **73.6%** |
| **Cluster 1** | 262 (59.5%) | **15,016** | 3,390 | 3,674 | **4,188** | 617 | 1,553 | **95.8%** / 4.2% |

- **Cluster 0** spends more on **Grocery**, **Milk** and **Detergents_Paper** (largely `Channel 2`).
- **Cluster 1** spends more on **Fresh** and **Frozen** products (almost exclusively `Channel 1`).
- **Delicassen** averages are similar across both clusters and `Region` proportions are broadly comparable.

The cluster numbers are labels only; neither group should be interpreted as inherently better than the other.

## Visual Analysis

The notebook includes visualisations and summary tables to support the analysis, including:

- Spending distribution histograms
- Spending boxplots
- Feature correlation heatmap
- Average spending by product category
- Skewness comparison table (before and after log transformation)
- Silhouette scores for different cluster counts and linkage methods
- Cluster-size comparison
- Customer-cluster visualisation using PCA
- Dendrogram of the hierarchical clustering

## Repository Structure

```text
Wholesale-Customer-Segmentation/
├── README.md
├── data/
│   └── README.md
├── notebooks/
    └── wholesale_customer_segmentation.ipynb
```

The notebook `notebooks/wholesale_customer_segmentation.ipynb` contains the analysis, code, evaluation and visualisations. The dataset is not included; see `data/README.md` for its source and placement instructions.

## Limitations

- The dataset contains 440 customers, so the resulting segments may not represent all wholesale customers.
- Spending values are strongly right-skewed and contain high-spending outliers. A log transformation was applied, but it does not remove every influence of extreme values.
- The final Ward model has a Silhouette Score of 0.258, suggesting that the clusters are not clearly separated.
- Average linkage achieved a higher Silhouette Score, but Ward linkage was chosen for its more balanced cluster sizes. This is a practical modelling choice, not proof that Ward is universally superior.
- The cluster labels describe patterns in this dataset and should not be treated as fixed customer types without further validation.

## References

- UCI Machine Learning Repository. [Wholesale Customers dataset](https://archive.ics.uci.edu/dataset/292/wholesale+customers).
- scikit-learn documentation. [AgglomerativeClustering](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.AgglomerativeClustering.html).
- scikit-learn documentation. [Silhouette Score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.silhouette_score.html).

