# Actuarial Pure Premium Modeling via Poisson-Gamma GLM in R

**Author:** Md. Belayet Hossain (M.Sc. in Statistics)  
**Domain:** Actuarial Science, Generalized Linear Models (GLM) & Quantitative Risk Pricing

## Overview
In non-life and health insurance pricing, claim data exhibit right-skewness and excess zeros, making standard Ordinary Least Squares (OLS) inappropriate. This project implements the industry-standard **Frequency-Severity Actuarial Modeling Framework** using Generalized Linear Models (GLMs) in **R**.

## Statistical Methodology
1. **Claim Frequency Model (Poisson GLM):** Modeled claim counts using a log-link Poisson regression with `log(exposure)` as an offset variable to account for varying policy durations.
2. **Claim Severity Model (Gamma GLM):** Modeled positive claim amounts using a log-link Gamma regression to capture right-skewed loss distributions.
3. **Pure Premium Calculation:** Derived the expected annual risk premium ($\text{Pure Premium} = \hat{\lambda}_{\text{freq}} \times \hat{\mu}_{\text{sev}}$) across policyholder ages and risk zones.

## Visualization
![Actuarial Pure Premium Modeling](https://githubusercontent.com)

## Tools & R Packages
* **Language:** R
* **Packages:** `stats` (`glm`), `ggplot2`, `dplyr`
*
