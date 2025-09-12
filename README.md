# Python_Project-EDA-Wine-Marketplace


### Table of Contents

- [Project Overview](#project-overview)
- [Data Sources](#data-sources)
- [Tools](#tools)
- [Libraries Used](#libraries-used)
- [Data Cleaning and Preparation](#data-cleaning-and-Preparation)
- [Exploratory Data Analysis](#exploratory-data-analysis)
- [Analysis Results ](#analysis-results)
- [Limitations](#limitations)
- [Links and Sources](#links-and-sources)



### Project Overview

Imagine wanting to create a *data-driven marketplace* that connects small local producers with wine lovers worldwide. The core of this project is the analysis of **two vast datasets, containing roughly 300,000 wine reviews**, with details on variety, origin, vineyard, price, and description.

The main goal of this exploratory data analysis (EDA) is to unveil the secrets hidden within this data. I've delved deep to:
- *Identify trends*: Discovering the most popular wine varieties and vineyards and how prices behave for the most common types.
- *Evaluate quality*: Analyzing wines with the highest scores, especially those that achieved a perfect score of 100, and comparing performance across different countries, regions, and vintages.
- *Uncover hidden gems*: I searched for wines with the best quality-price ratio, also allowing for personalized searches based on keywords in the description or recommendations from top sommeliers.
- *Spot outliers*: I examined the price distribution to better understand the market and identify any outliers that could distort the perception of value.

The insights gained from this analysis form the foundation for defining the marketplace's sales strategy, ensuring its success and offering users a unique and personalized experience. This project is a concrete example of how data analysis can turn an idea into a winning business reality.

![(https://github.com/GabryGit/SQL-Project-Global-sustainable-development/blob/main/Charts/Q6.png](https://github.com/GabryGit/Python_Project-EDA-Wine-Marketplace/blob/main/vino.jpg)


### Data Sources

The data used for the analysis have been taken by this Kaggle datasets [https://www.kaggle.com/datasets/zynicide/wine-reviews](https://www.kaggle.com/datasets/zynicide/wine-reviews). More in detail:

- winemag-data-130k-v2.csv, which contains 10 columns and 130k rows of wine reviews.
- winemag-data_first150k.csv, which contains 10 columns and 150k rows of wine reviews.

Datasets features are about informations on wines reviewed, such as the country that the wine is from, the wine designation, the number of points WineEnthusiast rated the wine on a scale of 1-100, the cost for a bottle of the wine, etc...



### Tools

- Python - Data Cleaning, Exploratory Data Analysis, Data Visualisation



### Libraries Used

- Pandas
- Numpy
- Matplotlib
- Seaborn
- Plotly


  
### Data Cleaning and Preparation

In the initial data preparation phase, we performed data cleaning and formatting, removing duplicated records and useless for the analysis columns.
We created a unique dataframe merging the two cleaned datasets.



---------------------------------------------------------------------------------------------------------------------------------------------------
### Exploratory Data Analysis

EDA involved exploring the data to answer key questions, such as:

- Q1. "What are the top 10 countries that emitted the highest percentage of global CO₂ in 2023?"
- Q2. "Is there a correlation between CO₂ emissions and the amount of agricultural land in a country?"
- Q3. "Assessment of the impact of fossil fuel energy and clean energy (nuclear and renewables) on CO₂ emissions, averaged over the last 10 years."
- ...
- Q7. "Comparison between average GDP growth and average energy consumption per capita growth from 2000 to 2020."
- ...
- Q10. "Comparison of population aging between developed and developing countries."
- ...
- Q12. "Correlation between a country's economy and its healthcare situation."
- ...
- Q13.2 "Number of victims and missing migrants per year, divided by category."
- ...
  


### Analysis Results 

The answers to the various analysis questions are within the [[SQL script]](https://github.com/GabryGit/SQL-Project-Global-sustainable-development/blob/main/SQL_Project-Global_Sustainable_Developement.sql), at the end of each query used to extract the necessary data. The resulting charts/tables from the various queries are also stored in this [[folder]](https://github.com/GabryGit/SQL-Project-Global-sustainable-development/tree/main/Charts). 

![Q5-Chart](https://github.com/GabryGit/SQL-Project-Global-sustainable-development/blob/main/Charts/Q5.png)
![Q13.2-Chart](https://github.com/GabryGit/SQL-Project-Global-sustainable-development/blob/main/Charts/Q13.2.png)

### Limitations

Missing values spotted on 'Global Data on Sustainable Energy' dataset to be cleaned.



### Links and Sources
[SQL script](https://github.com/GabryGit/SQL-Project-Global-sustainable-development/blob/main/SQL_Project-Global_Sustainable_Developement.sql)

[[Data Analytics Master-Start2Impact University]](https://www.start2impact.it/master/data-science-analytics/)
