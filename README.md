# Expense Data Cleaning & Exploratory Analysis

**Week 1 – Task 01: Data Preprocessing**

A beginner-friendly Python project that cleans fictional daily expense records and analyzes spending by category using NumPy, Pandas and Matplotlib. All expense amounts are in Indian rupees (INR).

## Files

| File | Purpose |
| --- | --- |
| `expenses.csv` | Original fictional dataset (15 records) |
| `expense_analysis.py` | Data cleaning, analysis and visualization code |
| `clean.csv` | Cleaned dataset (12 records) |
| `category_totals.csv` | Category-wise expense totals |
| `expense_chart.png` | Labelled bar chart |
| `test_expense_analysis.py` | Normal and boundary case tests |
| `test_results.txt` | Actual automated test results |
| `execution_output.txt` | Actual program output |
| `requirements.txt` | Python dependencies |

## How to run

1. Install Python 3 (3.10 or newer recommended).
2. Open a terminal in the project folder.
3. Install the required libraries:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Run the analysis:

   ```bash
   python expense_analysis.py
   ```

5. Run the tests:

   ```bash
   python -m unittest -v
   ```

On systems where Python is named `python3`, use `python3` instead of `python`.
The analysis saves the cleaned dataset, category totals and chart in the project folder. Open `expense_chart.png` to view the graph.

## Cleaning method

- Strip extra category whitespace and standardize capitalization.
- Replace missing categories with `Other`.
- Convert expense amounts to numbers; discard missing, non-numeric, infinite and negative amounts. Zero is allowed.
- Remove invalid dates and duplicate records.
- Group the cleaned expenses by category and calculate totals.
- Use NumPy for checking finite amounts and calculating the average expense, and Matplotlib for the chart.

## Results and observations

- Original records: 15
- Cleaned records: 12
- Removed records: 3 (2 duplicates and 1 missing amount)
- Missing categories replaced: 1
- Remaining missing values and duplicates: 0
- Total expense: INR 2,750
- Average expense per cleaned record: INR 229.17

| Category | Total (INR) |
| --- | ---: |
| Shopping | 850 |
| Utilities | 800 |
| Food | 550 |
| Entertainment | 250 |
| Transport | 210 |
| Other | 90 |

Shopping has the highest expense, followed by Utilities. Other has the lowest recorded total.

![Category-wise expense totals](expense_chart.png)

## Testing evidence

The included automated tests cover the normal dataset, duplicate entries, missing category, missing amount, invalid amounts (negative, text and infinity), zero amount, invalid date and empty dataset. All eight tests passed. See `test_results.txt` for the execution log and `execution_output.txt` for the analysis output.

## Limitations

- The dataset is small and fictional, so it cannot represent actual spending patterns.
- Removing unknown amounts can underestimate total expenses.
- Identical same-day transactions could be legitimate; without a transaction ID, this project treats identical records as duplicates.
- Negative amounts are rejected, so refunds are not supported.
- The source CSV is expected to have the columns Date, Category and Amount.

## Learning outcomes

Practice data preprocessing, handling missing values, duplicate removal, group-by aggregation, basic exploratory data analysis, visualization and testing.
