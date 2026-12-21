---
title: "Maths for Quant Finance, Probability 1: Counting, Conditional Probability and Bayes"
date: 2026-11-10
draft: false
description: "Learning notes from MIT 18.05: counting outcomes, conditioning on information, independence, and why base rates matter in Bayes' theorem."
math: true
---

## Why I am studying this

Option pricing, credit risk and trading signals all deal with uncertain outcomes. I worked through MIT's Introduction to Probability and Statistics (18.05, using Jeremy Orloff and Jonathan Bloom's Spring 2022 notes) to build that foundation before a Master's in Financial Engineering. This is the first of three write-ups on the probability block, in my own words, with worked examples and a link back to finance.

## Sample spaces and counting

An **experiment** is a repeatable procedure, its **sample space** is the set of possible outcomes, and an **event** is any subset of that set. When all outcomes are equally likely,

$$
P(E)=\frac{\text{number of outcomes in } E}{\text{total number of outcomes}} .
$$

So many probability questions are really counting questions. The key tool is "\(n\) choose \(k\)", the number of ways to pick \(k\) items from \(n\) when order does not matter:

$$
\binom{n}{k}=\frac{n!}{k!\,(n-k)!}.
$$

### Worked example: exactly one pair in poker

How likely is a five-card hand with exactly one pair? Pick the rank of the pair, then its two suits, then three other ranks, then a suit for each of those:

$$
P=\frac{13\binom{4}{2}\binom{12}{3}4^3}{\binom{52}{5}}=\frac{1{,}098{,}240}{2{,}598{,}960}\approx 0.423 .
$$

## Conditional probability

Conditional probability is how a probability changes once you learn something:

$$
P(A\mid B)=\frac{P(A\cap B)}{P(B)}, \qquad P(B)>0 .
$$

Rearranged, it gives the multiplication rule \(P(A\cap B)=P(A\mid B)P(B)\). If the sample space splits into non-overlapping cases \(B_1,\dots,B_n\), we get the **law of total probability**:

$$
P(A)=\sum_i P(A\mid B_i)\,P(B_i).
$$

A tree diagram is the same idea drawn out: multiply along each path, then add the paths that end in \(A\).

## Independence

\(A\) and \(B\) are independent when \(P(A\cap B)=P(A)P(B)\), so learning one tells you nothing about the other. It is an assumption to check, not a default. Loans in the same sector may all weaken in the same downturn.

## Bayes' theorem

Bayes' theorem reverses the direction of conditioning:

$$
P(B\mid A)=\frac{P(A\mid B)\,P(B)}{P(A)}.
$$

### Worked example: a default warning flag

These numbers are invented. Suppose 2% of borrowers default. A model flags 80% of those who will default, and also 10% of those who will not. A borrower is flagged. How likely is default?

$$
P(D\mid F)=\frac{0.8\times0.02}{0.8\times0.02+0.1\times0.98}=\frac{0.016}{0.114}\approx 14\% .
$$

The model catches most defaulters, yet most flagged borrowers repay. Good borrowers vastly outnumber bad ones, so even a small false positive rate produces many false alarms. This is the **base rate fallacy**.

### Where this shows up in finance

Credit scoring, fraud detection and trading signals all face this problem when the event is rare. "The signal catches 80% of crashes" does not mean a crash follows 80% of signals.

## Try it yourself

1. In how many ways can you choose 2 stocks from 5?
2. You draw two cards without replacement. What is the probability that both are aces?
3. In the default example, what if 10% of borrowers default instead of 2%?

**Answers.** (1) 10. (2) \(\frac{4}{52}\cdot\frac{3}{51}=\frac{1}{221}\). (3) \(\frac{0.08}{0.08+0.09}\approx47\%\).

*These notes follow Orloff and Bloom's MIT 18.05 class notes (Spring 2022). The explanations and finance connections are my own, so any mistakes are mine.*
