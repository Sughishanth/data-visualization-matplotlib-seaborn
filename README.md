# Data Visualization with Matplotlib & Seaborn

## Project Overview
This project focuses on analyzing and visualizing the Seaborn Tips dataset using Python, Matplotlib, and Seaborn.

The project presents meaningful insights through different types of visualizations.

## Dashboard Preview

![Data Visualization Dashboard](images/tips_dashboard.png)

## Objectives
- Understand data distribution using histograms.
- Compare tip amounts using box plots.
- Analyze relationships using scatter plots.
- Identify correlations using heatmaps.
- Compare average tips using bar charts.

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Dataset
**Seaborn Tips Dataset**

The dataset contains 244 records and 7 columns, including:
- Total Bill
- Tip
- Sex
- Smoker
- Day
- Time
- Size

## Visualizations

1. Histogram – Distribution of Total Bills.
2. Box Plot – Tips Distribution by Day.
3. Scatter Plot – Relationship Between Total Bill and Tip.
4. Heatmap – Correlation Between Numerical Variables.
5. Bar Chart – Average Tip by Day.

## Project Structure

```text
data-visualization-matplotlib-seaborn/
│
├── notebooks/
│   └── data_visualization.ipynb
│
├── images/
│   └── tips_dashboard.png
│
├── README.md
├── requirements.txt
└── observations.md
```

## Key Findings
- Restaurant bills are concentrated in lower bill ranges.
- Tip distributions vary across days.
- Total bill and tip generally have a positive relationship.
- Total bill and tip show a positive correlation.
- Average tip amounts differ across days.

## How to Run

1. Clone this repository.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Open the Jupyter notebook:

```bash
jupyter notebook
```

4. Run `data_visualization.ipynb`.

## Conclusion
This project demonstrates how Python visualization libraries can be used to explore datasets, identify patterns, and communicate meaningful information through charts.

---

**Project Category:** Data Science & AI  
**Project:** 02 – Data Visualization with Matplotlib & Seaborn
