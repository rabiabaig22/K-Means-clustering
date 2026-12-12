# K-Means-clustering
K-Means Clustering of Breast Tumour Cells

An unsupervised machine learning lab exploring K-Means clustering and Principal Component Analysis (PCA) on the Wisconsin Diagnostic Breast Cancer (WDBC) dataset. The objective is to discover natural morphological groupings of breast tumour cell nuclei without using clinical diagnosis labels, and then evaluate how closely those clusters align with true malignancy diagnoses.

📋 Overview & Workflow

Data Exploration & Standardisation (Step 1)

Inspected feature scales across 569 patient samples and 30 cell nucleus features (e.g., mean area ranging from ~143 to 2,501 vs. mean smoothness from ~0.05 to 0.16).

Standardised all features to zero mean and unit variance using StandardScaler so Euclidean distance calculations are not dominated by large-magnitude features.

Optimal Cluster Selection (Step 2)

Evaluated $k \in \{2, \dots, 8\}$ using within-cluster sum of squares (Inertia / Elbow Method) and Silhouette Score.

Selected $k = 2$, where the silhouette score reaches its peak (~0.34) and matches the two biological classes (malignant vs. benign).

Clustering & PCA Dimensionality Reduction (Step 3)

Fitted K-Means ($k = 2$) on the scaled dataset and projected the 30-dimensional feature space onto the top 2 principal components (PC1 + PC2, explaining ~63.2% of total variance) to visualise cluster separation and centroids.

Clinical Diagnosis Evaluation (Step 4)

Cross-tabulated discovered clusters against true diagnosis labels (0 = Malignant, 1 = Benign).

Achieved an Adjusted Rand Index (ARI) of ~0.65, confirming strong agreement between unsupervised morphological clusters and clinical diagnoses.

Compared mean radius and mean concavity across clusters, verifying that malignant-dominated clusters exhibit significantly larger nuclei and deeper boundary indentations.

📁 Repository Contents

File

Description

Lab1_KMeans_Student.ipynb

Completed Jupyter Notebook containing Python code, visualisations (Elbow/Silhouette curves & PCA scatter plot), evaluation metrics, and interpretation answers.

Lab10.docx

Lab instructions, background notes, and marking rubric.

🛠️ Technologies & Libraries

Python 3

Jupyter Notebook

numpy & pandas — Data manipulation and cross-tabulation

scikit-learn — Dataset loading (load_breast_cancer), scaling (StandardScaler), clustering (KMeans), dimensionality reduction (PCA), and metrics (silhouette_score, adjusted_rand_score)

matplotlib — Data visualisation

🚀 How to Run

Clone this repository:

git clone https://github.com/YOUR_USERNAME/K-Means-clustering.git
cd K-Means-clustering

Install the required packages:

pip install numpy pandas matplotlib scikit-learn jupyter

Launch Jupyter Notebook and open Lab1_KMeans_Student.ipynb:

jupyter notebook Lab1_KMeans_Student.ipynb
