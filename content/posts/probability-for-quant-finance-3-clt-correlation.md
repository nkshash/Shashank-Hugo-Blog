---
title: "Maths for Quant Finance, Probability 3: Limit Theorems, Covariance and Correlation"
date: 2026-11-12
draft: false
description: "Learning notes from MIT 18.05: the law of large numbers, the central limit theorem, joint distributions and how correlation drives portfolio risk."
math: true
---

## Why I am studying this

Finance rarely involves a single random quantity. This last probability write-up from MIT 18.05 covers what happens when we add many of them, and how two of them move together.

## Law of large numbers and central limit theorem

Take \(X_1,\dots,X_n\) independent with the same distribution, mean \(\mu\) and standard deviation \(\sigma\). The **law of large numbers** says their average gets close to \(\mu\), with probability approaching 1 as \(n\) grows.

The **central limit theorem** describes the shape of what is left over. For large \(n\),

$$
\bar X_n \approx N\!\left(\mu,\frac{\sigma^2}{n}\right), \qquad X_1+\dots+X_n\approx N(n\mu,\,n\sigma^2).
$$

This holds even when each \(X_i\) is far from normal. Note that the spread of the average shrinks like \(1/\sqrt n\): to halve the error you need four times the data.

### Worked example: a year of daily returns

Suppose daily log returns are independent with mean 0.04% and standard deviation 1%. Over 252 days the total has mean 10.08% and standard deviation \(\sqrt{252}\times1\%\approx15.87\%\). The chance of a losing year is then

$$
P(\text{total}<0)\approx P\!\left(Z<-\frac{10.08}{15.87}\right)\approx 26\% .
$$

The noise is larger than the average gain, which is why expected returns are so hard to estimate. The answer also depends on the assumptions. Volatility clusters in real markets, so daily returns are not independent.

## Joint distributions, covariance and correlation

A **joint distribution** gives probabilities for pairs \((X,Y)\). Summing or integrating out one variable gives the **marginal** distribution of the other. \(X\) and \(Y\) are independent when the joint pmf or density is the product of the marginals.

**Covariance** measures how two variables move together:

$$
\mathrm{Cov}(X,Y)=E[(X-\mu_X)(Y-\mu_Y)]=E[XY]-\mu_X\mu_Y .
$$

**Correlation** removes the units, so it always lies between \(-1\) and \(1\):

$$
\rho=\frac{\mathrm{Cov}(X,Y)}{\sigma_X\sigma_Y}.
$$

Correlation only captures *linear* relationships. Let \(X\) be \(-1,0,1\) with equal probability and \(Y=X^2\). Then \(\mathrm{Cov}(X,Y)=0\), although \(X\) determines \(Y\) completely.

### Worked example: two-asset portfolio risk

For any two variables,

$$
\mathrm{Var}(aX+bY)=a^2\sigma_X^2+b^2\sigma_Y^2+2ab\,\rho\,\sigma_X\sigma_Y .
$$

Put half your money in an asset with 20% volatility and half in one with 30%, with \(\rho=0.25\):

$$
\sigma_p^2=0.01+0.0225+0.0075=0.04, \qquad \sigma_p=20\% .
$$

With \(\rho=1\) the volatility would be 25%, the simple average. Lower correlation gives diversification: here the mix is no riskier than the calmer asset alone.

### Where this shows up in finance

Portfolio risk is built from a matrix of variances and covariances, which links back to the matrices and dot products in Part 1. Correlations can also change, often rising in stressed markets, just when diversification is most wanted.

## Try it yourself

1. Use the central limit theorem to estimate the chance of more than 60 heads in 100 fair coin flips.
2. Toss a fair coin 4 times. \(X\) counts heads in tosses 1 to 3 and \(Y\) in tosses 2 to 4. Find \(\rho\).
3. In the portfolio example, what is the volatility if \(\rho=0\)?

**Answers.** (1) \(P(Z>2)\approx2.3\%\). (2) Two shared tosses give covariance \(0.5\) and each variance is \(0.75\), so \(\rho=2/3\). (3) \(\sqrt{0.0325}\approx18.0\%\).

*These notes follow Orloff and Bloom's MIT 18.05 class notes (Spring 2022). The explanations and finance connections are my own, so any mistakes are mine.*
