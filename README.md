# Telecommunications Customer Churn Analysis

**Business question:** Which customer segments should a telecommunications retention team investigate first to reduce customer loss?

**Audience:** Customer retention managers, customer experience teams and marketing analysts.

## Dashboard

![Customer churn dashboard](TelcoCustomerChurnAnalysisScreenshot.png)

[View dashboard PDF](Telco_Customer_Churn_Analysis_Data_Project_Sheeler_FinalPDF.pdf)

## Findings and business implications

| Evidence | Why it matters |
|---|---|
| 1,869 of 7,043 customers churned (26.54%). | Provides a baseline for comparing customer segments. |
| Month-to-month customers had a 42.7% churn rate, versus 26.54% overall. | Prioritize investigating contract flexibility, onboarding and retention offers. |
| Fiber optic customers had a 41.9% churn rate; electronic check customers had a 45.3% churn rate. | Investigate service experience and billing friction before assuming either factor causes churn. |
| Churn decreased as tenure increased. | Evaluate early-tenure engagement and onboarding opportunities. |

**Recommended action:** Test targeted retention initiatives for early-tenure, month-to-month customers. Evaluate incremental retention and offer costs against a comparison group before scaling.

## Technical approach and validation

- **Python/Pandas and SQL:** Prepared demographic, service and billing data; examined missing values and categorical fields; compared churn rates across customer segments.
- **Metric design:** Churn rate is churned customers divided by customers in the relevant segment. The overall reported count reconciles to 26.54% after rounding.
- **Power BI:** Built an interactive dashboard with contract, internet service, payment and tenure breakdowns.
- **Verification boundary:** Full Python/SQL scripts are not published, so join cardinality and cleaning checks cannot be independently verified here. Recommended follow-up checks include unique customer IDs, segment denominators and reconciliation to the overall count.

## Project files

[Detailed methodology](METHODOLOGY.md) · [Power BI template](Telco_Customer_Churn_Analysis_Data_Project_Sheeler.pbit) · [Dashboard PDF](Telco_Customer_Churn_Analysis_Data_Project_Sheeler_FinalPDF.pdf)

## Limitations

The analysis is descriptive, not a predictive churn model or causal experiment. No retention campaign or financial benefit was measured. Full pipeline reproduction is not supported by the current published files.
