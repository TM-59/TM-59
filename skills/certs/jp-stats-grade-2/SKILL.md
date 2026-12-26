---
name: jp-stats-grade-2
description: Use when preparing for the Japan Statistical Society Certificate Grade 2 — descriptive statistics, sampling and experimental design, probability distributions, estimation and hypothesis testing, regression, choosing the right test from the situation, and reading standard normal, t, chi-square and F tables. Also use when writing or verifying practice questions and worked solutions at university-introductory level.
---

# Japan Statistical Society Certificate Grade 2

Bottom line: **being able to choose "which method for this situation" decides pass or fail**. Rather than memorising formulas, build your own decision table that picks the estimation or test procedure from the type of data (quantitative or qualitative, paired or not, number of samples).

## Exam structure (check on the official site of the certificate)

- CBT format, multiple choice. Grade 2 is 90 minutes, and passing is said to be 60 or more out of 100. Check the number of questions and the format in the guide for each grade.
- The syllabus is the source of truth. It corresponds to statistics in the first two years of a university foundation course.
- Get used to reading the tables you may use in the exam (normal, t, χ² and F distributions).

Primary source: the Japan Statistical Society Certificate https://www.toukei-kentei.jp/

## Core of the scope

| Area | What to master |
|---|---|
| Descriptive statistics | variance, standard deviation, coefficient of variation, quartiles, correlation, transformations of data (how mean and variance change under a linear transformation) |
| Data collection | randomisation, stratified and cluster sampling, experimental design (replication, randomisation, local control), how it differs from observational studies |
| Probability | conditional probability, Bayes' theorem, properties of expectation and variance, independence |
| Distributions | binomial, Poisson, geometric, normal, exponential, uniform, normal approximation, the central limit theorem |
| Estimation | confidence intervals for the population mean, proportion and variance; choosing the sample size |
| Testing | one-sample and two-sample (paired/unpaired) t tests, tests of proportions, χ² tests of goodness of fit and independence, the F test, type I and type II errors, p-values |
| Regression | interpreting coefficients of simple and multiple regression, the coefficient of determination, residuals, t values |

## How to study

1. Build a **decision table for choosing methods**: goal (estimation/test) × data type × number of groups × paired or not × population variance known/unknown → method and statistic.
2. For each method, be able to say in one line "formula of the statistic → its distribution → degrees of freedom → rejection region".
3. Practise looking up the tables yourself (one-sided/two-sided, choosing the row for the degrees of freedom).
4. Get used to questions that read regression output tables (coefficients, standard errors, t values, p-values, coefficient of determination).
5. Time yourself on the official workbook, and sort wrong answers into "choice of method", "calculation" and "reading".

## When writing your own questions

- Make up your own numbers, and **check the answer by another method** with statistical software or a program (both the formula calculation and a library result).
- Build the wrong options from typical mix-ups (two-sided versus one-sided, unbiased versus sample variance, degrees of freedom n versus n−1).

## Pitfalls

- Reading "not significant" as "no difference".
- Using an independent two-sample test on paired data when comparing 2 groups.
- Interpreting confidence intervals ("the probability that the parameter is in this interval is 95%" is a wrong way to put it).
- Correlation versus causation, confounding, selection bias.
- With the normal approximation to the binomial, whether a continuity correction is used can decide between options.

## Self-check

- Can you solve one full set of the official workbook in time and stay reliably above 60%?
- From a randomly chosen description of a situation, can you name the method, statistic and degrees of freedom in 30 seconds?
- From one regression output table, can you explain what the coefficients mean and whether they are significant?
