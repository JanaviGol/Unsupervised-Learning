# Mall Customer Segmentation — Unsupervised Learning (PR 1)

## Dataset
Mall Customer Segmentation Data (Kaggle): https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python

## Algorithms Used
- **K-Means:** Elbow aur Silhouette se k=5 chuna, centroids ke saath clusters banaye.
- **Agglomerative Hierarchical:** Ward linkage, dendrogram se 5 clusters.
- **DBSCAN:** 4-NN plot aur grid search se eps/min_samples chune, noise points mile.

## Screenshots
![Elbow](screenshots/04_elbow_plot.png)
*Elbow Method plot, optimal k = 5*

![Dendrogram](screenshots/07_dendrogram.png)
*Dendrogram with Ward linkage and cut line*

![k-distance](screenshots/10_k_distance_plot.png)
*4-NN distance plot for eps selection*

![Comparison](screenshots/12_three_panel_comparison.png)
*Three-panel comparison of all algorithms*

## Video
https://drive.google.com/file/d/1U5MT6Pgfs9Zmc6aLQjsEQtEckUVB3HPM/view?usp=sharing

## Tools Used
Python, Jupyter Notebook, pandas, numpy, matplotlib, seaborn, scikit-learn, scipy

## Requirements
`pip install -r requirements.txt`