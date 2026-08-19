# Pandas Analyzer & Data Visualization

## Objective
Develop a comprehensive Sales Data Analysis and Visualization tool in Python. This project uses Pandas for data manipulation and analysis, and Matplotlib / Seaborn for data visualization. It provides hands-on experience with real-world sales datasets, data operations, and building insightful visualizations to support business decisions.

## Environment Setup
- Use Jupyter Notebook (or any Python IDE) for development.
- Install required libraries: `pip install pandas matplotlib seaborn`
- Obtain a sales dataset in CSV format (e.g. Kaggle Sales Dataset, or a synthetic dataset with columns like Date, Product, Sales, Region, Profit).

## Class Structure: `SalesDataAnalyzer`
**Attributes**
- `self.data` — Pandas DataFrame that stores the sales data.

**Methods**
- `__init__` — Constructor to load data.
- `__del__` — Destructor for cleanup, if necessary.
- `load_data(file_path)` — Load data from a CSV file.
- `explore_data()` — Display basic information about the dataset.
- `clean_data()` — Handle missing values and clean the data.
- `mathematical_operations()` — Perform mathematical operations on the data.
- `combine_data(other_dataframe)` — Combine the current DataFrame with another.
- `split_data()` — Split the DataFrame into multiple DataFrames based on criteria.
- `search_sort_filter()` — Implement search, sort, and filter functionality.
- `aggregate_functions()` — Apply aggregating functions such as sum, mean, etc.
- `statistical_analysis()` — Perform statistical computations.
- `create_pivot_table()` — Generate pivot tables for data summarization.
- `visualize_data()` — Create various plots with Matplotlib and Seaborn.

## Functional Requirements
### A. NumPy Arrays
- Convert relevant DataFrame columns to NumPy arrays.
- Demonstrate indexing and slicing operations on these arrays.

### B. Combining & Splitting
- Perform element-wise mathematical operations.
- Combine DataFrames using concat, merge, or join.
- Split DataFrames based on region, product, or other criteria.

### C. Search, Sort, Filter & Aggregate
- Search for specific sales figures or products.
- Sort data based on sales, profit, or other metrics.
- Filter data for specific regions or time periods.
- Apply aggregating functions like sum(), mean(), count().

### D. Statistical Functions
- Calculate standard deviation, variance, and percentiles.
- Use functions like describe(), std(), var(), quantile().

### E. Visualization with Matplotlib
- Create Bar, Line, Scatter, Pie, and Histogram plots.
- Implement a Stack Plot chart.
- Add legends and titles to plots.
- Create subplots to display multiple plots in one figure.
- Save visualizations as image files (PNG, JPEG).

### F. Visualization with Seaborn
- Create enhanced visualizations like heatmaps and box plots.
- Customize plots using Seaborn's styling options.

## Object-Oriented Programming (OOP)
- Encapsulate data and functionality within the `SalesDataAnalyzer` class.
- Demonstrate inheritance if extending functionality (optional).
- Use `super()` to call parent class methods, if inheritance is used.
- Override methods where necessary.
- Utilize operator overloading for custom behavior (optional).

## User Interface
- Provide a menu-driven interface for users to choose options.
- Allow users to exit the program from the main menu.

## Project Demonstration
  <a href="">
    <img src="https://img.shields.io/badge/👾%20Project%20Video-success?style=for-the-badge">
  </a>
</p>

## Program Flow
### 1. Initialization
- Instantiate the `SalesDataAnalyzer` class.
- Load sales data from a CSV file.
- Handle exceptions during file loading.

### 2. Data Exploration & Cleaning
- Explore the dataset using head(), info(), describe().
- Identify and handle missing data.
- Perform necessary data type conversions.

### 3. Data Manipulation
- Perform mathematical operations on sales data.
- Combine multiple DataFrames if multiple sources are provided.
- Split data based on predefined criteria (e.g. region or product).

### 4. Data Analysis
- Search for specific records or patterns.
- Sort and filter data based on user input.
- Apply aggregating and statistical functions to derive insights.

### 5. Data Visualization
- Generate plots to visualize sales trends, distributions, and comparisons.
- Customize plots with titles, labels, and legends.
- Save important visualizations to files for reporting.

### 6. Advanced Operations
- Create pivot tables to summarize sales data.
- Re-index and alter labels for better data representation.
- Use groupby() and transform() for complex aggregations.
