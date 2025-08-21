
# 📊 Global YouTube Insights

This project explores global YouTube channel statistics through data analysis and visualization techniques. The dataset provides insights into channel growth, earnings, viewership, and content categories across countries and continents. The analysis is implemented in Python using pandas, matplotlib, and seaborn.
## 📑 Project Structure


1. Setup & Data Loading
- Import required libraries: pandas, matplotlib, seaborn

- Load dataset

- Preview data

- Dataset overview

- Missing values check

2. Data Cleaning & Preprocessing
- Drop unwanted NaN rows in key columns

- Remove irrelevant columns 

- Ensure completeness in Category, Country, Channel_Type

- Rename columns with consistent naming scheme

- Convert Created_Year, Created_Month, Created_Date → proper types

- Construct Created_Time (datetime object)

- Drop redundant date columns

- Create continent grouping (Africa, Asia, Europe, etc.)
 
3. Exploratory Data Analysis (EDA)
- Key questions answered through visualizations:

  - Channel Type Distribution → value_counts, countplot

  - Subscribers vs. Video Views → scatterplot (relationship check)

  - Highest Monthly Earnings by Channel Type → boxplot

  - Earnings by Category → groupby with barplot + Top 5 Pie Chart

  - Earnings by Country → groupby with barplot + Top 5 Pie Chart

  - Growth Factors – pairplot: Created Time vs. Subscribers vs. Views

  - Viewership by Category → barplot

  - Upload Trends Over Time → lineplot (resampled by year if needed)

4. Correlation Analysis
- Filter dataset for numeric columns only

- Compute correlation matrix 

- Visualize with heatmap for insights into channel growth & revenue relationships


## 🛠 Technologies UsedPython

- Python

- Pandas – data manipulation

- Matplotlib & Seaborn – visualizations


## 📈 Key Insights

- Which categories generate the highest revenue globally

- Most popular channel types and their viewer engagement

- Leading countries in yearly earnings

- Relationship between subscribers, video views, and earnings

- Upload growth trends over time
## 🚀 How to Use

- Clone repository

- Install dependencies:

    ```bash
    pip install pandas matplotlib seaborn
    ```

- Place dataset Global YouTube Statistics.csv inside project directory

- Open and run the Jupyter Notebook step by step
## 📌 Future Improvements
- Integration of more recent datasets for trend updates

- Application of Machine Learning models for predictions (e.g., revenue forecasting)

- Interactive dashboards using Plotly or Streamlit
## References

Global YouTube Statistics 2023 

Kaggle.
https://www.kaggle.com/datasets/nelgiriyewithana/global-youtube-statistics-2023
