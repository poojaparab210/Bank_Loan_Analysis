# Bank Loan Portfolio Analysis (Power BI)

A two-page Power BI dashboard that analyses **38,576 loan applications** to assess the health of a lending portfolio.

## Business questions
- How much was funded and how much was received?
- What share of loans are good vs bad?
- How do interest rate and DTI (debt-to-income) ratio differ by loan status?

## Key results
| Metric | Value |
|---|---|
| Total loan applications | 38,576 |
| Total funded amount | 435.8M |
| Total amount received | 473.1M |
| Average interest rate | 12.05% |
| Average DTI ratio | 13.33% |
| Good loans | 86.18% |
| Bad loans | 13.82% |

## Insights
- [Add 2-3 findings from your dashboard, e.g. which loan status has the highest average interest rate or DTI]

## Tools
Power BI, Power Query, DAX

## Sample DAX measure
```DAX
Good Loan % =
DIVIDE(
    CALCULATE(COUNT(Loans[id]), Loans[loan_status] IN {"Fully Paid", "Current"}),
    COUNT(Loans[id])
)
```
Replace this with your actual measure and column names.

## Data
- Source: [where you got the dataset]
- Size: 38,576 rows, [N] columns
- Cleaning done in Power Query: [e.g. fixed data types, removed duplicates]

## How to open
1. Download `Bank_loan_Dashboard.pbix`.
2. Open it in Power BI Desktop.
3. If asked, point the data source to `bank_loan_data.xlsx`.

## Author
Pooja Parab | [LinkedIn](https://www.linkedin.com/in/pooja-dataanalysis) | poojaparab4752@gmail.com
