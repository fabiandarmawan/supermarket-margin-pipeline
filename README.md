# Supermarket Automated Margin Pipeline

A KNIME workflow that audits supermarket sales by sub-category and runs linear regression on the loss-making ones.

![Workflow](images/workflow.svg)

## How it works
1. Read the CSV, remove duplicate rows, drop `Country` and `Postal Code`, and fill any missing values.
2. Calculate `Profit_Margin_Pct = Profit / Sales * 100`.
3. Loop over each `Sub-Category` and check its mean profit.
4. **Mean profit below 0:** split 80/20 (random, seed 42), train a linear regression (`Profit` from `Sales`, `Quantity`, `Discount`) and predict the 20% test set.
5. **Otherwise:** label each row `High Margin` (margin of 20% or more) or `Standard`.
6. Combine the groups and export to Excel.

## Exploring the data
![Total profit by sub-category](images/profit_by_subcategory.png)

Tables, Bookcases and Supplies lose money overall, so they are the groups sent to regression.

![Average profit by discount](images/profit_by_discount.png)

This shows how average profit changes across discount levels. It is an association across all products, not proof of cause.

## Results
The input has 9,994 rows (9,977 after removing duplicates). The output has 9,388 rows.

| Sub-Category | Test rows | R² | MAE | RMSE |
|---|---|---|---|---|
| Bookcases | 46 | 0.20 | 115.92 | 292.27 |
| Supplies | 38 | -1.19 | 42.17 | 82.33 |
| Tables | 64 | 0.35 | 113.86 | 242.76 |

Scores were calculated from the exported test-set predictions. The models are weak: for Supplies, the model does worse than predicting the test-set average.

![Actual vs predicted profit](images/actual_vs_predicted.png)

Points on the dashed line are perfect predictions. Each panel has its own scale.

## Limitations and next steps
- The output keeps only the test rows of loss-making sub-categories, so 589 training rows are not in it.
- `Profitable: Standard` includes 1,524 rows with negative profit, because the labels apply to profitable *sub-categories*, not individual rows. A separate loss label would fix this.
- `Discount` likely affects profit differently depending on sale size, which this linear model does not capture. An interaction such as `Sales * Discount` is worth testing.

## How to run
1. Install KNIME Analytics Platform.
2. Import `workflow/Supermarket_Automated_Margin_Pipeline.knwf` (File > Import KNIME Workflow).
3. In **CSV Reader**, select `data/supermarket_sample.csv`.
4. In **Excel Writer**, choose an output location.
5. Execute all nodes.

## Data
`data/supermarket_sample.csv`: US retail order lines with sales, quantity, discount and profit.
