# Hierarchical Clustering of Iris Flowers

Group iris flowers by their measurements, without using the species labels, with **agglomerative (hierarchical) clustering** and Ward linkage. The pipeline is: standardise the features, reduce them to 2 dimensions with PCA, draw a dendrogram and cut it into clusters.

## Results

| Step | Outcome |
|---|---|
| Standardisation | `StandardScaler` on the 4 features |
| PCA (2 components) | 95.8% of the variance (PC1 73.0%, PC2 22.9%) |
| Dendrogram | Two long branches: the last merge is at distance 27.5, the one before at 12.7 |
| Clustering (k = 2, Ward) | 100 flowers in cluster 0 and 50 in cluster 1 |

The notebook's two clusters match the species structure of Iris: **cluster 1 is exactly the 50 setosa flowers**, and cluster 0 is the 100 versicolor and virginica flowers combined.

**Why k = 2 is well supported:** the dendrogram's biggest jump (12.7 to 27.5) comes just before the final merge, and the silhouette score is highest at k = 2 (0.615, against 0.511 for k = 3 and 0.449 for k = 4).

**But Iris has three species.** Cutting at k = 3 gives clusters of 50, 61 and 39 flowers: setosa is still perfect, but 9 virginica are put with versicolor and 20 versicolor with virginica, so 121 of 150 flowers (80.7%) are grouped with their species. Versicolor and virginica overlap and cannot be cleanly separated by distance alone.

The silhouette scores, species comparison and k = 3 breakdown are extra checks I computed by re-running the notebook's code. The species labels were used only for this comparison, never for clustering.

## Dataset

scikit-learn's built-in Iris dataset (`load_iris()`): 150 flowers, 50 per species, 4 numeric features (sepal length, sepal width, petal length, petal width in cm), no missing values and no download needed.

## Approach

1. Load Iris into a DataFrame (labels are not used).
2. Standardise the features so each has mean 0 and standard deviation 1.
3. Apply PCA to get 2 components and plot them coloured by species.
4. Build a Ward-linkage dendrogram with `scipy.cluster.hierarchy`.
5. Fit `AgglomerativeClustering(n_clusters=2, linkage="ward")`.
6. Plot the clusters on the PCA axes.

How it works: every flower starts as its own cluster, the two closest clusters are merged (Ward linkage merges the pair that increases within-cluster variance least), and this repeats until the desired number of clusters remains.

## Getting started

```bash
git clone https://github.com/<your-username>/iris-hierarchical-clustering.git
cd iris-hierarchical-clustering
pip install -r requirements.txt
jupyter notebook "Machine_Learning11(Hierarchial_clustering).ipynb"
```

## Project structure

```
.
├── Machine_Learning11(Hierarchial_clustering).ipynb
├── Project_Report.pdf
├── assets/
│   ├── dendrogram.png
│   └── pca_clusters.png
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

## Known issues in the original notebook

- The choice of 2 clusters is not justified in the notebook; the dendrogram supports it, but Iris has 3 known species and this is not mentioned.
- No cluster-quality measure (silhouette score or comparison with the known species).
- Clustering is done on only 2 PCA components (95.8% of the variance) instead of all 4 standardised features.
- Typos in titles ("Dendogram", "Eucledian"); the dendrogram's y-axis is the Ward distance.
- Unused imports from earlier notebooks (breast cancer, logistic regression).

## Limitations

- Hierarchical clustering is slow on large data (it needs all pairwise distances).
- Merges cannot be undone, so an early poor merge stays.
- Iris is small and clean; results may not carry over to messier data.

## Tech stack

Python · pandas · NumPy · scikit-learn · SciPy · seaborn · matplotlib · Jupyter / Google Colab

## License

MIT, see [LICENSE](LICENSE).
