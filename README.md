# ShopKart: Cart Abandonment and Customer Churn Analysis

A end-to-end Business Analyst project: from the business problem to SQL analysis, a Power BI dashboard, and a full BRD and FRD with user stories and acceptance criteria.

> **Note:** ShopKart is a fictional client used for a practice project. The stakeholder interviews were simulated, and the dataset appears to be synthetic. The method is real; the conclusions should be re-checked on production data.

![Dashboard](dashboard/shopkart_dashboard.png)

---

## 1. Business Problem

ShopKart is a multi-category online retailer. Traffic is healthy and customers add products to their carts, but too many leave without buying and too many leave for good. Leadership could not say which customers abandon carts or why, past fixes (generic reminder emails, occasional discounts) were never measured, and data sat in separate systems.

**Problem statement:** *ShopKart cannot see which customers abandon carts or why, so it cannot target fixes. Customers who abandon heavily churn at more than twice the rate of others, putting recurring revenue at risk.*

**Questions answered**
1. How bad is cart abandonment, and who is behind it?
2. Is abandonment linked to churn (customers leaving)?
3. Which customer behaviours and attributes explain it?
4. What should the business build and measure to reduce it?

---

## 2. Dataset

- **Source:** Kaggle, "Ecommerce Customer Behavior Dataset" (dhairyajeetsingh). Download it from Kaggle; it is not re-hosted here.
- **Size:** 50,000 customers, 25 fields (demographics, engagement, purchase behaviour, lifetime value, churn flag).
- **Cleaning:** 120 invalid records removed (50 impossible ages, 30 abandonment rates above 100%, 40 negative purchase counts). **49,880 customers analysed.** 207 discount values above 100% and 25 extreme order values were flagged, not removed.

---

## 3. Tools

SQL Server (cleaning and analysis) | Power BI (dashboard) | Excel (traceability, scenarios) | Python/pandas (validation of results)

---

## 4. Approach: what a BA does, start to end

| Phase | What I did | Deliverable |
|---|---|---|
| Elicitation | Simulated stakeholder interviews (business owner, marketing) | Interview notes, pain points |
| Business case | Objectives, scope, KPIs with baselines and targets | BRD sections 3, 7, 8, 9 |
| Data analysis | Cleaned data, tested hypotheses in SQL | `sql/queries.sql` |
| Visualisation | Dashboard of drivers, segments and value at risk | `dashboard/` |
| Requirements | Business and functional requirements, rules, user stories | BRD, FRD |
| Validation | Test cases with expected values from the data | FRD section 10 |
| Traceability | Objective to finding to requirement to test | BRD and FRD traceability tables |

---

## 5. Key Findings

| Finding | Evidence |
|---|---|
| Abandonment is concentrated | **22.3%** of customers (11,116) abandon 70%+ of carts; they churn at **54.7%** vs 21.5% for the rest and cause **42.1%** of all churn |
| Disengagement drives it | Lowest-engagement quartile abandons **67-69%** of carts vs **40-43%** for the highest (session length, pages, app use, logins, email opens) |
| Warning signs compound | Customers with 3+ low-engagement signals: **10,838** customers, about 71% abandonment, about 54% churn; 5 signals: 75% churn |
| Service calls predict churn | **6+ service calls** to support: churn about **43%** vs about **15%** for 5 or fewer |
| Young customers churn more | Ages **18-24**: churn **48.4%** vs 25.9% for others, with the same abandonment |
| Demographics do not explain it | Country, age, gender, signup quarter: all **56.6-57.3%** abandonment. Order value and discount usage: no effect |

**Hypotheses disproved:** high-value customers do not abandon more; heavy mobile-app users abandon *less*, not more (69% vs 41%).

**Value at stake:** churned high abandoners hold **5.21M CU** of lifetime value. A 10-point churn reduction among them would retain about **1,112 customers worth about 1.03M CU**.

---

## 6. Recommendations (traced in the BRD)

1. A daily dashboard reconciled to Finance.
2. Daily segmentation into Healthy, Watch, At-Risk and Critical tiers.
3. Engagement-based retention journeys for At-Risk and Critical customers.
4. A support alert and follow-up at the 6th service call.
5. A survey and pilot to find out why 18-24 customers churn.
6. Every tactic tested against a 10% control group.
7. Capture missing data: product category, device, checkout step, campaign, customer ID.

---

## 7. Deliverables

| File | Description |
|---|---|
| `docs/BRD.docx` | Business Requirements Document: problem, data, findings, objectives, business case, 11 business requirements, risks, roadmap |
| `docs/FRD.docx` | Functional Requirements Document: data spec, business rules, 7 modules of functional requirements, user stories with acceptance criteria, test cases |
| `sql/queries.sql` | Cleaning view, KPI, driver, segment and value-at-risk queries |
| `data/shopkart_clean_customers.csv` | Cleaned data with segment columns (Power BI ready) |
| `data/shopkart_excluded_records.csv` | The 120 excluded records with reasons |
| `dashboard/shopkart_dashboard.png` | Dashboard image |

---

## 8. Repository Structure

```
shopkart-cart-abandonment-analysis/
|-- README.md
|-- docs/        BRD.docx, FRD.docx
|-- sql/         queries.sql
|-- data/        shopkart_clean_customers.csv, shopkart_excluded_records.csv
|-- dashboard/   shopkart_dashboard.png
```

## 9. How to Reproduce

1. Download the dataset from Kaggle and import it into SQL Server as a table named `customer`.
2. Run `sql/queries.sql` from top to bottom.
3. Load `data/shopkart_clean_customers.csv` into Power BI and build the pages described in the FRD (Module C).
4. Compare your totals with the FRD test cases (49,880 customers, 57.0% abandonment, 28.9% churn, 11,116 high abandoners).

## 10. Limitations

- One row per customer: shows who abandons, not where in the journey.
- No product category, device, checkout step or campaign data.
- Findings show association, not proven cause; they need controlled tests.
- Dataset appears simulated; the stakeholder scenario is fictional.
- Units for several fields (login frequency, session duration, app usage) and the currency are not stated in the source.

---

## Author

**Tuhin Maji** | Business Analyst | [LinkedIn](#) | [Email](#)
