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
- **Python (pandas, statsmodels, scikit-learn, SciPy, seaborn):** data cleaning, multicollinearity check, standardization, hierarchical clustering (single, complete, average, Ward), cluster evaluation, and bootstrap stability testing.
- **Streamlit & Folium:** building the interactive map dashboard
- **Google Colab:** ran the analysis.

## Key Insights
- **Average linkage produced 5 priority clusters** that group the 485 districts/cities by poverty, food security, and school conditions.
- **Cluster 1 (31 districts/cities) is top priority:** highest poverty rate and lowest food security.
- **Cluster 2 (446 districts/cities)** holds most regions, with values close to the national average, so these regions are neither the most vulnerable nor the best off.
- **Bogor and Sukabumi form their own clusters** because they have far more schools and students than other districts. This matters for program planning because the number of meals, budget, and logistics needed there is much larger and cannot be planned like a typical district.
- **The most stable clusters were Cluster 2 (AU 99.8%) and Cluster 4 (97.5%).**

## Project Files
- [Presentation slides (PDF)](slides/MBG-Distribution-Mapping-presentation.pdf)
- [Published paper (PDF)](https://ejournal.nusamandiri.ac.id/index.php/jitk/article/view/8578)
- [Clustering analysis (notebook)](notebooks/MBG-Analysis.ipynb)
- [Live dashboard](https://clusteringmbg.streamlit.app/)
