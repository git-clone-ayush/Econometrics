# Macroeconomic Drivers of Economic Growth: An Econometric Analysis

[cite_start]This project applies core econometric principles to identify the fundamental macroeconomic drivers of global economic growth[cite: 11]. [cite_start]Utilizing a cross-country panel dataset from the World Bank's World Development Indicators (WDI) [cite: 17][cite_start], we employ a multiple linear regression framework to evaluate how various macroeconomic factors impact annual GDP growth[cite: 12, 18, 107].

[cite_start]The analysis, data cleaning, and diagnostic testing were conducted using **Stata**[cite: 14].

## 📋 Table of Contents
- [Project Overview](#project-overview)
- [Dataset Summary](#dataset-summary)
- [Model Specification](#model-specification)
- [Econometric Methodology & Diagnostics](#econometric-methodology--diagnostics)
- [Key Empirical Findings](#key-empirical-findings)
- [Policy Recommendations](#policy-recommendations)
- [Repository Structure](#repository-structure)
- [Authors](#authors)

---

## 🚀 Project Overview
[cite_start]Economic growth is the primary indicator of a nation's overall economic health, standard of living, and development[cite: 12]. [cite_start]This study builds a robust Ordinary Least Squares (OLS) regression model to quantify the *ceteris paribus* (all else being equal) effect of key macroeconomic variables—such as sectoral output, trade, investment, and demographics—on aggregate economic expansion[cite: 107, 108, 312].

---

## 📊 Dataset Summary
* [cite_start]**Source:** World Bank World Development Indicators (WDI) [cite: 17]
* [cite_start]**Observations:** 936 entries across 17 countries [cite: 23, 24] [cite_start]*(Note: Stata baseline model dropped missing entries via listwise deletion to utilize 301 clean observations [cite: 68, 159])*
* [cite_start]**Dependent Variable:** GDP growth (annual %) [cite: 47]
* **Independent Variables:**
    * [cite_start]Population growth (annual %) [cite: 48]
    * [cite_start]Agriculture Value Added (% of GDP) [cite: 51]
    * [cite_start]Industry Value Added (% of GDP) [cite: 53]
    * [cite_start]Imports of goods and services (% of GDP) [cite: 55]
    * [cite_start]Gross Capital Formation (% of GDP) [cite: 135]
    * [cite_start]Foreign Direct Investment (FDI) net inflows (% of GDP) [cite: 136]
    * [cite_start]Inflation (GDP deflator, annual %) [cite: 151, 181]

---

## 📐 Model Specification

Following exploratory data analysis and the resolution of severe multicollinearity, the final estimated empirical model is:

$$GDP_{it} = \beta_0 + \beta_1 Pop_{it} + \beta_2 Agr_{it} + \beta_3 Ind_{it} + \beta_4 Imp_{it} + \beta_5 Cap_{it} + \beta_6 FDI_{it} + \epsilon_{it}$$

Where:
* [cite_start]$i$ and $t$ denote country and year respectively[cite: 138].
* [cite_start]$GDP$ = GDP Growth [cite: 128]
* [cite_start]$Pop$ = Population Growth [cite: 130]
* [cite_start]$Agr$ = Agriculture share [cite: 131]
* [cite_start]$Ind$ = Industry share [cite: 132]
* [cite_start]$Imp$ = Imports share [cite: 133]
* [cite_start]$Cap$ = Gross Capital Formation [cite: 135]
* [cite_start]$FDI$ = Foreign Direct Investment Inflows [cite: 136]
* [cite_start]$\epsilon$ = Stochastic error term [cite: 137]

---

## 🛠️ Econometric Methodology & Diagnostics

### 1. Data Cleaning
* [cite_start]**Attrition Rule:** Dropped variables with >20% missing data (e.g., *Tax Revenue*, *Central Government Debt*)[cite: 67].
* [cite_start]**Formatting:** Enforced explicit numeric data types during CSV import[cite: 66, 92].

### 2. Multicollinearity Diagnostics (VIF)
* [cite_start]Initial models showed severe collinearity between **Imports** and **Exports**[cite: 86, 188].
* [cite_start]**Remedy:** Dropped the `exports` variable, reducing all remaining Variance Inflation Factors (VIF) well below the critical threshold of 5 (Mean VIF = 2.22)[cite: 87, 217, 219].

### 3. Heteroscedasticity Diagnostics
* [cite_start]A **Breusch-Pagan / Cook-Weisberg test** strongly rejected the null hypothesis of constant variance ($\chi^2(1) = 18.86$, $p < 0.0000$)[cite: 88, 230, 231, 245].
* [cite_start]**Remedy:** Estimated the final regression using **Clustered Robust Standard Errors** (grouped by country ID) to ensure valid hypothesis testing and accurate p-values[cite: 89, 122, 123, 247].

---

## 📈 Key Empirical Findings

* [cite_start]**Model Fit:** The model successfully explains approximately **34.12%** ($R^2 = 0.3412$) of the variance in global GDP growth rates[cite: 315].
* **Top Growth Drivers:**
    1.  [cite_start]**FDI Inflows ($\beta = 0.468$, $p = 0.128$):** Exhibits the largest proportional impact on GDP growth in the sample[cite: 320].
    2.  [cite_start]**Population Growth ($\beta = 1.181$, $p = 0.004$):** Highly significant positive relationship with growth[cite: 284, 287].
    3.  [cite_start]**Gross Capital Formation ($\beta = 0.135$, $p = 0.001$):** Extremely statistically significant driver of domestic expansion[cite: 282, 287, 313].
    4.  [cite_start]**Industry Output ($\beta = 0.127$, $p = 0.006$):** Highly significant positive economic driver[cite: 281, 287, 313].
* [cite_start]**Macro drags:** High inflation exerts a marginal negative drag on economic growth ($\beta = -0.036$)[cite: 285, 287, 314].

---

## 💡 Policy Recommendations

1.  [cite_start]**Accelerate Industrialization:** Incentivize shifting surplus labor from traditional agriculture into high-productivity manufacturing and industrial sectors[cite: 319].
2.  [cite_start]**Promote Foreign Capital (FDI):** Establish Special Economic Zones (SEZs), offer targeted tax holidays, and streamline regulatory compliance to attract multinational enterprises[cite: 321].
3.  [cite_start]**Stimulate Capital Formation:** Design state policies that encourage domestic savings and redirect them toward infrastructure, machinery, and physical capital investments[cite: 322].

### 🔍 Model Limitations & Future Outlook
[cite_start]Pooled OLS assumes a constant intercept across all nations, creating potential omitted variable bias from time-invariant country characteristics (e.g., culture, geography, institutions)[cite: 325]. [cite_start]Future phases of this research will deploy a **Fixed Effects (FE) Panel Data Model** to control for unobserved country-specific heterogeneities[cite: 327, 328].

---

## 👥 Authors

* [cite_start]**Ayush Pandey** [cite: 5]
* [cite_start]**Prajit R.** [cite: 5]
* [cite_start]**Shlok Pratap Singh** [cite: 5]
* [cite_start]**Prachan Reddy** [cite: 5]
* [cite_start]**Spandan Mhapsekar** [cite: 5]
* [cite_start]**Pawar Lokesh Mahesh** [cite: 5]
* [cite_start]**Rishit Verma** [cite: 5]
* [cite_start]**Abhinav Rai** [cite: 5]

[cite_start]**Course Project:** HSS 163 - Basic Econometrics [cite: 1]  
[cite_start]**Submitted to:** Dr. Bhaskar Jyoti Neog [cite: 3]  
[cite_start]**Date:** April 23, 2026 [cite: 6]
