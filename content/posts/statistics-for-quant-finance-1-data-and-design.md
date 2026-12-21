---
title: "Maths for Quant Finance, Statistics 1: Data, Study Design and Summaries"
date: 2026-11-18
draft: false
description: "Learning notes from MIT 18.05: statistical reasoning, experimental design, descriptive statistics, and visualizing data for finance."
math: true
---

## Why I am studying this

Probability describes uncertainty in a model; statistics uses observed data to learn about that model and the world. For quantitative finance, this means collecting market data carefully, describing it honestly, and judging what it can tell us about returns, risk and pricing. These notes follow MIT 18.05, *Introduction to Probability and Statistics* (Spring 2022), in my own words.

## The three phases of statistical practice

Statistics often has three connected phases: **collecting data**, **describing data**, and **making inferences**. The quality of the conclusion depends on all three. A sophisticated analysis cannot repair data collected in a biased or inconsistent way.

An **observational study** records what happens without assigning treatments. An **experiment** deliberately assigns treatments or conditions. Random assignment can help separate a treatment effect from pre-existing differences between groups. In finance, an A/B test of two user experiences is an experiment; comparing returns of two stocks after the fact is observational.

## Describing a dataset

For observations (x_1,\ldots,x_n), the **sample mean** is

$$
\bar{x}=\frac{1}{n}\sum_{i=1}^n x_i.
$$

The mean uses every value but can be pulled by extreme observations. The **median** is the middle value after sorting and is more resistant to outliers. Quartiles and the **interquartile range**, (IQR=Q_3-Q_1), describe the middle half of the data. The **sample variance** and standard deviation describe spread:

$$
s^2=\frac{1}{n-1}\sum_{i=1}^n(x_i-\bar{x})^2, \qquad s=\sqrt{s^2}.
$$

The (n-1) denominator corrects the downward bias from estimating the population mean with the same sample.

### Worked example: daily returns

Suppose daily returns, in percent, are (-2,-1,0,1,7). The mean is (1\%), while the median is (0\%). The unusually high (7\%) return pulls the mean upward. Reporting both helps describe a skewed return sample more honestly than reporting the mean alone.

## Visualizing data

A **histogram** shows how numerical observations fall into intervals. A **scatterplot** shows the relationship between two numerical variables. The **empirical cumulative distribution function** (ECDF) at (x) is the fraction of observations no greater than (x):

$$
\widehat F_n(x)=\frac{\#\{i:x_i\le x\}}{n}.
$$

Plots can reveal skew, clusters, outliers, changing spread or a relationship that a single summary number hides. In finance, plotting returns over time as well as a histogram can expose volatility clustering and changing market conditions.

## A statistic is random

A **statistic** is a quantity calculated from sample data, such as the sample mean, sample variance or fraction of positive returns. Because the data could have been different, the statistic itself varies from sample to sample. This sampling variability is why an estimate should not be treated as an exact population truth.

## Where this shows up in finance

Before fitting a pricing or risk model, inspect the sample period, missing values, units, outliers and distribution. A mean return over a quiet year may not describe a crisis period. Good descriptive work helps identify when a model's assumptions may be unsuitable.

## Try it yourself

1. For (2,2,3,4,9), find the mean and median. Which is more affected by the largest value?
2. What fraction of observations is at or below the third sorted value in this five-point sample?
3. Why might a return histogram and a time plot reveal different information?

**Answers.** (1) Mean (4), median (3); the mean is more affected by 9. (2) (3/5). (3) The histogram shows the overall distribution, while the time plot preserves ordering and can show clustering or changing volatility.

*These notes follow Orloff and Bloom's MIT 18.05 class notes (Spring 2022). The explanations and finance connections are my own, so any mistakes are mine.*
