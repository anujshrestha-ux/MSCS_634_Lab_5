# MSCS 634 – Lab 5: Clustering Techniques Using DBSCAN and Hierarchical Clustering

**Name:** Anuj Shrestha  
**Course:** MSCS 634 – Advanced Big Data and Data Mining

## Purpose
This lab applies two clustering approaches, Agglomerative Hierarchical Clustering and DBSCAN, to the Wine dataset from scikit-learn (178 wines, 13 chemical features, 3 true classes). The features are standardized with z-scores first. Hierarchical clustering is tested with different numbers of clusters and linkage rules and interpreted through a dendrogram. DBSCAN is tested over a grid of `eps` and `min_samples` values, with noise points highlighted. Results are judged with the Silhouette, Homogeneity and Completeness scores (plus the Adjusted Rand Index), and the two methods are compared.

## Repository Contents
- `notebooks_Lab5_Assignment_Anuj_Shrestha.ipynb` – the full notebook, with all outputs
- `hierarchical_vs_dbscan.png` – true classes, Ward clusters and DBSCAN clusters side by side (PCA view)
- `dendrogram.png` – Ward dendrogram with the 3-cluster cut
- `README.md` – this summary

## How to Run
Open the notebook in Jupyter and choose Restart & Run All. Required libraries: pandas, numpy, matplotlib, scipy, scikit-learn. In JupyterLite, run `%pip install scikit-learn scipy` first if an import fails.

## Results

| Method | Clusters | Noise points | Silhouette | Homogeneity | Completeness |
|---|---|---|---|---|---|
| Hierarchical (Ward, k = 3) | 3 | 0 | 0.277 | 0.790 | 0.783 |
| DBSCAN (eps = 2.2, min_samples = 5) | 2 | 55 (30.9%) | 0.348* | 0.410 | 0.428 |

\*DBSCAN's silhouette is computed only on the clustered wines (noise excluded), so it is not directly comparable.

![Hierarchical vs DBSCAN](hierarchical_vs_dbscan.png)

## Key Insights
- Ward hierarchical clustering with three clusters matches the real wine classes well: 165 of 178 wines (92.7%) land in the matching cluster, and the dendrogram shows a large jump in merge height after three clusters.
- DBSCAN struggled on this data. At its best silhouette setting it found two clusters and labeled 31% of the wines as noise, and its main cluster mixes classes 0 and 1.
- Parameters matter a great deal. For Ward, k = 2 merges classes while k = 4 and 5 split them. For DBSCAN, small `eps` turns almost everything into noise (all 178 wines at eps = 1.5 with min_samples = 5), and a slightly larger `eps` merges everything into one cluster.
- Average and single linkage failed on this data and produced one giant cluster, while Ward worked well.
- DBSCAN's weak result fits the data: 13 standardized dimensions, only 178 wines and uneven density leave no single `eps` that suits all three classes.

## Challenges and Decisions
- **Choosing DBSCAN parameters without the answers:** the final setting (eps = 2.2, min_samples = 5) was picked by silhouette score, with a cap on the noise share, and checked against the k-distance plot. The true classes were not used to select it.
- **Metrics with noise:** silhouette is computed only on clustered points, while homogeneity and completeness treat noise as its own group. A setting where every wine is noise gives a degenerate completeness of 1, so the scores need to be read together with the cluster and noise counts.
- **Visualizing 13 dimensions:** PCA to two components (55.4% of the variance) is used only for plotting. All clustering is done on the full standardized data.
- **Dendrogram size:** only the last 30 merges are drawn so the plot stays readable.
