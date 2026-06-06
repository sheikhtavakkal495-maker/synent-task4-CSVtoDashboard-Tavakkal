# synent-task4-csvdashboard-yourname

## Problem Statement

Notebooks are useful for analysis but they are not easy to share with someone who does not know how to run code. The idea here was to build a simple dashboard where anyone can upload a CSV file and immediately see charts and summaries without writing a single line of code.

## Dataset Details

- Dataset: Iris Dataset (used for testing)
- Source: Kaggle
- Any structured CSV file can be used with the dashboard since it reads whatever is uploaded.
- Format: CSV

## Approach

I built the dashboard using Streamlit. The app has a file upload option and once a CSV is uploaded it displays the first few rows and basic statistics. The user can then select columns from a dropdown and the app generates a bar chart, histogram, or scatter plot depending on the column types. Numeric columns go to histograms and scatter plots while categorical columns are shown as bar charts.

## Results

- The app successfully loads any uploaded CSV and shows a data preview
- Charts update based on what the user selects
- Tested with the Iris dataset and everything worked as expected
- The app runs locally with a single command
