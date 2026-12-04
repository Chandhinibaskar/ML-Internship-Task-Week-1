# ML Internship - Week 1: Explore a Dataset

This project is my Week 1 task for the Machine Learning internship at Yuva Intern. The goal is to load a dataset with pandas, understand its structure, and visualize it.

## Dataset
Titanic dataset, loaded directly with seaborn (`sns.load_dataset('titanic')`). It contains passenger details such as age, sex, class, fare and whether they survived.

## What the notebook covers
1. Loading the data with pandas
2. Checking the shape, column data types, missing values and basic statistics
3. Four visualizations made with matplotlib and seaborn

## Charts and what they show
- **Histogram of age:** most passengers were between 20 and 40 years old.
- **Correlation heatmap:** passenger class has the strongest link to survival, and fare and class are negatively correlated.
- **Survival by sex:** women survived at a much higher rate than men.
- **Fare by passenger class:** first class paid far higher and more varied fares than third class.

## Tools used
Python, pandas, matplotlib, seaborn, Google Colab

## How to run
Open `week1_titanic_exploration.ipynb` in Google Colab or Jupyter Notebook and run all cells from top to bottom.

## Author
Chandhini Baskar
