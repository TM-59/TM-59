---
name: jp-stats-grade-pre1
description: Use when preparing for the Japan Statistical Society Certificate Grade Pre-1 — probability theory and distributions, maximum likelihood and Bayesian estimation, testing theory, regression and generalised linear models, multivariate analysis, time series, sampling and design of experiments, and machine-learning basics, including numeric-entry questions. Also use when writing or verifying worked solutions that need derivations and calculation checks at this level.
---

# Japan Statistical Society Certificate Grade Pre-1

Bottom line: **the scope is wide, so separate "the core you can derive" from "the periphery whose results you remember"**. There are numeric-entry questions, so practising setting up the equations and carrying them through to the final number is essential.

## Exam structure (check on the official site of the certificate)

- CBT format. Besides multiple-choice questions there are numeric-entry questions. Check the time, the number of questions and the pass mark in the guide for each grade (passing is said to be 60 or more out of 100).
- The syllabus is the source of truth. Building on Grade 2, it reaches applied statistics taught at university.

Primary source: the Japan Statistical Society Certificate https://www.toukei-kentei.jp/

## Core of the scope

| Area | Core (be able to derive) | Periphery (results and when to use them) |
|---|---|---|
| Probability and distributions | computing expectation and variance, change of variables, moment-generating functions | the multivariate normal, order statistics, relations between distributions |
| Estimation | maximum likelihood, Fisher information, unbiasedness and consistency | Bayesian estimation and priors, the EM algorithm |
| Testing | likelihood ratio tests, power | multiple comparisons, nonparametric tests |
| Regression and models | the normal equations of least squares, interpreting logistic regression | generalised linear models, AIC, regularisation (ridge, lasso) |
| Multivariate | eigenvalues and contribution ratios in principal component analysis | discriminant analysis, cluster analysis, factor analysis |
| Time series | autocorrelation, the stationarity condition of AR(1) | MA, ARMA, seasonal adjustment |
| Surveys and experiments | the variance of stratified sampling | analysis of variance, orthogonal arrays, handling missing data |
| Other | | survival analysis (Kaplan–Meier), contingency tables, machine-learning basics (cross-validation, overfitting) |

## How to study

1. Starting from the Grade 2 decision table, connect everything through likelihood, information and asymptotic distributions.
2. Derive the core of each area on a blank sheet (for example, the maximum likelihood estimators of the mean and variance of a normal distribution, the autocorrelation of AR(1)).
3. For the periphery, write in 3 lines "what the method is for, its assumptions, how to read its output".
4. To prepare for numeric entry, practise carrying calculator-level computations to the end without rounding on the way.
5. Time yourself on the official workbook, record the correct-answer rate per area and go back to the weak areas.

## When writing your own questions and explanations

- For calculation questions, get the number by **another route** (simulation, library functions) as well as the formula in the explanation, and check that they agree.
- In derivations, state the assumptions (independence, regularity conditions, large samples).

## Pitfalls

- The difference between unbiased and maximum likelihood estimators (n versus n−1 in the variance).
- Counting the degrees of freedom of a likelihood ratio test.
- Whether to standardise the variables in principal component analysis (correlation matrix or covariance matrix).
- Reading logistic regression coefficients as differences in probability (they are log odds).
- Fitting a stationary model to a non-stationary time series.
- Rounding on the way makes a numeric-entry answer drift.

## Self-check

- Can you solve one full set of the official workbook in time and stay reliably above 60%?
- Can you write each core derivation without looking at the materials, within 10 minutes each?
- Is the lowest correct-answer rate across areas going up?
