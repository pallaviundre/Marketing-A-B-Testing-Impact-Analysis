# 📊 Marketing A/B Testing Impact Analysis

## Project Overview
This project evaluates the **causal impact of advertising exposure on user conversion behavior** using a real-world–style marketing A/B testing dataset. The objective is to determine whether users exposed to advertisements convert at a significantly higher rate compared to users shown public service announcements (PSA), and to quantify how much of the observed lift can be attributed to ads.

The analysis combines **statistical hypothesis testing** and **logistic regression modeling** to produce both statistical and business-focused insights.

---

## Business Problem
Marketing teams invest heavily in advertising, but accurately measuring **true ad effectiveness** is challenging due to:
- Severe class imbalance (very low conversion rates)
- Confounding factors such as ad exposure frequency and timing
- The need to translate statistical outcomes into **actionable business metrics**

This project answers:
- Does ad exposure significantly increase conversion rates?
- How large is the conversion lift caused by ads?
- What proportion of conversions can be attributed to advertising?

---

## Dataset
- **Source:** Kaggle – Marketing A/B Testing Dataset  
- **Size:** ~588,000 user records  
- **Key Features:**
  - `test group` (ad vs psa)
  - `converted` (True / False)
  - `total ads` (number of ads seen)
  - `most ads day`
  - `most ads hour`

---

## Methodology

### 1. Data Cleaning & Exploratory Analysis
- Removed redundant columns and validated data quality
- Verified absence of missing values and duplicate users
- Analyzed conversion rates, ad exposure distribution, and temporal trends

### 2. A/B Testing & Statistical Analysis
- **Chi-square test** to assess independence between ad exposure and conversion
- **Fisher’s Exact test** for robustness under extreme class imbalance
- One-tailed hypothesis testing focused on detecting conversion lift

### 3. Modeling & Attribution
- Built a **logistic regression model** to:
  - Estimate odds ratios for ad exposure
  - Control for ad frequency (`total ads`)
- Quantified impact using:
  - Odds Ratio (OR)
  - Absolute Risk Reduction (ARR)
  - Relative Risk (RR)
  - Number Needed to Treat (NNT)

---

## Key Findings
- Users exposed to ads convert **significantly more** than users shown PSA
- Ad exposure increases conversion odds by approximately **1.48×**
- About **30% of conversions in the ad group** are attributable to advertising
- Strong temporal effects observed across specific days and evening hours
- Conversion lift is statistically significant but modest in absolute terms, reflecting realistic marketing constraints

---

## Business Impact
- Demonstrates how to translate **statistical significance into business decisions**
- Provides actionable recommendations for:
  - Optimizing ad exposure frequency
  - Scheduling ads during high-impact time windows
- Highlights how small conversion improvements can yield substantial gains at scale

---

## Tools & Technologies
- **Language:** Python  
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, SciPy, Statsmodels  
- **Techniques:**  
  - A/B Testing  
  - Hypothesis Testing  
  - Logistic Regression  
  - Effect Size Analysis  

