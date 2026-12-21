---
title: "Maths for Quant Finance, Probability 2: Random Variables, Expectation and Variance"
date: 2026-11-11
draft: false
description: "Learning notes from MIT 18.05: discrete and continuous random variables, expected value, variance and the distributions worth knowing."
math: true
---

## Why I am studying this

A future stock price, a portfolio return and the time until the next trade are all random variables. This second probability write-up from MIT 18.05 covers how to describe them and summarise them.

## Random variables

A **random variable** assigns a number to each outcome. A **discrete** one takes values you can list, described by the probability mass function \(p(a)=P(X=a)\). A **continuous** one is described by a density \(f(x)\), where probability is area under the curve:

$$
P(c\le X\le d)=\int_c^d f(x)\,dx .
$$

A density is not itself a probability, so it can exceed 1. Both kinds have a cumulative distribution function \(F(a)=P(X\le a)\).

## Expected value and variance

The **expected value** is the probability-weighted average, the point where the distribution would balance:

$$
E[X]=\sum_i x_i\,p(x_i) \quad\text{or}\quad E[X]=\int_{-\infty}^{\infty}x f(x)\,dx .
$$

It is linear: \(E[aX+b]=aE[X]+b\) and \(E[X+Y]=E[X]+E[Y]\), even when \(X\) and \(Y\) are dependent.

**Variance** measures spread around the mean \(\mu\):

$$
\mathrm{Var}(X)=E[(X-\mu)^2]=E[X^2]-\mu^2 .
$$

Its square root, the standard deviation, has the same units as \(X\). Shifting does not change spread, so \(\mathrm{Var}(aX+b)=a^2\mathrm{Var}(X)\). Variances add when the variables are independent.

### Worked example: a call option payoff

A stock will be worth 90, 100 or 120 with probabilities 0.3, 0.5 and 0.2. Then \(E[S]=101\), \(\mathrm{Var}(S)=109\) and the standard deviation is about 10.4.

A call with strike 100 pays \(\max(S-100,0)\), so

$$
E[\text{payoff}]=0.2\times 20=4 .
$$

Putting the average price into the payoff gives \(\max(101-100,0)=1\), which is very different. In general \(E[h(X)]\ne h(E[X])\). (This is an expected payoff, not a market price. Pricing uses risk-neutral probabilities and discounting.)

## Distributions worth knowing

| Distribution | Models | Mean | Variance |
|---|---|---|---|
| Bernoulli\((p)\) | one success or failure | \(p\) | \(p(1-p)\) |
| Binomial\((n,p)\) | successes in \(n\) independent trials | \(np\) | \(np(1-p)\) |
| Uniform\((a,b)\) | all values in a range equally likely | \((a+b)/2\) | \((b-a)^2/12\) |
| Exponential\((\lambda)\) | waiting time for an event | \(1/\lambda\) | \(1/\lambda^2\) |
| Normal\((\mu,\sigma^2)\) | sums of many small effects | \(\mu\) | \(\sigma^2\) |

If up and down days were independent and equally likely, the chance of at least 8 up days out of 10 would be

$$
\frac{\binom{10}{8}+\binom{10}{9}+\binom{10}{10}}{2^{10}}=\frac{56}{1024}\approx 5.5\% .
$$

The exponential distribution is **memoryless**: \(P(T>s+t\mid T>s)=P(T>t)\). Having already waited does not change the remaining wait.

To compare normal variables, **standardise** them: \(Z=(X-\mu)/\sigma\) has mean 0 and variance 1. About 68%, 95% and 99.7% of the probability lies within 1, 2 and 3 standard deviations.

### Where this shows up in finance

Expected value describes reward and standard deviation is a common measure of risk. The Black-Scholes model assumes log returns are normal with constant volatility. Real returns tend to have fatter tails, which is one reason to study richer models.

## Try it yourself

1. \(X\) is Bernoulli\((0.3)\). Find \(\mathrm{Var}(3X+4)\).
2. Waiting time is exponential with \(\lambda=0.5\) per minute. Find the mean and median.
3. For a normal variable, roughly what is the chance of being more than 2 standard deviations below the mean?

**Answers.** (1) \(9\times0.21=1.89\). (2) Mean 2 minutes, median \(\ln 2/0.5\approx1.39\) minutes. (3) About 2.5%.

*These notes follow Orloff and Bloom's MIT 18.05 class notes (Spring 2022). The explanations and finance connections are my own, so any mistakes are mine.*
