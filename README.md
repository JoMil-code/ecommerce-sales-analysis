# E-commerce Sales & Customer Analytics

## Project Overview

The purpose of this project is to analyze real-world online retail data and evaluate sales performance, customer behavior, product performance, and potential business risks.

The analysis follows a BI workflow: data quality assessment and cleaning, business rule definition, data modeling, DAX measures, exploratory analysis, and the creation of an interactive Power BI dashboard.

The analysis focuses on answering several business questions:

- How is revenue changing over time, and what is driving that change?
- How do new and returning customers contribute to revenue?
- Which countries and markets contribute most to sales?
- Which products drive revenue and sales volume?
- Are there products with high cancellation/return signals?

### Tools Used

- **Excel & Power Query** — data profiling, cleaning, transformation, and preparation
- **Power BI** — data modeling, DAX measures, data exploration, and dashboard creation

---

## Power BI Dashboard

The final Power BI report contains two interactive pages designed for executive and analytical use.

### Executive Overview

Provides a high-level view of:

- Product Sales Revenue and Net Product Revenue
- Orders, Customers, and Average Order Value
- Monthly revenue trends
- Geographic revenue concentration
- Order volume and AOV

![Executive Overview](screenshots/Overview_page.png)

### Customer & Product Insights

Provides deeper analysis of:

- New vs. returning customer revenue
- New vs. returning customer activity
- Product revenue and sales volume
- Product-level cancellation signals

![Customer & Product Analysis](screenshots/Customers_products_analysis_page.png)

The report includes synchronized time filters and page navigation. Visual interactions were intentionally controlled so that filtering remains predictable, while the cancellation analysis remains a full-period diagnostic view.

---

## Key Business Findings

### 1. Revenue growth accelerated toward November

Product Sales Revenue showed strong growth from July to November, with November becoming the highest-revenue complete month at approximately **£1.43M**.

The increase was primarily associated with higher order volume, while Average Order Value also increased.

### 2. Returning customers were the main driver of November revenue

Returning customers generated approximately **£1.28M of November's £1.43M Product Sales Revenue**.

At the same time:

- New customers decreased from **375 in October to 326 in November**
- Returning customers increased from **1,117 to 1,280**

This indicates that November's record revenue was driven primarily by existing customers rather than growth in new customers.

### 3. Revenue is highly concentrated in the UK

Approximately **86% of total Product Sales Revenue** was generated in the United Kingdom.

The UK was also responsible for the majority of the October-to-November revenue increase, indicating that overall business performance is strongly dependent on the UK market.

This concentration is not necessarily negative if it reflects the company's intended market strategy, but it represents an important dependency to monitor.

### 4. Top products follow different revenue and volume patterns

High product revenue does not necessarily imply high unit volume.

For example, **REGENCY CAKESTAND 3 TIER** generated approximately **£170K** from about **13.7K units**, while **WHITE HANGING HEART T-LIGHT HOLDER** generated approximately **£160K** from about **58.7K units**.

This demonstrates that product performance is driven by different combinations of volume and unit value, and revenue rankings alone do not provide a complete view of product performance.

### 5. Cherry Lights products show elevated cancellation signals

Several products in the Cherry Lights product family showed relatively high cancellation-to-positive-order ratios.

Among products with at least **200 positive orders**, **WHITE CHERRY LIGHTS** showed the highest cancellation signal at approximately **35%**.

This should not be interpreted as a 35% true cancellation rate because cancellation invoices cannot be reliably linked to their original orders. Instead, it identifies the product family as an area that needs further investigation.

---

## Business Recommendations

### 1. Investigate and strengthen returning-customer performance

Returning customers were the primary driver of November revenue growth, making existing customers an important source of business performance.

Further analysis should identify which customer segments, products, and purchasing behaviors are associated with repeat purchases. A cohort and retention analysis could determine whether the observed repeat purchasing represents sustained customer loyalty.

### 2. Monitor geographic concentration and international opportunities

Approximately **86% of Product Sales Revenue** comes from the UK.

This concentration should be evaluated against the company's market strategy. If the business is intentionally focused on its domestic UK market, the concentration may be expected.

If international expansion is a strategic objective, existing markets showing positive momentum could be investigated further. Germany, for example, showed consistent revenue growth during the August–November period.

### 3. Evaluate products using multiple performance dimensions

Product performance should not be assessed using revenue alone.

Combining revenue, units sold, and order frequency would provide a more complete view of which products create the most business value.

Cost data would be particularly valuable because the current dataset supports revenue analysis but not product profitability analysis.

### 4. Investigate the Cherry Lights product family

The elevated cancellation signals observed across several Cherry Lights products suggest that this product family needs further investigation.

Potential hypotheses include:

- Product quality issues
- Shipping or packaging damage
- Inaccurate or unclear product descriptions
- Product imagery that creates different customer expectations
- Other product-specific operational issues

These are hypotheses rather than conclusions. Return reasons, customer complaints, and operational data would be required to determine the actual cause.

### 5. Continue monitoring late-period revenue growth

Revenue accelerated toward November, supported by higher order volume and returning-customer revenue.

Additional periods should be analyzed to determine whether this represents sustained growth, seasonality, or a temporary peak.

---

## Dataset

The project uses the **Online Retail II** dataset from the UCI Machine Learning Repository. It contains real transactional data from a UK-based online retailer.

For this analysis, the **2009–2010 period** was used.

**Dataset grain:** each row in the raw data represents a product line within an invoice, not an entire order.

Dataset fields include:

- Invoice
- StockCode
- Description
- Quantity
- InvoiceDate
- Price
- Customer ID
- Country

After data quality checks and duplicate removal, the dataset contained **518,596 transaction lines**, covering the period from **1 December 2009 to 9 December 2010**.

> **Note:** December 2010 contains data only through 9 December and therefore represents an incomplete month. It was excluded from monthly trend comparisons to avoid misleading comparisons with complete months.

---

## Data Model

The cleaned transactional data was modeled in Power BI using a star-schema structure.

The model contains:

- **FactSales** — invoice-line transactions and transaction-level attributes
- **DimProduct** — unique StockCodes, canonical product descriptions, and product categories
- **DimDate** — calendar table used for time-based analysis

### Relationships

- `DimProduct[StockCode]` → `FactSales[StockCode]` — **1:\***
- `DimDate[Date]` → `FactSales[InvoiceDateOnly]` — **1:\***

Both relationships use single-direction filtering from the dimension tables to the fact table.

Customer and country dimensions were intentionally not created because the available data did not provide additional stable customer- or country-level attributes to justify additional dimension tables. Country was retained as a transaction-level attribute because individual customers could appear in multiple countries.

---

## Data Quality & Preparation

The raw transactional data required extensive validation and cleaning, including duplicate handling, missing Customer IDs, cancellations, operational adjustments, inconsistent product descriptions, and extreme values.

Cleaning decisions were made according to the analytical purpose of each record rather than applying blanket removal rules.

**Detailed methodology:** [Data Quality & Cleaning](documentation/data_quality.md)

---

## Business Rules & Metrics

Business metrics were defined using transaction-specific rules to ensure that revenue, orders, and customer measures represent the intended business activity.

Key measures include **Product Sales Revenue, Net Product Revenue, Orders, AOV, New and Returning Customers**, and a product-level **Cancellation Signal**.

**Detailed metric definitions:** [Metric Definitions](documentation/metric_definitions.md)

---

## Data & Analysis Limitations

### Partial December 2010

The dataset ends on **9 December 2010**, making December 2010 an incomplete month.

It was therefore excluded from monthly trend comparisons with complete months.

### Customer history before December 2009 is unavailable

The dataset begins on **1 December 2009**.

A customer classified as `New` therefore represents a customer whose first purchase is **first observed in the available dataset**, not necessarily their first purchase with the business.

December 2009 was excluded from new vs. returning customer trend visualizations because no earlier transaction history is available for customer classification.

### Cancellation invoices cannot be matched reliably to original orders

Cancellation/return invoices are identifiable, but the available data does not provide a reliable relationship between every cancellation and its original positive order.

For this reason, the cancellation-to-positive-order ratio is used only as a **diagnostic signal**, not as a true cancellation probability or return rate.

### Return reasons are unavailable

The dataset identifies cancellation activity but does not explain why a transaction was cancelled or returned.

The analysis can therefore identify products with unusual cancellation patterns but cannot determine their causes.

### Cost and margin data are unavailable

The dataset contains selling prices but does not contain product costs.

The analysis therefore evaluates **revenue performance rather than profitability**. A high-revenue product cannot automatically be interpreted as a high-profit product.

### Missing customer identification

A substantial number of transaction lines have no Customer ID.

These transactions can still contribute to appropriate business-level metrics such as Product Sales Revenue, but they cannot be used reliably for customer-level analysis.

---

## Repository Structure

```text
ecommerce-sales-customer-analytics/
├── README.md
├── dashboard/
│   └── RetailAnalysis.pbix
├── screenshots/
│   ├── Overview_page.png
│   └── Customers_products_analysis_page.png
└── documentation/
    ├── data_quality.md
    └── metric_definitions.md
```

---

## How to View the Project

The main Power BI report is available at:

`dashboard/RetailAnalysis.pbix`

Open the file using **Power BI Desktop** to explore the interactive report, filters, and report pages.

For a quick overview without Power BI Desktop, dashboard screenshots are included in the `screenshots` directory.

---

## Skills Demonstrated

This project demonstrates practical experience with:

- Data profiling and data quality assessment
- Power Query transformations
- Transaction classification and metric-specific cleaning rules
- Dimensional data modeling
- DAX measure development
- Time-based analysis
- Customer behavior analysis
- Product and geographic analysis
- KPI definition and validation
- Root-cause investigation
- Business-oriented data visualization
- Translating analytical findings into business recommendations

---

## Dataset Source

The analysis uses the **Online Retail II** dataset published by the UCI Machine Learning Repository.

The complete dataset contains more than one million transaction records from a UK-based online retailer covering December 2009 through December 2011. This project uses the **2009–2010 portion** of the dataset.

- **Source:** [UCI Machine Learning Repository — Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii)
- **Creator:** Daqing Chen
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)
- **DOI:** `10.24432/C5CG6D`

The original dataset is not included in this repository and can be obtained directly from the UCI Machine Learning Repository.