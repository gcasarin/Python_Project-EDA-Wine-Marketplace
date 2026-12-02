# Python_Project-EDA-Wine-Marketplace


### Table of Contents

- [Project Overview](#project-overview)
- [Data Sources](#data-sources)
- [Tools](#tools)
- [Libraries Used](#libraries-used)
- [Data Cleaning and Manipulation](#data-cleaning-and-manipulation)
- [Exploratory Data Analysis](#exploratory-data-analysis)
- [Analysis Results ](#analysis-results)
- [Links and Sources](#links-and-sources)



### Project Overview

Imagine wanting to create a *data-driven marketplace* that connects small local producers with wine lovers worldwide. The core of this project is the analysis of **two vast datasets, containing roughly 300,000 wine reviews**, with details on variety, origin, vineyard, price, and description.

The main goal of this exploratory data analysis (EDA) is to unveil the secrets hidden within this data. I've delved deep to:
- *Identify trends*: Discovering the most popular wine varieties and vineyards and how prices behave for the most common types.
- *Evaluate quality*: Analyzing wines with the highest scores, especially those that achieved a perfect score of 100, and comparing performance across different countries, regions, and vintages.
- *Uncover hidden gems*: I searched for wines with the best quality-price ratio, also allowing for personalized searches based on keywords in the description or recommendations from top sommeliers.
- *Spot outliers*: I examined the price distribution to better understand the market and identify any outliers that could distort the perception of value.

The insights gained from this analysis form the foundation for defining the marketplace's sales strategy, ensuring its success and offering users a unique and personalized experience. This project is a concrete example of how data analysis can turn an idea into a winning business reality.

![wine-picture](https://github.com/GabryGit/Python_Project-EDA-Wine-Marketplace/blob/main/Resources/vino.jpg)


### Data Sources

The data used for the analysis have been taken by this Kaggle datasets [https://www.kaggle.com/datasets/zynicide/wine-reviews](https://www.kaggle.com/datasets/zynicide/wine-reviews). More in detail:

- winemag-data-130k-v2.csv, which contains 10 columns and 130k rows of wine reviews.
- winemag-data_first150k.csv, which contains 10 columns and 150k rows of wine reviews.

Datasets features are about informations on wines reviewed, such as the country the wine is from, the wine designation, the number of points WineEnthusiast rated the wine on a scale of 1-100, the cost for a bottle of the wine, etc...



### Tools

- Python - Data Cleaning, Exploratory Data Analysis, Data Visualisation



### Libraries Used

- Pandas
- Numpy
- Matplotlib
- Seaborn
- Plotly


  
### Data Cleaning and Manipulation

In the initial data preparation phase, we performed data cleaning and formatting, removing duplicated records and useless for the analysis columns.
We created a unique dataframe merging the two cleaned datasets. Later, we extracted the vintage of the bottle from the column 'Title' (which describes the wine label), and created a new feature named 'Vintage', usefull for the analysis.



### Exploratory Data Analysis

The first part of data exploration focused on identifying the statistical features of the dataset, analyzing elements such as the distribution of prices and scores of the reviewed wines (univariate analysis) and the correlation between variables like the wine score and its price (data correlation).

Even with the insights gained from this preliminary phase, the subsequent analysis focused on answering project-specific questions, such as:

- What are the top-rated wines by producing country?
- What is the average bottle price for the top 10 wine varieties?
- What are the best wines by vintage?
- What are the best value-for-money wines (with selectable price)?
- What are the best wines containing a certain keyword (e.g., 'dry') in the description?

To get easily interpretable and visually impactful answers from the data, plots were created using the matplotlib libraries.
  


### Analysis Results 

Charts can be used to get business insights for the marketplace, such as high-demand products and trending categories. You find them inside the [[Notebook]](https://github.com/GabryGit/Python_Project-EDA-Wine-Marketplace/blob/main/Python_Project-EDA-Wine-Marketplace.zip).

![https://github.com/GabryGit/SQL-Project-Global-sustainable-development/blob/main/Charts/Q13.2.png](https://github.com/GabryGit/Python_Project-EDA-Wine-Marketplace/blob/main/Resources/Migliori_vini_per_paese.png)

![https://github.com/GabryGit/SQL-Project-Global-sustainable-development/blob/main/Charts/Q5.png](https://github.com/GabryGit/Python_Project-EDA-Wine-Marketplace/blob/main/Resources/variet%C3%A0_vini_recensiti.png)

![https://github.com/GabryGit/Python_Project-EDA-Wine-Marketplace/blob/main/charts/correlazione_prezzo_punteggio.png](https://github.com/GabryGit/Python_Project-EDA-Wine-Marketplace/blob/main/Resources/Resources/price_score_correlation.png)



### Links and Sources
[[Notebook in Google Colab]](https://github.com/gcasarin/Python_Project-EDA-Wine-Marketplace/blob/main/Python_Project_EDA_Wine_Marketplace.ipynb)

[[Data Analytics Master-Start2Impact University]](https://www.start2impact.it/master/data-science-analytics/)
