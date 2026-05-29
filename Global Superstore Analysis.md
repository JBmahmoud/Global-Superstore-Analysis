# Global Superstore Sales Analysis

## Portfolio Summary

Global Superstore Sales Analysis is a Python data analysis and visualization project focused on understanding sales performance across time, products, countries, deal sizes, and order behavior.

This project demonstrates:

- Python-based data analysis with `pandas`
- Exploratory data visualization with `matplotlib` and `seaborn`
- Sales performance analysis across time, product lines, countries, and deal sizes
- Basic order grouping with K-Means clustering
- Presentation-ready chart outputs and a PowerPoint project summary

The project is not a web app or deployed dashboard. It is a local Python data visualization project designed for analysis, presentation, and portfolio review.

## Project Overview

The project uses a local CSV dataset containing sales transaction records. The main Python script loads the dataset, prepares the order date field, applies simple K-Means clustering, and generates a large collection of visualizations.

The repository also includes exported PNG chart images and a PowerPoint presentation created from the analysis.

Main project goals:

- Explore sales trends over time
- Compare sales performance by product line
- Analyze country and territory-level revenue patterns
- Understand deal-size distribution
- Explore relationships between quantity ordered, unit price, and sales value
- Use simple clustering to group orders by quantity and sales behavior

## Business Problem

How can sales data be analyzed to understand performance across time, products, countries, deal sizes, and order behavior?

This project approaches that question by using exploratory charts and basic clustering to identify visible sales patterns, compare business segments, and support a clearer presentation of the dataset.

## Dataset

Dataset path:

```text
data/sales_data_sample.csv
```

The dataset contains historical sales order records. During inspection, the file contained:

| Property | Value |
| --- | --- |
| Rows | 2,747 |
| Columns | 23 |
| Date column | `ORDERDATE` |
| Date range | 2003-01-06 to 2005-05-31 |
| Product lines | 7 |
| Countries | 19 |
| Deal sizes | Small, Medium, Large |
| Order statuses | Shipped, Disputed, In Process, Cancelled, On Hold, Resolved |

Important columns include:

| Column | Description |
| --- | --- |
| `ORDERNUMBER` | Order identifier |
| `QUANTITYORDERED` | Number of units ordered |
| `PRICEEACH` | Unit price |
| `ORDERLINENUMBER` | Line number within the order |
| `SALES` | Sales value |
| `ORDERDATE` | Order date |
| `STATUS` | Order status |
| `QTR_ID` | Quarter identifier |
| `MONTH_ID` | Month identifier |
| `YEAR_ID` | Year identifier |
| `PRODUCTLINE` | Product category or product line |
| `MSRP` | Manufacturer suggested retail price |
| `PRODUCTCODE` | Product code |
| `CUSTOMERNAME` | Customer name |
| `COUNTRY` | Customer country |
| `TERRITORY` | Sales territory |
| `DEALSIZE` | Deal-size category |

Known dataset note:

- `TERRITORY` has missing values in the inspected CSV. Territory-level analysis should be interpreted carefully.

## Tools and Technologies

| Category | Tools |
| --- | --- |
| Language | Python |
| Data analysis | pandas, numpy |
| Visualization | matplotlib, seaborn, plotly, squarify |
| Machine learning | scikit-learn |
| Presentation | PowerPoint |

## Project Structure

```text
global-superstore-sales-analysis/
|
|-- data/
|   `-- sales_data_sample.csv
|
|-- src/
|   `-- Final_Project_Visualization.py
|
|-- outputs/
|   `-- charts/
|       |-- 3D Scatter.png
|       |-- Area.png
|       |-- Bar country and terratory.png
|       |-- Bar product and size.png
|       |-- Boxplot.png
|       |-- Buble quantity vs sales.png
|       |-- Comparision.png
|       |-- Doghnut.png
|       |-- Facetgrid.png
|       |-- Gausse.png
|       |-- Heatmap.png
|       |-- Histogram.png
|       |-- Line_Chart.png
|       |-- Pie.png
|       |-- Radar.png
|       |-- Scatter price vs sales.png
|       |-- Scatter quantity vs sales.png
|       |-- Spider.png
|       |-- Treemap.png
|       `-- Violin.png
|
|-- presentation/
|   `-- Final_Presenatation_Visualization.pptx
|
|-- README.md
|-- requirements.txt
`-- .gitignore
```

Folder responsibilities:

| Path | Purpose |
| --- | --- |
| `data/` | Stores the source CSV dataset used by the Python script. |
| `src/` | Stores the main Python analysis and visualization script. |
| `outputs/charts/` | Stores exported PNG chart images generated for the project. |
| `presentation/` | Stores the final PowerPoint presentation. |
| `requirements.txt` | Lists the Python libraries required to run the project. |
| `.gitignore` | Excludes common Python environment and cache files from Git. |

## Analysis Questions

1. How does sales performance change over time?
2. Which product lines generate the most revenue?
3. Which countries contribute the most to total sales?
4. How are orders distributed by deal size?
5. What relationships exist between quantity ordered, price, and sales?
6. Can orders be grouped using simple clustering?

## Methodology

The analysis workflow follows these steps:

1. Load the sales dataset from `data/sales_data_sample.csv`.
2. Convert the `ORDERDATE` column into a datetime format.
3. Drop records where the order date cannot be parsed.
4. Set `ORDERDATE` as the DataFrame index for time-based analysis.
5. Explore key sales variables such as `SALES`, `QUANTITYORDERED`, `PRICEEACH`, `PRODUCTLINE`, `COUNTRY`, `TERRITORY`, and `DEALSIZE`.
6. Apply simple K-Means clustering to group orders using `QUANTITYORDERED` and `SALES`.
7. Create visualizations for trends, distributions, relationships, and comparisons.
8. Display charts from the Python script and use exported PNG files for presentation and portfolio purposes.
9. Summarize findings in the included PowerPoint presentation.

## Key Features

Verified from the project code and files:

- Loads a local CSV dataset with `pandas`.
- Uses `pathlib` for cross-platform project paths.
- Converts `ORDERDATE` into datetime format.
- Performs monthly and quarterly sales resampling.
- Creates K-Means cluster labels with `scikit-learn`.
- Visualizes sales by time, product line, country, territory, deal size, and clustering group.
- Includes exported PNG charts in `outputs/charts/`.
- Includes a PowerPoint presentation in `presentation/`.

## Visualizations

This project includes a larger collection of visualizations than the ones displayed in my portfolio. For the portfolio version, I selected only the most relevant charts to keep the presentation clear, focused, and business-oriented. The full project contains additional charts such as distribution plots, correlation analysis, product-line comparisons, deal-size analysis, country-level sales views, clustering visuals, and advanced chart types. These additional visuals are available in the project files and were used during the exploratory analysis phase to better understand the dataset from multiple perspectives.

Visualization types included in the project:

- Line chart
- Scatter plots
- Linear regression overlays
- K-Means clustering scatter plot
- FacetGrid plots
- 3D scatter plot
- Bubble chart
- Stacked bar charts
- Pie chart
- Doughnut chart
- Correlation heatmap
- Histogram with KDE
- Radar chart
- Area chart
- Box plot
- Violin plot
- Spider chart
- Gauge chart
- Country comparison chart
- Treemap

## Selected Portfolio Charts

### Monthly Sales Trend

Shows how total sales changed over time.

![Monthly Sales Trend](outputs/charts/Line_Chart.png)

### Product-Line Sales Analysis

Compares total sales by product line and deal size.

![Product-Line Sales Analysis](<outputs/charts/Bar product and size.png>)

### Country Sales Analysis

Shows sales by country and territory.

![Country Sales Analysis](<outputs/charts/Bar country and terratory.png>)

### Deal-Size Distribution

Shows how orders are distributed across small, medium, and large deal sizes.

![Deal-Size Distribution](outputs/charts/Pie.png)

### Correlation Heatmap

Displays relationships between selected numeric variables.

![Correlation Heatmap](outputs/charts/Heatmap.png)

### K-Means Quantity vs Sales Clustering

Shows simple order grouping based on quantity ordered and sales value.

![K-Means Quantity vs Sales Clustering](<outputs/charts/Scatter quantity vs sales.png>)

### Treemap

Visualizes sales distribution across product lines.

![Treemap](outputs/charts/Treemap.png)

## K-Means Clustering

A simple K-Means clustering approach was used to group orders based on quantity ordered and sales value.

The script uses:

```python
kmeans_data = data[['QUANTITYORDERED', 'SALES']].dropna()
kmeans = KMeans(n_clusters=3, random_state=0).fit(kmeans_data)
data['Cluster'] = kmeans.labels_
```

This should be interpreted as a basic exploratory order segmentation technique, not as advanced customer segmentation. The clustering only uses two variables:

- `QUANTITYORDERED`
- `SALES`

Limitations of the clustering:

- The variables are not scaled before clustering.
- Only two features are used.
- The number of clusters is fixed at 3.
- The method groups order records, not full customer profiles.

## Key Insights

General insights supported by the visual analysis:

- Sales performance varies over time and shows visible fluctuations.
- Sales performance differs across product lines.
- Revenue appears concentrated in specific countries.
- Deal-size distribution helps explain order value patterns.
- Sales distribution shows variation between typical and high-value orders.
- Quantity ordered and sales value can be used for a simple introductory clustering view of order behavior.
- Product-line and country-level charts help communicate business performance more clearly than raw transaction data alone.

These insights are intentionally written cautiously because the project is exploratory and does not include a formal statistical validation report.

## How to Run the Project

### 1. Clone or Download the Repository

```bash
git clone <repository-url>
cd global-superstore-sales-analysis
```

If you are working from the local project folder directly, open a terminal in the repository root.

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

### 3. Activate the Virtual Environment

Windows PowerShell:

```powershell
.venv\Scripts\activate
```

Mac/Linux:

```bash
source .venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Python Script

```bash
python src/Final_Project_Visualization.py
```

Expected behavior:

- The script loads `data/sales_data_sample.csv`.
- The script prepares the date column.
- The script creates K-Means cluster labels.
- Visualization windows open as the script runs.
- The Plotly gauge chart may open in a browser or supported Plotly renderer. [NEEDS VERIFICATION]

Important note:

- The current script primarily displays charts.
- The existing PNG chart files are stored in `outputs/charts/`.
- Automated chart export can be added in a future improvement if the project needs fully reproducible output generation.

## Outputs

Chart image outputs are stored here:

```text
outputs/charts/
```

Presentation file:

```text
presentation/Final_Presenatation_Visualization.pptx
```

The presentation contains a summarized version of the project analysis. The inspected PowerPoint file contains 14 slides.

## Limitations

- The project uses a static CSV dataset.
- The analysis is exploratory and visualization-focused.
- There is no deployed dashboard.
- There is no web frontend or backend API.
- The clustering is simple and limited to two variables.
- The script does not currently provide command-line options for selecting individual charts.
- The script does not currently include automated tests.
- Some analysis depends on available dataset fields and missing values, especially `TERRITORY`.
- Some output filenames contain spelling mistakes from the original project files. They were preserved to avoid breaking existing references.

## Future Improvements

- Add a Streamlit or Power BI dashboard for interactive exploration.
- Add sales forecasting or trend projection.
- Improve clustering by scaling variables and testing additional features.
- Add automated chart export to regenerate all PNG files from the script.
- Add a notebook walkthrough for step-by-step explanation.
- Add stronger business recommendations with exact metrics.
- Add automated tests for data loading, date parsing, aggregation, and clustering.
- Rename output files with consistent spelling and update all references.
- Add a small data dictionary for all dataset columns.
- Separate chart-generation logic into reusable functions.

## Author

Jaber Mahmoud

