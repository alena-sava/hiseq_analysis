# Unsupervised Clustering of Breast Cancer Gene Expression Data

## Project Overview

This project investigates how PCA dimensionality affects the ability of two unsupervised machine learning algorithms, K-Means and Gaussian Mixture Models (GMM), to discover distinct clusters in breast cancer gene expression data.

The analysis uses the TCGA-BRCA HiSeq dataset. Two PCA representations (50 and 183 principal components) are compared to evaluate the effect of dimensionality reduction on clustering performance.

The discovered clusters are also compared with known PAM50 molecular subtypes in a post-clustering evaluation. Clinical labels are not used during model training.

## Research Question

**How does PCA dimensionality affect the ability of K-Means and Gaussian Mixture Models to discover distinct clusters in breast cancer gene expression data without using clinical labels?**

## Dataset

[TCGA BRCA HiSeq – Gene Expression with PAM50 Subtypes](https://huggingface.co/datasets/rtemis/tcga-brca-hiseq)

- 844 breast cancer samples
- More than 20,000 gene expression features
- Clinical metadata, including ER status, PR status, HER2 status and PAM50 subtype

Only gene expression data are used for feature selection, PCA and clustering.

PAM50 labels are reserved for external evaluation.

## Methodology

### 1. Data Preprocessing

- Load the TCGA-BRCA gene expression dataset.
- Separate gene expression features from clinical metadata.
- Select the 2,000 genes with the highest variance.
- Standardize the selected features using `StandardScaler`.

### 2. Dimensionality Reduction

PCA is applied to the standardized gene expression data.

Two representations are investigated:

| PCA representation | Number of components | Explained variance |
|---|---:|---:|
| PCA 50 | 50 | Less than 80% |
| PCA 183 | 183 | Approximately 80% |

### 3. Clustering Algorithms

Two unsupervised algorithms are compared:

- **K-Means** — partitions samples into clusters by minimizing within-cluster distances.
- **Gaussian Mixture Model (GMM)** — models the data as a mixture of Gaussian distributions.

The number of clusters is tested from K = 2 to K = 6.

GMM uses a diagonal covariance structure.

### 4. Internal Evaluation

Clustering performance is evaluated using:

- **Silhouette Score** — higher values indicate better cluster separation.
- **Davies–Bouldin Index** — lower values indicate more compact and better-separated clusters.
- **Bayesian Information Criterion (BIC)** — used to compare GMM models with different numbers of components on the same PCA representation.

### 5. External Evaluation

The resulting clusters are compared with PAM50 molecular subtype labels using:

- Adjusted Rand Index (ARI)
- Normalized Mutual Information (NMI)

PAM50 labels are not used during model training or clustering.

## Results

### Internal Clustering Evaluation

For PCA with 50 components and K = 2:

| Algorithm | Silhouette Score | Davies–Bouldin Index |
|---|---:|---:|
| K-Means | 0.251 | 1.590 |
| GMM | 0.257 | 1.514 |

GMM achieved slightly better internal clustering metrics than K-Means for this configuration.

Increasing the PCA dimensionality to 183 components reduced clustering performance for both algorithms, with a particularly pronounced decrease for GMM.

### External Evaluation Using PAM50

For PCA with 50 components:

| Algorithm | ARI | NMI |
|---|---:|---:|
| K-Means | 0.358 | 0.479 |
| GMM | 0.322 | 0.472 |

Both algorithms identified clusters strongly associated with the Basal-like subtype.

- K-Means assigned 140 out of 141 Basal-like samples to one cluster.
- GMM assigned 137 out of 141 Basal-like samples to one cluster.

However, Luminal A and Luminal B samples were assigned to the same cluster and were not distinguished from each other.

## Limitations

- The Silhouette Scores indicate relatively weak cluster separation.
- Only two PCA dimensionalities were investigated.
- Only a limited range of cluster numbers was tested.
- GMM was evaluated using diagonal covariance matrices.
- PCA preserves statistical variance, which does not necessarily correspond to biologically meaningful variation.
- PAM50 is derived from gene expression data; therefore, its agreement with the discovered clusters is not fully independent biological validation.
- The identified clusters should not be interpreted as clinically validated molecular subtypes.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- PyArrow
- Jupyter Notebook

## Repository Structure

```text
.
├── hiseq_analysis.ipynb
├── hiseq.parquet
└── README.md