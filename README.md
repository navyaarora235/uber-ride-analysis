# Uber Rides Data Analysis

Exploratory data analysis of 1,155 Uber rides (2016) using Python.

## Tools
pandas, NumPy, Matplotlib, Seaborn, scikit-learn

## What I did
- Cleaned the data: filled missing purposes, parsed mixed-format dates, removed a summary row and duplicates
- Created features: hour, time of day (Morning/Afternoon/Evening/Night), month and weekday
- Visualized rides by category, purpose, time of day, month, weekday and distance
- Built a correlation heatmap using one-hot encoding

## Key findings
- Most rides are for business (about 1,075 vs about 80 personal)
- Meetings and meals/entertainment are the most common recorded purposes
- Afternoon is the busiest time of day, and Friday is the busiest weekday
- December, August and November have the most rides; September has the fewest
- The typical ride is about 6 miles, and rides over 20 miles are rare

## Files
- `uber_rides_analysis.ipynb`: the full analysis notebook
- `UberDataset.csv`: the dataset

## Dataset
Dataset and project idea from the GeeksforGeeks tutorial "Uber Rides Data Analysis using Python".
