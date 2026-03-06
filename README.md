# Personality-Based Clustering of Young People

Exploratory unsupervised learning project using the **Young People Survey** dataset to find psychological profiles among 15–30 year olds in Slovakia.

---

## What This Project Does

I wanted to see if people naturally fall into distinct psychological "types" based on their personality traits, fears, and behavioral patterns — without telling the algorithm the answer in advance. This is a pure clustering problem: no labels, no predefined groups, just letting the data show structure if there is any.

The analysis uses **K-Means** and **Hierarchical clustering**, compares them using three internal validation metrics, and interprets the resulting groups. There's also a follow-up investigation into a surprising gender pattern found in one of the clusters.

---

## Dataset

**Young People Survey (YPS)** — collected in Slovakia in 2013, 1,010 respondents aged 15–30, 150 variables covering personality, music preferences, hobbies, fears, spending habits, and demographics.

- Source: [Kaggle – Young People Survey](https://www.kaggle.com/datasets/miroslavsabo/young-people-survey)
- This project uses a 22-variable subset (personality traits, phobias, technology interests, spending)
- After removing rows with missing values: **n = 934**

The CSV (`YPS.csv`) is included in this repo.

---

## Variables Used (22 total)

| Group | Variables |
|---|---|
| Personality (10) | Workaholism, Empathy, Reliability, Hypochondria, Self-criticism, Decision making, Thinking ahead, Prioritising workload, Fake, Loss of interest |
| Phobias/Fear (7) | Flying, Darkness, Heights, Spiders, Snakes, Rats, Fear of public speaking |
| Technology (2) | Internet, PC |
| Spending (3) | Spending on looks, Spending on gadgets, Spending on healthy eating |

All variables are on a 1–5 Likert scale. Variables were standardized (z-score) before clustering.

---

## Methods

- **K-Means** — tested k=2 through k=10, selected k=3 based on elbow curve and silhouette scores
- **Hierarchical (Ward linkage)** — three linkage methods compared (Ward, Complete, Average); Ward used for final comparison
- **Model comparison** — Silhouette score, Davies-Bouldin index, Calinski-Harabasz index
- **Statistical tests** — Mann-Whitney U (non-parametric) for gender comparisons
- **Dimensionality reduction** — PCA for cluster visualization only (not used in clustering itself)
- **Gender stratified analysis** — K-Means run separately on female and male subsamples to investigate a surprising cluster composition

---

## Results

K-Means (k=3) outperformed Hierarchical on all three metrics and produced more balanced cluster sizes.

| Method | Silhouette ↑ | Davies-Bouldin ↓ | Calinski-Harabasz ↑ |
|---|---|---|---|
| K-Means (k=3) | 0.062 | 3.100 | 68.01 |
| Hierarchical Ward (k=3) | 0.030 | 3.323 | 44.44 |

### The Three Clusters

**Cluster 1 — The Strivers (n=308, 33%):**
High on all work/organisation variables (Workaholism 3.66, Reliability 4.28). Below average on all phobias. The most motivated and least anxious group.

**Cluster 2 — The Disengaged (n=270, 29%):**
Below average on almost everything. Workaholism drops to 2.10 — the largest single deviation found in any cluster. Slightly above average on technology use. Not anxious, just generally low engagement.

**Cluster 3 — The Anxious Empaths (n=356, 38%):**
Highest on Empathy (4.08) and all seven phobia variables. 81.7% female, despite gender never being an input. This pattern is investigated in the gender stratified analysis and is linked to pre-existing gender differences in empathy and fear-related variables.

> Note: Silhouette scores are low throughout (< 0.09), meaning the clusters are soft regions in the data, not clean separate groups. All profiles should be read as tendencies, not fixed categories.

---

## Files

```
├── Personality Based Clustering.ipynb   # Main analysis notebook
├── Personality Based Clustering.pdf     # Exported PDF of the notebook
├── YPS.csv                              # Dataset
├── report.tex                           # Written report (LaTeX source)
├── fig1_personality_dist.png            # Key personality variable distributions
├── fig1b_all_distributions.png          # All 22 variable distributions
├── fig2_correlations.png                # Correlation matrix
├── fig3_gender_personality.png          # Gender comparison boxplots
├── fig4_elbow.png                       # Elbow curve + silhouette scores
├── fig5_kmeans_pca.png                  # K-Means clusters in PCA space
├── fig6_dendrograms.png                 # Ward, Complete and Average dendrograms
├── fig7_cluster_heatmap.png             # Standardised cluster profiles (heatmap)
├── fig8_radar.png                       # Radar charts for the five personality vars
└── fig_gender_stratified.png            # Gender-stratified cluster profiles
```

---

## Setup

```bash
pip install pandas numpy scikit-learn matplotlib seaborn scipy scipy jupyter
```

Then open the notebook:

```bash
jupyter notebook "Personality Based Clustering.ipynb"
```

Python 3.9+ recommended. No GPU required.

---

## Key Findings

- People do show some tendency toward different psychological profiles, but the evidence is weak (silhouette < 0.1)
- The clearest cluster is the high-empathy, high-phobia group — and it ended up 82% female without gender being an input
- When the clustering is run separately for females and males, the same anxious-empathic pattern appears in ~35% of each gender — so it's a real personality tendency, not just a gender separation artifact
- The two methods (K-Means and Hierarchical) only agree at ARI = 0.19, meaning there's genuinely no strong group structure in this data
- Personality is continuous and messy, and these clusters should not be over-interpreted

---

## License

MIT — free to use, modify, and share.
