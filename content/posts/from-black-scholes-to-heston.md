---
title: "From Black–Scholes to Heston: Pricing NIFTY Options with Stochastic Volatility"
date: 2026-12-03
draft: false
description: "A practical exploration of characteristic-function pricing, Fourier integration and calibration."
math: true
---

## Introduction

*Draft this article around the research question: what changes when volatility is modelled as a stochastic process rather than a constant? Explain the scope of your NIFTY options dataset.*

## 1. Black–Scholes as a starting point

Introduce the assumptions and pricing framework. Explain why a single constant volatility is a restrictive benchmark for an index-option cross-section.

## 2. Heston stochastic volatility

Present the risk-neutral dynamics:

$$
dS_t=(r-q)S_t\,dt+\sqrt{v_t}S_t\,dW_t^S,
$$

$$
dv_t=\kappa(\theta-v_t)\,dt+\xi\sqrt{v_t}\,dW_t^v,
\qquad dW_t^S dW_t^v=\rho\,dt.
$$

Define each parameter and explain the economic role of correlation between price and variance shocks.

## 3. Characteristic function and Fourier pricing

Explain the characteristic-function representation, the pricing integral and the numerical choices in your implementation. Discuss branch selection and integration accuracy only to the extent verified by your code.

## 4. Batched numerical implementation

Explain why calibration requires repeated pricing, how batching reduces Python-loop overhead, and how you chose quadrature resolution and batch size.

## 5. Market data and calibration

Document the NSE data sources, quote-selection rules, treatment of illiquid contracts, maturity and rate conventions, dividend/carry inputs, objective function, parameter bounds and multi-start procedure.

## 6. Out-of-sample evaluation

Report the validation design and metrics. Explain the benchmark carefully: your reported Black–Scholes comparison uses one volatility parameter across the sample.

## 7. What the results do and do not show

Interpret the implied-volatility surface and pricing errors. Avoid attributing errors to market events unless you have evidence that directly tests the explanation.

## 8. Limitations and future work

Discuss parameter stability, bid–ask spreads, quote quality, numerical convergence, alternative benchmark specifications and possible extensions.

## Conclusion

Summarise what the implementation taught you about stochastic-volatility pricing and the practical gap between model formulation and empirical evaluation.

---

*This is an editorial scaffold, not a finished article. Replace the prompts with your own derivations, implementation details, plots and verified findings before removing `draft: false`.*
