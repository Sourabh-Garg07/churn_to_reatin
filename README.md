# 📉 Telco Customer Churn Prediction & Retention Strategy

An end-to-end data science project combining **predictive modelling** and **customer segmentation** to identify at-risk customers and prescribe targeted retention strategies — quantifying **€10.48M in recoverable revenue.**

---

## 🎯 Business Problem

Customer churn is one of the most expensive problems in subscription businesses. Acquiring a new customer costs 5–7x more than retaining an existing one. Yet most companies only know a customer has churned *after* they've already left — too late to act.

This project answers three questions:
1. **Who** is likely to churn — and how confident are we?
2. **Why** are different customer groups at risk?
3. **What** should the business do differently for each group?

---

## 📦 Dataset

**IBM Telco Customer Churn Dataset** — 7,043 customers, 33 features

| Category | Features |
|---|---|
| Demographics | Gender, Senior Citizen, Partner, Dependents |
| Services | Internet type, Streaming, Tech Support, Security |
| Account | Contract type, Payment method, Tenure |
| Financial | Monthly Charges, Total Charges, CLTV |
| Target | Churn Label, Churn Score |

> **26.6% overall churn rate** across the customer base.

---

## 🔍 Key Findings — Exploratory Analysis

**1. Contract type is the dominant churn driver**
Month-to-month customers churn at **42.7%** — 15x higher than two-year contract holders (2.8%).

**2. The first 6 months is the danger zone**
Churn rate hits **53.3%** in months 0–6, dropping consistently to 6.6% by year 5–6. Customers who survive the first half-year are dramatically more likely to stay.

**3. High-paying customers feel a value gap**
The €70–90/month band has the highest churn rate at **37.8%** — not price sensitivity, but a perceived value gap between premium pricing and service quality delivered.

**4. The DSL mid-tier has a product problem**
The €30–50 band is 100% DSL customers. Churners and stayers pay identical prices (€42.77 vs €42.85) — confirming the issue is product value, not price.

---

## 🤖 Predictive Models

Two models built and compared:

| Metric | Logistic Regression | Random Forest |
|---|---|---|
| Accuracy | 80.7% | 76.9% |
| ROC-AUC | 0.843 | **0.844** |
| Churn Recall | 0.61 | **0.75** |
| Churners Missed | 147 | **93** |

**Random Forest selected as primary model.**

Although Logistic Regression achieves higher overall accuracy, recall on the churned class is the operationally critical metric — missing a churner is far more costly than a false alarm. Random Forest catches **54 additional at-risk customers** in the test set. At average CLTV of €4,400, this represents approximately **€237,600 in recoverable revenue** from the model improvement alone.

**Top churn drivers (consistent across both models):**
- Fiber optic subscription
- Short tenure (< 6 months)
- Month-to-month contract
- Electronic check payment
- No dependents

---

## 👥 Customer Segmentation — K-Means (K=3)

2,559 high-risk customers (churn probability > 50%) clustered into three actionable segments:

### 🔴 Priority 1 — New Fiber Defectors (1,094 customers | €4.29M at risk)
| | |
|---|---|
| Avg Tenure | 8 months |
| Avg Monthly Charges | €84 |
| Churn Probability | 0.83 |
| Internet | 99% Fiber optic |
| Contract | 99% Month-to-month |

**Strategy:** Immediate personal outreach within 7 days. Offer 20% Fiber discount for 3 months + free Tech Support. Assign onboarding specialist for first 90 days. Goal: survive month 12 and convert to 1-year contract.

---

### 🔵 Priority 2 — Long-term Dissatisfied (703 customers | €3.11M at risk)
| | |
|---|---|
| Avg Tenure | 41 months |
| Avg Monthly Charges | €93 |
| Churn Probability | 0.63 |
| Internet | 97% Fiber optic |
| Contract | 84% Month-to-month |

**Strategy:** Senior retention specialist call within 14 days. Acknowledge 3+ years of loyalty with personalised reward — bill credit, free upgrade, or price freeze on 2-year contract. Do NOT use generic automated email — this segment requires human touch.

---

### 🟢 Priority 3 — Budget Fence-Sitters (762 customers | €3.08M at risk)
| | |
|---|---|
| Avg Tenure | 6 months |
| Avg Monthly Charges | €47 |
| Churn Probability | 0.66 |
| Internet | 73% DSL |
| Contract | 98% Month-to-month |

**Strategy:** Automated email campaign within 7 days highlighting DSL value. Offer Fiber upgrade at introductory rate. If no response in 14 days, trigger autopay switching incentive (€5/month saving). Low-cost intervention justified by lower revenue profile.

---

## 💰 Business Impact

| | Value |
|---|---|
| Total customers flagged | 2,559 |
| Total revenue at risk | **€10,483,121** |
| Additional churners caught vs baseline | 54 (Random Forest vs LR) |
| Recoverable revenue from model improvement | ~€237,600 |

---

## 🛠️ Tech Stack

```
Python 3.x
├── pandas & numpy        — data manipulation
├── matplotlib & seaborn  — visualisation
├── scikit-learn          — Logistic Regression, Random Forest, K-Means
└── openpyxl              — Excel file handling
```


---

## 💡 Key Takeaways

> *"The model identifies Fiber optic subscription as the strongest churn predictor — confirming the company's premium tier has a value delivery problem. Simultaneously, the strongest retention factors are family status, tenure, and contract length — suggesting the business retains customers through switching friction rather than genuine satisfaction. A loyalty-first retention strategy targeting the first 6 months of customer tenure would address the highest-risk window and recover the greatest share of the €10.48M at-risk revenue."*
