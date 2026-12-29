   # THE ANDROID APP MARKET 
 Google Play Store Analysis

## Project Overview

This project focuses on analysing the Google Play Store ecosystem using Python.

The objective is to explore app categories, ratings, installations, pricing trends, estimated revenue and customer reviews.

Sentiment analysis is performed using TextBlob to classify user reviews into Positive, Negative and Neutral categories.

## Project Objectives

- Analyse Google Play Store app categories.
- Explore app ratings and installation trends.
- Compare free and paid applications.
- Analyse app pricing distribution.
- Estimate revenue by app category.
- Perform sentiment analysis on user reviews.
- Identify positive and negative review trends.
- Generate WordCloud visualizations.
- Create interactive charts using Plotly.

## Dataset

Two datasets are used:

1. Google Play Store Apps Dataset
2. Google Play Store User Reviews Dataset

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- TextBlob
- WordCloud
- Jupyter Notebook

## Data Cleaning

- Removed duplicate application records.
- Handled missing values.
- Removed invalid category records.
- Converted installation counts into numeric values.
- Converted app prices into numeric values.
- Converted app sizes into MB.
- Removed duplicate user reviews.
- Removed reviews with missing translated text.

## Exploratory Data Analysis

### 1. Category Analysis
Analysed the distribution of applications by category.

### 2. Rating Analysis
Explored app rating distributions and average ratings by category.

### 3. App Size vs Installs
Examined the relationship between application size and installations.

### 4. Pricing Analysis
Compared free and paid applications and analysed paid app prices.

### 5. Revenue Estimation
Estimated revenue using app price multiplied by installations.

### 6. Sentiment Analysis
Classified customer reviews into Positive, Negative and Neutral.

### 7. WordCloud Analysis
Visualized frequently used words in positive and negative reviews.

### 8. Interactive Visualizations
Created interactive charts using Plotly.

## Key Insights

- Identified the most saturated app category.
- Identified the category with the highest average rating.
- Compared positive and negative review sentiment.
- Calculated the percentage of free applications.
- Identified the most installed applications.

## Project Files

- Google_Play_Store_Analysis.ipynb
- requirements.txt
- data/
- outputs/

## How to Run This Project

1. Clone this repository.
2. Install the required libraries.
3. Open the Jupyter Notebook.
4. Ensure the original datasets are available in the data folder.
5. Run all notebook cells.

Install dependencies:

pip install -r requirements.txt

## Conclusion

This project helped develop practical skills in data cleaning, exploratory data analysis, visualization, sentiment analysis and extracting business insights
from real-world datasets.

