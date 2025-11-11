# Climate Vulnerability and Socioeconomic Impact Across Global Regions
global climate vulnerability research

Final Project Proposal Outline
Course: UN5550 Fall 2025 Student: Group 4 Title: Climate Vulnerability and Socioeconomic Impact Across Global Regions

1. Introduction and Motivation
There is a disproportionate impact of climate change on areas with low socioeconomic resilience. This study examines the relationships between data like GDP per capita, HDI, health spending and climate stressors, such as temperature anomalies, CO₂ emissions, and sea level rise. Comprehending these connections is essential for pinpointing areas at risk and guiding international policy and resource distribution.

2. Existing Approaches / Literature Review
The Sixth Assessment Report of the IPCC emphasizes the necessity for comprehensive socioeconomic analysis while highlighting regional differences in climate vulnerability.

UNDP Human Development Reports examine how development and climate interact, but they don't provide detailed regional analysis.

A new Kaggle research on climate indicators ignores interpretability and socioeconomic integration in favor of using machine learning (ML) for prediction.

Although these works offer fundamental insights, they frequently lack comprehensive socioeconomic background and spatial granularity.

3. Methodology
Data Cleaning: Handle missing values and guarantee consistency using pandas, numpy, and missingno.

Outlier Detection: Identify abnormalities in economic and climatic data using boxplots, Z-score, and IQR.

EDA: Sweetviz and pandas-profiling for automated trend identification and profiling.

Visualization: Dynamic and spatial visualizations with matplotlib, seaborn, plotly, folium, and GeoPandas.

Spatial Analysis: Map susceptibility zones in Sub-Saharan Africa, South Asia, and Northern Europe using GIS tools (GeoPandas, QGIS).

Composite Climate Vulnerability Index (CCVI):

Weighting will be determined through a combination of equal weights for baseline comparability and Principal Component Analysis (PCA) to test data-driven weighting schemes.

Expert judgment may be incorporated to adjust weights for policy relevance.

Validation & Sensitivity Analysis:

Conduct robustness checks by varying weighting schemes (equal weights vs PCA).

Perform sensitivity analysis to assess how results change with different normalization methods (MinMax vs z-score).

Cross-validate findings against existing vulnerability indices (e.g., ND-GAIN).

Transparency, repeatability, and interoperability with publicly available datasets are the main criteria used to choose tools.

4. Expected Results / Outcomes
Identification of regions with high climate stress and low socioeconomic resilience.

Interactive maps visualizing vulnerability clusters.

Insights into policy prioritization and resource allocation.

Scalable framework for future climate-socioeconomic studies.

Time-Series Extension: Preliminary exploration of temporal trends (2000–2020) to ensure continuity with the conclusion and highlight evolving vulnerability patterns.

5. Database / Data Source
Climate Data: NASA Earth Data, World Bank Climate Portal (temperature, precipitation, Carbon dioxide, sea level).

Socioeconomic Data: UNDP HDI, World Bank GDP and health expenditure.

Access: All datasets are publicly available and downloadable in CSV or GeoJSON formats.

Preprocessing: Standardization, normalization, and spatial alignment using GIS tools and Python.

6. Discussion / Conclusion
This study bridges climate science and socioeconomic analysis using spatial data science. Challenges include data heterogeneity and regional gaps. Future work may incorporate time-series modeling and policy simulations. The project contributes to global resilience planning and academic discourse on climate equity.

7. References
[1] IPCC, “Climate Change 2023: Synthesis Report,” Intergovernmental Panel on Climate Change, 2023. [2] UNDP, “Human Development Report 2022,” United Nations Development Programme, 2022. [3] J. Smith, “Global Climate Indicators Dataset,” Kaggle, 2021. [Online]. Available: https://www.kaggle.com/datasets
