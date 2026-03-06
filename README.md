# Personality-Based Clustering of Young People

A clustering project using the **Young People Survey** dataset to look for psychological profiles in a sample of 15–30 year olds from Slovakia.

---

## What this is about

I was curious whether people naturally fall into different psychological "types" based on their personality, fears and some behavioral patterns -- without any labels or predefined groups. Just give the algorithm the data and see if it finds any structure.

I used K-Means and Hierarchical clustering, compared them on three metrics, and then tried to make sense of the groups it found. One of the results was honestly a bit surprising (the gender thing in Cluster 3), so I did an extra follow-up analysis to check if it was real or just an artifact.

---

## Dataset

**Young People Survey (YPS)** -- collected in Slovakia in 2013, 1010 respondents aged 15 to 30, around 150 variables on personality, music taste, hobbies, fears, spending and demographics.

- Source: [Kaggle – Young People Survey](https://www.kaggle.com/datasets/miroslavsabo/young-people-survey)
- I picked 22 variables for this analysis (personality traits, phobias, technology use, spending)
- Rows with missing values were dropped -- that left **n = 934**

The dataset file (`YPS.csv`) is in this repo so you can run everything yourself.

---

## Variables (22 total)

| Group | Variables |
|---|---|
| Personality (10) | Workaholism, Empathy, Reliability, Hypochondria, Self-criticism, Decision making, Thinking ahead, Prioritising workload, Fake, Loss of interest |
| Phobias / Fear (7) | Flying, Darkness, Heights, Spiders, Snakes, Rats, Fear of public speaking |
| Technology (2) | Internet, PC |
| Spending (3) | Spending on looks, Spending on gadgets, Spending on healthy eating |

Everything is on a 1--5 Likert scale. I z-score standardised all variables before clustering so nothing dominates just because of its range.

---

## What I did

- Ran K-Means for k=2 to k=10, picked k=3 from the elbow curve + silhouette scores
- Ran Hierarchical clustering with Ward, Complete and Average linkage -- used Ward for the final comparison
- Compared both methods using Silhouette, Davies-Bouldin and Calinski-Harabasz scores
- Used Mann-Whitney U tests (non-parametric) for gender group comparisons in the EDA
- Used PCA just for visualising the clusters, not for the clustering itself
- When Cluster 3 came out 82% female I re-ran K-Means separately on females and males to check if the pattern was real

---

## Results

K-Means (k=3) did better on all three metrics and gave much more balanced group sizes.

| Method | Silhouette ↑ | Davies-Bouldin ↓ | Calinski-Harabasz ↑ |
|---|---|---|---|
| K-Means (k=3) | 0.062 | 3.100 | 68.01 |
| Hierarchical Ward (k=3) | 0.030 | 3.323 | 44.44 |

> The silhouette scores are quite low overall (below 0.09 for every k I tested). So the clusters are more like soft overlapping regions than clean separate groups -- I tried not to over-interpret them.

### The three groups

**Cluster 1 — The Strivers (n=308, 33%)**  
High on all the work and organisation variables -- Workaholism at 3.66, Reliability at 4.28. All phobia scores are below average. The most driven and least anxious group.

**Cluster 2 — The Disengaged (n=270, 29%)**  
Below average on basically everything. Workaholism is only 2.10 which is the biggest single deviation I found in any cluster profile. Slightly more into technology than the other two. Not really anxious, just kind of low on everything.

**Cluster 3 — The Anxious Empaths (n=356, 38%)**  
Highest on Empathy (4.08) and above average on all seven phobia variables. This group ended up being 81.7% female even though gender was never given to the algorithm. When I checked this by running the clustering separately inside each gender, the same high-phobia high-empathy cluster showed up in about 35% of females and 35% of males -- so it seems like a real pattern and not just because I mixed the two groups together.

---

## Repo structure

```
personality-clustering-yps/
├── Personality Based Clustering.ipynb   # full analysis, all steps
├── Personality Based Clustering.pdf     # notebook exported as PDF
├── YPS.csv                              # dataset (1010 rows, ~150 cols)
├── LICENSE
├── README.md
└── figures/
    ├── fig1_personality_dist.png        # histograms for 5 key personality vars
    ├── fig1b_all_distributions.png      # histograms for all 22 variables
    ├── fig2_correlations.png            # correlation matrix
    ├── fig3_gender_personality.png      # boxplots, gender vs personality
    ├── fig4_elbow.png                   # elbow curve + silhouette by k
    ├── fig5_kmeans_pca.png              # clusters projected onto PCA space
    ├── fig6_dendrograms.png             # Ward, Complete, Average dendrograms
    ├── fig7_cluster_heatmap.png         # standardised cluster profiles heatmap
    ├── fig8_radar.png                   # radar charts for personality variables
    └── fig_gender_stratified.png        # gender-stratified cluster profiles
```

---

## How to run it

Install the dependencies:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn scipy jupyter
```

Then open the notebook:

```bash
jupyter notebook "Personality Based Clustering.ipynb"
```

Python 3.9 or newer should be fine. No GPU needed.

---

## Main takeaways

- There are some tendencies toward different personality profiles in this data, but the silhouette scores are low so the groups are not cleanly separated
- The Anxious Empaths cluster (Cluster 3) is the clearest one -- high empathy, high phobias, and the fact that it came out 82% female without gender as an input was the most interesting thing I found
- Running the clustering inside each gender separately confirmed the pattern exists in both -- about a third of females and a third of males end up in a high-phobia high-empathy group
- K-Means and Hierarchical only agreed at ARI = 0.19, which basically means the two methods are barely agreeing beyond chance -- a sign there's no very strong group structure in this data to begin with
- Personality is continuous, people don't fall into boxes, and I wouldn't use these clusters to say anything definitive about any individual person

---

## License

MIT

## License

MIT — free to use, modify, and share.
