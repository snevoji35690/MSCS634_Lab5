# MSCS_634_Lab_5

## Student Name

Srujana Nevoji

## Course

MSCS 634 - Data Mining

## Lab Title

Hierarchical Clustering and DBSCAN Using the Wine Dataset

## Purpose

The purpose of this lab was to compare Hierarchical Clustering and DBSCAN using the Wine dataset from sklearn. The lab evaluated clustering quality using visualization and performance metrics.

## Dataset

Wine Dataset from sklearn.datasets

## Methods Used

- Data exploration
- Feature standardization
- Agglomerative Hierarchical Clustering
- Dendrogram generation
- DBSCAN clustering
- PCA visualization
- Silhouette Score
- Homogeneity Score
- Completeness Score

## Key Insights

- Standardization improved clustering performance.
- Hierarchical Clustering successfully separated the Wine dataset into meaningful clusters.
- The dendrogram helped visualize hierarchical relationships.
- DBSCAN identified both clusters and noise points.
- DBSCAN performance depended heavily on the eps and min_samples parameters.
- Performance metrics helped compare clustering quality.

## Challenges

One challenge was selecting suitable DBSCAN parameters because small changes in eps and min_samples significantly affected the number of clusters and noise points. Another challenge was interpreting the dendrogram and comparing the clustering results between the two algorithms.

## Conclusion

This lab demonstrated two popular clustering techniques and showed how parameter selection influences clustering performance. Hierarchical Clustering provided a clear hierarchical view of the dataset, while DBSCAN effectively identified dense regions and outliers.
