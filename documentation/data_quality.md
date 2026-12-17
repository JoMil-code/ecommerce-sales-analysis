Data Quality Check & Cleaning
Before performing business analysis, the dataset was profiled to identify duplicate rows, missing values, inconsistent product descriptions, cancellations, zero value transactions, inventory and administration adjustments and other suspicious transaction types.
Duplicate transactions
Fully identical transaction rows were identified.
* Raw rows: 525,461
* Duplicate rows removed: 6,865
* Final rows: 518,596
Fully identical records were treated as technical duplicates to prevent quantities and monetary values from being counted multiple times.
Missing Customer IDs
107,833 transaction lines had no Customer ID. These rows were not removed automatically. Most had positive quantity and positive price transactions and could still contribute to further analysis.
Instead, these rules were used:
* Transactions without Customer ID are included where customer identity is not required, such as total product sales revenue and country level analysis.
* They not included in customer metrics such as new/returning customer analysis.
Cancellations and operational transactions
Invoice numbers beginning with C were classified as Cancellation/Return transactions based on the documentation for raw dataset.
Additional records were identified, including:
* inventory and operational adjustments
* zero value transactions
* bad debt/accounting adjustments
* postage and carriage
* bank and Amazon charges
* manual entries
* samples
* gift vouchers
* discounts
Product descriptions
Product descriptions were not fully consistent for each StockCode. After standardizing text formatting, 645 StockCodes still had more than one non-null description. StockCode was treated as the more reliable product identifier.
A canonical product description was selected using the most frequent occurring description for each StockCode.
A further 354 StockCodes had no description anywhere in the dataset and were named as UNKNOWN PRODUCT DESCRIPTION.
Outliers
Extreme values were investigated and not automatically removed.
For example:
* A quantity of 19,152 units was associated with a normal customer transaction and was retained as a potentially legitimate purchase.
* Extreme negative quantities with zero price and no Customer ID showed patterns consistent with inventory or operational adjustments.
* A price of 25,111.09 appeared in offsetting manual transactions and was treated as an administrative/accounting pattern rather than ordinary product sales.
This approach avoided removing unusual but potentially valid data just because it was extreme.
