# Invoice reconciliation and financial reporting

I used Google Sheets and Google Docs to review a simulated accounts payable batch across five departments. All invoice and vendor data is fictional.

[Read the one-page report](Report.pdf) · [Download the workbook](Invoice-Reconciliation.xlsx) · [Browse the reviewed invoices](Invoice-Review.csv)

## Payment review

| Decision | Invoices | Invoice value |
| --- | ---: | ---: |
| Ready for processing | 53 | $21,568.50 |
| Request missing approval | 3 | $1,582.25 |
| Verify invoice against purchase order | 4 | $1,160.00 |
| **Total** | **60** | **$24,310.75** |

Seven invoices worth **$2,742.25** needed follow-up. The four mismatched invoices exceeded their purchase orders by a net **$150**. That difference combines $162 above order amounts and $12 below.

## How to review the workbook

1. Compare **Raw Data** with **Invoice Review**. I removed three duplicate entries from the original 63 records.
2. Inspect columns H through J in **Invoice Review**. I calculated each variance, checked approval status and used nested IF formulas to assign the next action.
3. Open **Summary** for the department pivot table and two charts. COUNTIF and SUMIF summarize the decisions by count and value.

The CSV provides a quick view on GitHub. Download the workbook to inspect the formulas and dashboard.
