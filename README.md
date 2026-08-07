# RCA Playbook: Diagnosing E-Commerce Metric Drops

**A structured root cause analysis framework applied to 4 real business scenarios — the kind of problems a BA at Meesho, Flipkart, or Blinkit would be asked to diagnose.**

[![Kaggle Notebook](https://img.shields.io/badge/Kaggle-View%20Notebook-blue?logo=kaggle)](https://www.kaggle.com/code/tanaygandhi1/rca-playbook-diagnosing-e-commerce-metric-drops)

---

## What this is

Most BA interview questions follow the same format: "Metric X dropped — diagnose it." 
This playbook applies a consistent diagnostic framework to 4 different scenarios 
using real e-commerce data.

Each scenario follows the same structure:
**Problem Statement → Hypothesis Tree → Data Analysis → Finding → Recommendation**

---

## The 4 Scenarios

| # | Scenario | Core Skill Tested |
|---|----------|-------------------|
| 1 | Tier 2 orders dropped 14% WoW | Volume vs conversion vs mix decomposition |
| 2 | RTO rate spiked from 18% to 29% | Segment-level drill-down (category → seller) |
| 3 | Repeat purchase rate fell 8% MoM | Cohort analysis + retention diagnosis |
| 4 | A/B test showed no uplift | Statistical power + experimental design |

---

## Key Findings

**Scenario 1 — Tier 2 Order Drop:**
- Drop was category-concentrated, not platform-wide — ruled out conversion issue
- Tier 1 unaffected → confirms Tier 2-specific trigger (seller/logistics)

**Scenario 2 — RTO Spike:**
- 3 sellers drove disproportionate cancellations in the affected category
- Delivery delays (30+ days) correlated strongly with cancellation rate

**Scenario 3 — Repeat Purchase Drop:**
- Not a single bad cohort — a structural platform-wide retention issue
- Average M1 retention ~15% across all cohorts — first experience quality is the lever

**Scenario 4 — A/B Test Null Result:**
- Test was underpowered — only ~45% power at n=2,000 per group
- Required sample: ~3,400 per group to detect a 3pp lift at 80% power
- Segment heterogeneity (payment method × order size) likely masked real effects

---

## The RCA Framework

The goal is never to jump to a solution. The goal is to 
rule out wrong hypotheses with data before concluding.

---

## Dataset

- **Source:** Brazilian E-Commerce Public Dataset by Olist (Kaggle)
- **Size:** 99,441 orders across 9 relational tables
- **Scenario 4:** Uses simulated data for A/B test power analysis

---

## Tools Used

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.0-green?logo=pandas)
![SciPy](https://img.shields.io/badge/SciPy-Stats-orange)
![Kaggle](https://img.shields.io/badge/Kaggle-Notebook-blue?logo=kaggle)

---

*Tanay Gandhi | [LinkedIn](https://linkedin.com/in/tanaygandhi1) | 
[tanay.website](https://tanay.website)*
