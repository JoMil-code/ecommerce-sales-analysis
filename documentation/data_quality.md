# Data Quality & Cleaning

Before performing business analysis, the dataset was profiled to identify duplicate records, missing values, inconsistent product descriptions, cancellations, zero-value transactions, inventory and operational adjustments, administrative records, and other unusual transaction patterns.

The cleaning process followed a key principle: **records were evaluated according to their analytical purpose rather than automatically removing unusual or incomplete data.**

---

## Duplicate Transactions

Fully identical transaction rows were identified across the source fields.

- **Raw rows:** 525,461
- **Duplicate rows removed:** 6,865
- **Final rows:** 518,596

Fully identical records were treated as technical duplicates to prevent quantities and monetary values from being counted multiple times.

---

## Missing Customer IDs

A total of **107,833 transaction lines** had no Customer ID.

These rows were not removed automatically. Most represented positive-quantity, positive-price transactions and could therefore still contribute to analyses where customer identity is not required.

Instead, metric-specific rules were applied:

- Transactions without Customer ID are included where customer identity is not required, such as total Product Sales Revenue and country-level analysis.
- Transactions without Customer ID are excluded from customer-level metrics such as new vs. returning customer analysis.

This approach preserves valid business activity while preventing transactions without customer identification from affecting customer-level metrics.

---

## Cancellations and Operational Transactions

Invoice numbers beginning with `C` were classified as **Cancellation/Return** transactions based on the documentation provided with the source dataset.

Additional non-standard transaction patterns were identified, including:

- Inventory and operational adjustments
- Zero-value transactions
- Bad-debt and accounting adjustments
- Postage and carriage
- Bank and marketplace charges
- Manual entries
- Samples
- Gift vouchers
- Discounts

Rather than removing all non-standard records, transactions were classified according to their analytical meaning so that individual metrics could include or exclude them as appropriate.

---

## Product Descriptions

Product descriptions were not fully consistent for each `StockCode`.

After standardizing text formatting, **645 StockCodes** still had more than one non-null description. `StockCode` was therefore treated as the more reliable product identifier.

A canonical product description was selected using the **most frequently occurring non-null description** for each StockCode, with the most recent description used as a tie-breaker.

A further **354 StockCodes** had no description anywhere in the dataset. These products were retained and assigned:

`UNKNOWN PRODUCT DESCRIPTION`

This ensured that all StockCodes in the fact table could be represented in the product dimension.

---

## Outlier Investigation

Extreme values were investigated rather than automatically removed.

Examples include:

- A quantity of **19,152 units** was associated with a normal customer transaction and was retained as a potentially legitimate high-volume purchase.
- Extreme negative quantities with zero price and no Customer ID showed patterns consistent with inventory or operational adjustments.
- A price of **25,111.09** appeared in offsetting manual transactions and was treated as an administrative/accounting pattern rather than ordinary product sales.

This approach avoided removing unusual but potentially valid business activity solely because the values were extreme.

---

## Final Data Quality Approach

The cleaning process did not attempt to create a dataset containing only standard sales transactions.

Instead, unusual records were investigated, classified, and retained where appropriate. Business metrics were then defined using specific transaction rules depending on the analytical question.

This allows the same underlying dataset to support different types of analysis without unnecessarily discarding potentially valid information.

For the business rules used by individual metrics, see [Metric Definitions](metric_definitions.md).