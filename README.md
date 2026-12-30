# AMZ InsightX – Sales Performance Analytics

An end-to-end data analytics project focused on analysing Amazon India sales data to uncover revenue patterns, product and category performance, fulfilment trends, and regional sales insights using Python.

## Project Overview

**AMZ InsightX** transforms raw e-commerce transaction data into meaningful business insights through data cleaning, exploratory data analysis (EDA), feature engineering, and visualisation.

The project analyses Amazon sales transactions to understand sales performance, identify high-performing product categories, evaluate fulfilment trends, and uncover opportunities for improving business operations and inventory planning.

## Business Objectives

The primary objectives of this project are:

- Analyse overall sales performance and revenue distribution.
- Identify top-performing product categories and SKUs.
- Understand order status and fulfilment trends.
- Examine monthly sales patterns and revenue fluctuations.
- Analyse regional sales performance across Indian states.
- Identify high-value orders and their contribution to total revenue.
- Generate actionable business recommendations from analytical findings.

## Dataset Overview

| Attribute | Details |
|---|---|
| Dataset | Amazon Sale Report |
| Domain | E-commerce / Retail Analytics |
| Original Records | 128,975 |
| Original Columns | 24 |
| Time Period | March – June 2022 |
| Data Format | CSV |

**Key Dataset Attributes:**

- Order Information: Order ID, Date, Status
- Product Information: SKU, Style, Category, Size, ASIN
- Sales Information: Quantity, Amount, Currency, Sales Channel
- Fulfilment Information: Fulfilment, Courier Status, Shipping Service Level
- Geographic Information: Shipping City, State, Postal Code, Country
- Additional Attributes: Promotion IDs, B2B

## Project Workflow

The project follows a structured data analytics workflow:

1. **Business Understanding** – Define business objectives and analytical questions.
2. **Data Loading & Inspection** – Load the dataset and examine its structure, dimensions, data types, and missing values.
3. **Data Cleaning & Preprocessing** – Handle missing values, remove duplicate records, standardise categorical values, and prepare the dataset.
4. **Exploratory Data Analysis (EDA)** – Perform univariate, bivariate, and multivariate analysis to identify patterns and relationships.
5. **Feature Engineering** – Create analytical features such as Average Order Value, High-Value Order Flags, Date Attributes, Fulfilment Indicators, and Revenue Bands.
6. **Business Insights** – Analyse category performance, SKU contribution, fulfilment trends, monthly revenue, and regional sales.
7. **Data Visualisation** – Develop charts to communicate key findings.
8. **Data Validation** – Compare raw and cleaned sales figures and perform analytical sanity checks.
9. **Business Recommendations** – Translate analytical findings into actionable business recommendations.

## Key Business Findings

The analysis generated the following insights:

| Metric | Finding |
|---|---:|
| Original Records | 128,975 |
| Cleaned Records | 110,643 |
| Cleaned Sales Amount | ₹71.81 Million |
| Raw Sales Amount | ₹78.59 Million |
| Revenue Retention | 91.37% |
| Highest Revenue Category | Set |
| Highest Revenue State | Maharashtra |

**Category Performance:**

- Set: ₹35.79 Million
- Kurta: ₹19.49 Million
- Western Dress: ₹10.22 Million

**Fulfilment Analysis:**

- Amazon Fulfilment: 78,227 records, approximately ₹50.72 Million in sales.
- Merchant Fulfilment: 32,416 records, approximately ₹21.09 Million in sales.

**Additional Insights:**

- The top 20% of orders by amount contributed approximately 33.5% of cleaned revenue.
- April 2022 recorded the highest monthly sales amount, approximately ₹26.29 Million.
- Maharashtra emerged as the leading state, contributing approximately ₹12.24 Million in sales.

## Data Visualisation

The project includes visualisations covering:

- Monthly Sales Revenue Trends
- Category-wise Revenue Contribution
- Revenue Distribution by Fulfilment Type
- Sales Amount Distribution
- Quantity vs Revenue Analysis

## Business Recommendations

Based on the analytical findings, the following recommendations can be considered:

**1. Product & Inventory Optimisation**

Prioritise inventory planning for high-revenue categories such as Set, Kurta, and Western Dress.

**2. High-Value Customer Analysis**

Examine high-value orders to understand purchasing behaviour and identify opportunities for customer retention.

**3. Fulfilment Performance**

Evaluate Amazon and Merchant fulfilment performance using delivery, cancellation, return, and service-level metrics.

**4. Seasonal Sales Planning**

Use monthly sales trends to support inventory and operational planning, while validating patterns against longer-term data.

**5. Regional Sales Strategy**

Explore state-level sales differences to identify opportunities for regional marketing and inventory allocation.

## Repository Structure

```text
AMZ-InsightX-Sales-Performance-Analytics/
│
├── AMZ_InsightX_Sales_Performance_Analytics.ipynb
├── Amazon Sale Report.csv
│
├── Outputs/
│   ├── monthly_sales_trend.png
│   ├── category_wise_revenue.png
│   ├── fulfilment_analysis.png
│   └── sales_distribution.png
│
└── README.md
```

*Note: Update the notebook filename and screenshot filenames to match the actual files in your repository.*

## Technologies & Libraries

| Technology | Purpose |
|---|---|
| Python | Data analysis |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical computations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Jupyter Notebook | Interactive development and analysis |
| Git & GitHub | Version control and project hosting |

## Installation & Execution

**1. Clone the repository**

```bash
git clone <your-repository-url>
cd AMZ-InsightX-Sales-Performance-Analytics
```

**2. Install the required libraries**

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**3. Launch Jupyter Notebook**

```bash
jupyter notebook
```

**4. Open the project notebook**

Open the `.ipynb` file and execute the cells sequentially.

Ensure that `Amazon Sale Report.csv` is available in the same working directory as the notebook.

## Data Quality & Limitations

- Missing Amount values are imputed using the median.
- Cancelled orders are excluded from the cleaned analysis dataset.
- Duplicate records are removed during preprocessing.
- Geographic labels may contain inconsistent spellings and require further standardisation.
- The dataset covers a limited period (March–June 2022).
- Sales amount represents recorded revenue and does not provide sufficient information to calculate profit or profit margins.

## Author

**Jainil Sanghavi**

Data Analytics | Python | SQL | Business Intelligence

---

*Developed as a data analytics portfolio project to demonstrate practical skills in Python, data preprocessing, exploratory data analysis, feature engineering, and business insight generation.*
