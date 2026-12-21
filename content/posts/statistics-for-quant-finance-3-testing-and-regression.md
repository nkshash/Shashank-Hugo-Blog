---
title: "Maths for Quant Finance, Statistics 3: Hypothesis Tests and Regression"
date: 2026-11-20
draft: false
description: "Learning notes from MIT 18.05: null hypotheses, p-values, errors, multiple comparisons, correlation, and linear regression."
math: true
---

## Why I am studying this

Model building often asks whether an observed pattern is persuasive evidence or could reasonably be due to chance. Hypothesis tests and regression offer tools for those questions, with assumptions and limits that matter in finance. This note follows MIT 18.05 (Spring 2022), in my own words.

## Hypothesis tests

A hypothesis test begins with a **null hypothesis** (H_0), often a baseline such as “the mean return is zero,” and an **alternative hypothesis** (H_1). We calculate a test statistic and ask how unusual the observed result would be if (H_0) were true.

The **p-value** is the probability, assuming the null model, of getting a result at least as extreme as the observed one in the direction specified by the test. A small p-value is evidence against (H_0); it is not the probability that (H_0) is true, nor the probability that the result happened “by chance.”

The significance level (\alpha) is a chosen threshold. A **Type I error** rejects a true null; a **Type II error** fails to reject a false null. The test's power is the probability of detecting a specified alternative. Larger samples can improve power, but do not repair a biased design or invalid assumptions.

### Worked example: testing average return

Suppose a strategy has an observed average return above zero. We set (H_0:\mu=0) and (H_1:\mu>0), then calculate a test statistic using the sample mean and its standard error. A small p-value would indicate that such a sample mean is unusual under the zero-mean model. It would not establish that the strategy will remain profitable after costs or in a different market regime.

## Multiple comparisons and practical significance

If many strategies or signals are tested, some may appear significant just by chance. Testing 100 unrelated null signals at a 5% threshold would produce about 5 false positives on average. This is a multiple comparisons problem. Keeping a holdout sample, adjusting for multiple tests, and reporting all attempted analyses help reduce misleading conclusions.

Statistical significance is also different from practical significance. A tiny effect can be statistically detectable with a very large sample but too small to matter after transaction costs.

## Correlation and regression

Correlation summarizes linear association between two variables, from (-1) to (1). Association does not by itself show causation. In simple linear regression, we model a response (Y) as

$$
Y_i=\beta_0+\beta_1 X_i+\epsilon_i,
$$

where (\beta_0) is the intercept, (\beta_1) is the slope and (\epsilon_i) captures unexplained variation. Least squares chooses coefficients that minimize the sum of squared residuals. The slope describes the fitted change in (Y) for a one-unit increase in (X), under the model; it does not automatically describe a causal effect.

### Finance connection: market beta

Regressing an asset's returns on market returns can estimate a slope often called beta. A beta near 1 indicates that the fitted asset return tends to move about one percentage point for each one percentage point move in the market, on average. This is a sample-based relationship and can change across time or regimes.

## Where this shows up in finance

Tests can evaluate whether a model's errors differ from zero or whether a signal has predictive value. Regression can summarize relationships between asset returns and market factors. Dependence over time, changing volatility, data snooping and transaction costs all need attention before treating a statistical result as a trading conclusion.

## Try it yourself

1. A test reports (p=0.03). What does this say, and what does it not say?
2. Why can testing many trading signals create false discoveries?
3. If an asset's estimated market beta is 1.2, describe the fitted interpretation in plain language.

**Answers.** (1) Under the null model, results at least this extreme have probability 3%; it is not a 3% probability that the null is true. (2) Even when all null hypotheses are true, some tests can cross a significance threshold by chance. (3) In the fitted sample relationship, a 1 percentage point market move is associated with about a 1.2 percentage point asset move on average; it is not a guarantee or causal claim.

*These notes follow Orloff and Bloom's MIT 18.05 class notes (Spring 2022). The explanations and finance connections are my own, so any mistakes are mine.*
