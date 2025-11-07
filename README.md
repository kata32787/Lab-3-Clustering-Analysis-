# MSCS_634_Lab_3

## Purpose

This lab explores clustering techniques using K-Means and K-Medoids algorithms on the Wine Dataset from scikit-learn. The objective is to compare the performance of both clustering methods by analyzing cluster quality through evaluation metrics (Silhouette Score and Adjusted Rand Index) and visualizing the resulting cluster structures. This analysis helps understand the strengths and weaknesses of each algorithm and guides decision-making for selecting appropriate clustering methods.

## Dataset Overview

- **Total Samples**: 178
- **Features**: 13 chemical properties
  - alcohol, malic_acid, ash, alcalinity_of_ash, magnesium, total_phenols, flavanoids, nonflavanoid_phenols, proanthocyanins, color_intensity, hue, od280/od315_of_diluted_wines, proline
- **Classes**: 3 wine types
- **Class Distribution**: [59, 71, 48] samples per class
- **Preprocessing**: Z-score normalization (StandardScaler) applied to ensure consistent feature scaling

## Key Insights

### K-Means Clustering Results
- **Silhouette Score**: 0.2849
- **Adjusted Rand Index (ARI)**: 0.8975
- **Cluster Centers**: Computed as the mean of all points in each cluster
- **Performance**: Strong agreement with true class labels (ARI = 0.8975)

### K-Medoids Clustering Results
- **Silhouette Score**: 0.2676
- **Adjusted Rand Index (ARI)**: 0.7411
- **Cluster Centers**: Actual data points selected as medoids
- **Performance**: Moderate agreement with true class labels (ARI = 0.7411)

### Comparative Analysis

**Which algorithm produced better-defined clusters?**
- **K-Means outperformed K-Medoids** on both metrics
- K-Means achieved a higher Silhouette Score (0.2849 vs 0.2676), indicating slightly better-defined cluster separation
- K-Means achieved significantly higher ARI (0.8975 vs 0.7411), showing much stronger alignment with the actual wine class labels

**Observed Differences:**
- **Cluster Positioning**: Both algorithms identified three distinct clusters, but K-Means centroids represent the geometric center of each cluster, while K-Medoids selected actual data points as cluster representatives
- **Cluster Shapes**: K-Means tends to create more spherical clusters due to its Euclidean distance optimization, while K-Medoids can accommodate more irregular shapes
- **Outlier Sensitivity**: The visualization shows K-Means produced more compact clusters, while K-Medoids appears to have been influenced by outlier points in the dataset

**When to Use Each Algorithm:**

**Use K-Means when:**
- Data contains relatively spherical, well-separated clusters
- Computational efficiency is important (K-Means is faster)
- Working with continuous numerical data
- Mean-based centroids are meaningful representations
- The dataset follows Gaussian-like distributions

**Use K-Medoids when:**
- Data contains outliers or noise that could distort mean calculations
- Need actual data points as cluster representatives (interpretability)
- Working with non-Euclidean distance metrics
- Cluster shapes are arbitrary or non-spherical
- Robustness to outliers is more important than speed

## Visualization

The scatter plots use PCA (Principal Component Analysis) to project the 13-dimensional data into 2D space for visualization:
- **PC1** captures 36.20% of the variance
- **PC2** captures 19.21% of the variance
- Combined, these two components represent ~55.4% of the total data variance

The plots clearly show three distinct wine clusters with marked centroids (K-Means, X symbol) and medoids (K-Medoids, diamond symbol).

## Challenges and Decisions

1. **Dimensionality Reduction**: The Wine Dataset has 13 features, making direct visualization impossible. PCA was used to reduce to 2D while preserving the most significant variance. This representation may not fully capture the true cluster structure in the original 13D space.

2. **Feature Scaling**: Standardization was essential because the wine features have different units and scales (e.g., alcohol percentage vs. proline content). Without scaling, features with larger ranges would dominate the distance calculations.

3. **Silhouette Score Interpretation**: Both algorithms produced relatively low Silhouette Scores (~0.27-0.28), which might indicate overlapping clusters in the feature space. However, the high ARI for K-Means (0.8975) shows the clusters still align well with true labels.

4. **K-Medoids Implementation**: Used the PAM (Partitioning Around Medoids) method from `scikit-learn-extra`, which provides a robust implementation but requires additional package installation.

5. **Random State**: Set `random_state=42` for reproducibility in both clustering algorithms and PCA visualization.

6. **Number of Clusters**: Set k=3 to match the known number of wine classes, allowing for meaningful ARI comparison. In unsupervised scenarios, the elbow method or silhouette analysis would be used to determine optimal k.

## Files in Repository

- `lab3.ipynb` - Jupyter Notebook with complete implementation
- `clustering_comparison.png` - Side-by-side visualization of K-Means and K-Medoids results
- `README.md` - This file
- `requirements.txt` - Python package dependencies

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook lab3.ipynb
```

## Conclusion

For the Wine Dataset, **K-Means is the preferred algorithm**, achieving superior performance on both evaluation metrics. The high ARI (0.8975) demonstrates that K-Means successfully recovered the underlying wine class structure with minimal error. K-Medoids may be more appropriate for datasets with significant outliers or when interpretability through actual data point representatives is required.