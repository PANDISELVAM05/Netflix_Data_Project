# Netflix Data Project
# Project Overview

The Netflix Data Project focuses on analyzing and visualizing data from the Netflix Movies and TV Shows Dataset available on Kaggle.
The goal is to uncover insights about Netflix’s content trends — including genres, ratings, release years, durations, and types — through a complete data analytics workflow.

This project follows a structured pipeline:
Data Collection → Data Cleaning → Data Transformation → Exploratory Data Analysis (EDA) → Data Visualization

# Project Workflow
# Data Collection

The dataset was collected from Kaggle, containing information about Netflix movies and TV shows.

The dataset includes columns such as:

type (Movie / TV Show)

title

director

country

release_year

rating

duration

date_added

Goal: Understand content trends and viewer distribution based on rating, type, and duration.

# Data Cleaning

Removed missing or null values for important columns like rating, country, and duration.

Dropped duplicates and standardized text fields.

Cleaned and reformatted columns such as duration and date_added for consistency.

Libraries used: pandas, numpy

# Data Transformation

Extracted year and month from the date_added column.

Encoded categorical variables for further analysis.

Grouped and aggregated data by rating, type, director, and duration to derive meaningful patterns.

Tools used: pandas, datetime, sklearn.preprocessing

# Exploratory Data Analysis (EDA)

Conducted statistical analysis to explore the relationship between content type, ratings, and release trends.

Identified top-rated directors, most common ratings, and content growth over time.

Found that TV-MA and TV-14 dominate Netflix’s library, reflecting mature audience trends.

Techniques Used: Correlation analysis, grouping, pivot tables, descriptive analytics.

# Data Visualization

Created an interactive dashboard using Power BI and Python visualization libraries.

The dashboard provides insights into Netflix’s content distribution and viewer ratings.

Visuals include:

 Sum of Ratings by Type (Pie Chart)

 Sum of Ratings by Month (Area Chart)

 Sum of Ratings by Year (Line Chart)

 Sum of Ratings by Director (Bar Chart)

 Sum of Ratings by Rating Category (Bar Chart)

 Sum of Ratings by Duration (Scatter Chart)

# Tools & Technologies Used

Python → pandas, numpy, matplotlib, seaborn, plotly

Power BI → interactive dashboard creation

Kaggle → data source

Google Colab / Jupyter Notebook → data cleaning and analysis

# Key Insights

TV Shows make up nearly 97% of the total content.

TV-MA and TV-14 ratings dominate Netflix’s content library.

Sharp content growth is observed after 2016, peaking around 2020.

Top directors consistently produce high-performing content.

# Outcome

Built an interactive analytics dashboard for Netflix’s content trends.

Strengthened skills in data preprocessing, analysis, and visualization.

Gained insights into how Netflix tailors its content for different audience segments.

# Future Scope

Implement recommendation system models using machine learning.

Predict upcoming popular genres or ratings using time-series forecasting.

Deploy dashboard on a web interface for public interaction.
