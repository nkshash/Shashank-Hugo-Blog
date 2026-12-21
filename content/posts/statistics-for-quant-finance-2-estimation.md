---
title: "Maths for Quant Finance, Statistics 2: Sampling, Estimation and Likelihood"
date: 2026-11-19
draft: false
description: "Learning notes from MIT 18.05: sampling distributions, standard error, confidence intervals, and maximum likelihood estimation."
math: true
---

## Why I am studying this

In finance we rarely observe an entire population of possible returns or market conditions. We work with a sample and estimate unknown quantities. This note explains how estimates vary, how confidence intervals express uncertainty, and how likelihood provides a systematic way to fit model parameters. It follows MIT 18.05 (Spring 2022), in my own words.

## Sampling distributions and standard error

An estimator is a statistic used to estimate an unknown parameter. If (X_1,\dots,X_n) are independent observations with mean (\mu) and variance (\sigma^2), the sample mean has

$$
E[\bar X]=\mu, \qquad \operatorname{Var}(\bar X)=\frac{\sigma^2}{n}.
$$

The standard deviation of an estimator's sampling distribution is its **standard error**. For the sample mean, it is (\sigma/\sqrt n), or estimated by (s/\sqrt n) when (\sigma) is unknown. More data generally reduces standard error, though dependence in data can make the simple formula misleading.

Under suitable conditions, the central limit theorem says the sample mean is approximately normal for a sufficiently large sample, even when individual observations are not normal. The conditions matter: heavy tails, dependence and structural changes can make the approximation poor.

## Confidence intervals

A confidence interval is a procedure that, over repeated samples, covers the true parameter at a stated rate. A common approximate interval for a mean with large (n) is

$$
\bar x \pm z^*\frac{s}{\sqrt n},
$$

where (z^*) is chosen for the desired confidence level (about (1.96) for 95%). The careful interpretation is that the method captures the fixed true mean in 95% of repeated samples. It does not mean there is a 95% probability that this particular fixed mean lies in the interval.

### Worked example: estimating average return

Suppose 100 independent daily returns have sample mean (0.08\%) and sample standard deviation (1.0\%). The estimated standard error is (1.0\%/\sqrt{100}=0.10\%). An approximate 95% interval is (0.08\%\pm1.96(0.10\%)), or about ([-0.116\%,0.276\%]). The interval includes zero, so this sample does not provide precise evidence that the true mean daily return is positive.

## Maximum likelihood estimation

Given data (x_1,\dots,x_n) and a model with parameter (\theta), the **likelihood** (L(\theta\mid x)) measures how well each parameter value explains the observed data. For independent observations with density or probability function (f(x\mid\theta)),

$$
L(\theta\mid x_1,\dots,x_n)=\prod_{i=1}^n f(x_i\mid\theta).
$$

The maximum likelihood estimate (MLE) is the parameter value that maximizes this likelihood. Since products can be awkward, we usually maximize the log-likelihood, which turns products into sums. Likelihood compares parameter values for the observed data; it is not the probability that a parameter value is true.

### Worked example: estimating a default probability

If (k) defaults are observed among (n) independent borrowers and each borrower has default probability (p), the likelihood is proportional to (p^k(1-p)^{n-k}). Maximizing it gives

$$
\hat p_{MLE}=\frac{k}{n}.
$$

If 12 of 200 borrowers default, the estimate is (12/200=6\%\). The estimate is uncertain, especially with a small sample or a changing borrower population.

## Where this shows up in finance

Estimated volatility, default rates and model parameters all have sampling uncertainty. Confidence intervals and standard errors help communicate that uncertainty. Maximum likelihood is used to calibrate probability models, but a high likelihood on historical data does not guarantee good performance on future data.

## Try it yourself

1. If the sample size increases from 100 to 400 with the same standard deviation, what happens to the standard error of the mean?
2. A sample has 8 defaults out of 160 borrowers. What is the MLE of the default probability?
3. In plain language, what does 95% confidence mean for an interval procedure?

**Answers.** (1) It halves, since standard error scales as (1/\sqrt n). (2) (8/160=5\%\). (3) Across repeated samples, 95% of intervals made by the procedure would contain the fixed true parameter, under the model assumptions.

*These notes follow Orloff and Bloom's MIT 18.05 class notes (Spring 2022). The explanations and finance connections are my own, so any mistakes are mine.*
