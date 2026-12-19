# MBG Distribution Mapping: Hierarchical Clustering & Interactive Dashboard

## Description
Indonesia's Free Nutritious Meal (MBG) program must reach millions of children across
regions with very different poverty levels, food security, and school infrastructure.
This project groups 485 districts/cities into clusters with similar characteristics to
support priority-setting, then turns the result into a public interactive map so that
non-technical stakeholders can explore it too.

## Goal
- Which hierarchical clustering method best groups regions for MBG planning?
- Which regions need the most urgent attention?
- How can clustering results be made transparent and accessible beyond static tables?

## Dataset
- 540 districts/cities in 38 provinces; 485 retained after listwise deletion of missing values
- Four variables: poverty rate (BPS, 2024), Food Security Index (Badan Pangan Nasional, 2024), number of schools, and number of school-age children (DAPODIK, 2024)
- Sources merged by district name and official BPS administrative code

## Tools and Technique
- **Python (pandas):** merging three official sources, cleaning, and standardizing (Z-score)
- **Variance Inflation Factor (VIF):** checking multicollinearity among the four variables
- **Hierarchical clustering (SciPy/scikit-learn):** comparing single, complete, average, and Ward linkage
- **Silhouette Score, Davies-Bouldin, Calinski-Harabasz:** choosing the method and number of clusters
- **Multiscale bootstrap (AU p-value):** checking cluster stability
- **Streamlit & Folium:** building the interactive map dashboard

## Key Insights
- **Average linkage with 5 clusters** gave the most appropriate structure (Silhouette = 0.4117), with support from other validity indices.
- **Cluster 1 (31 districts/cities) is top priority:** highest poverty rate and lowest food security.
- **Cluster 2 (446 districts/cities)** holds most regions, close to the national average.
- **Sukabumi and Bogor form single-member clusters** because their school counts and student numbers are far above the rest, so they are best treated as large-scale outliers for planning.
- **Caveat:** average linkage produced one dominant cluster, and the two singleton clusters had the lowest stability (AU 61.2% and 58.7%).

**Live dashboard:** https://clusteringmbg.streamlit.app/

## My Role
Group project. I worked mainly on data processing, the dashboard, and the essay. The work was entered in the Gammafest Essay Statistics Competition (2nd place) and later published: *JITK (Jurnal Ilmu Pengetahuan dan Teknologi Komputer)*, Vol. 12 No. 2, Nov 2026, DOI: 10.33480/jitk.v12i2.8578.

## Presentation Slide
![Slides overview](slides/overview.png)
[Full slides (PDF)](slides/presentation.pdf) · [Published paper (PDF)](report/paper.pdf)
