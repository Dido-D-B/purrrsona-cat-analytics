# Purrrsona - Cat Analytics

<img width="2932" height="1772" alt="image" src="https://github.com/user-attachments/assets/02ce28cb-e2cc-4028-98a0-97f1b24fbcd7" />

Purrrsona is a data analytics project that explores **feline personality traits** using unsupervised machine learning.

By applying **PCA** and **K-Means clustering** to a large behavioral dataset, this project identifies **six distinct cat personality types** (“purrrsonas”) and brings them to life through a Tableau data story.

The goal of this project is to demonstrate:

- structured EDA and feature engineering
- dimensionality reduction with PCA
- cluster evaluation and interpretation
- translating ML results into clear, human-friendly insights

## Dataset

- **Source**: University of Helsinki — Feline Behavioral Study (Mikkola et al., 2021)
- **Observations**: 4,235 cats
- **Breed groups**: 26
- **Behavioral variables**: 143 owner-reported traits

The dataset captures a wide range of feline behaviors, including *sociability*, *fear responses*, *curiosity*, *grooming stress*, *playfulness*, and *adaptability*.

## Methodology Overview

### Exploratory Data Analysis & Feature Engineering

- Data cleaning and validation
- Aggregation of raw behavioral variables into thematic behavior scores
- Scaling and preparation for dimensionality reduction

📓 **Notebook**: `01_eda_and_feature_engineering.ipynb`

### Dimensionality Reduction (PCA)

- Applied Principal Component Analysis to reduce dimensionality
- Retained components explaining the majority of variance
- Enabled visual exploration of personality patterns

📓 **Notebook**: `02_pca_clustering.ipynb`

📈 **Visuals**: `pca_cummulative_variance.png`

### Clustering (K-Means)

- Evaluated optimal cluster count using:
- Elbow Method
- Silhouette Scores
- Selected **k = 6** as the most interpretable and stable solution

📓 **Notebook**: `02_pca_clustering.ipynb`

📈 **Visuals**:

- `elbow_plot_kmeans.png`
- `silhouette_scores.png`
- `kmeans_k6.png`

### Cluster Profiling & Persona Creation

Each cluster was analyzed across behavioral dimensions and translated into an intuitive cat personality archetype:

| **Cluster** | **Purrrsona** |
|-------------|---------------|
| 0 | The Adventurer |
| 1 | The Chaotic Gremlin |
| 2 | The Social Butterfly |
| 3 | The Sensitive Soul |
| 4 | The Gentle Observer |
| 5 | The Comfort Seeker |

📓 **Notebook**: `03_cluster_profiles.ipynb`

📁 **Persona visuals**: `cluster0.png` → `cluster5.png`

## The Six Purrrsonas

Each purrrsona includes:

- a narrative description
- key behavioral strengths
- relative trait scores
- breed distribution context

These profiles transform abstract clusters into relatable, interpretable insights — a crucial step when communicating ML results to non-technical audiences.

## Tableau Data Story

The final results are presented in an interactive Tableau Story, including:

- dataset overview
- demographic distributions
- breed distribution across purrrsonas
- PCA visualization of personality space
- detailed persona cards with behavioral scores
- radar plot of personas

**Tableau Assets**

- radar_chart_tableau.csv
- feline_dataset_with_purrrsonas.csv

🔗 You can find the Tableau story [here](https://public.tableau.com/app/profile/dido.de.boodt/viz/Purrrsona-Cat-Personality-Analytics/Story1).

## Project Structure

```
purrrsona_cat_analytics/
│
├── data/
│   ├── raw/                  # Original dataset
│   ├── processed/            # Feature-engineered & PCA datasets
│   └── final/                # Dataset with cluster labels & purrrsonas
│
├── notebooks/
│   ├── 01_eda_and_feature_engineering.ipynb
│   ├── 02_pca_clustering.ipynb
│   └── 03_cluster_profiles.ipynb
│
├── visuals/                  # PCA, clustering & persona visuals
│
├── requirements.txt
└── README.md                 # This file
```

## Tech Stack

- **Python**: pandas, numpy, scikit-learn, matplotlib
- **Machine Learning**: PCA, K-Means
- **Visualization**: Tableau
- **Environment**: Jupyter Notebook

## Key Takeaways

* Unsupervised learning can uncover meaningful behavioral patterns without labels
* PCA is essential for making high-dimensional behavioral data interpretable
* Clustering results gain real value only when paired with clear storytelling
* Translating ML output into personas bridges the gap between data science and real-world understanding

