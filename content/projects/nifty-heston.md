---
title: "Heston Model: Stochastic Volatility Option Pricing"
date: 2026-12-01
weight: 1
kicker: "Quantitative Finance"
description: "Stochastic-volatility option pricing, compared against the Black–Scholes framework."
tech: ["Python", "NumPy", "pandas", "SciPy", "Matplotlib", "PyTorch"]
repo: "https://github.com/nkshash/Heston-Model-Stochastic-Volatility-Based-Option-Pricing"
math: true
---

## Overview

I'm studying and implementing the Heston model, in which the asset price and its variance follow correlated stochastic differential equations:

$$
dS_t=(r-q)S_t\,dt+\sqrt{v_t}\,S_t\,dW_t^S
$$

$$
dv_t=\kappa(\theta-v_t)\,dt+\xi\sqrt{v_t}\,dW_t^v,\qquad dW_t^S\,dW_t^v=\rho\,dt
$$

## What I'm exploring

- Monte Carlo simulation of asset price and variance paths
- Stochastic volatility and the leverage effect
- Heston outputs compared with Black–Scholes
- Model validation using market option prices, implied volatility and Greeks

## Methodology

- Implemented the Black–Scholes model as a constant-volatility benchmark.
- Implemented Heston pricing using its characteristic function and Fourier integration.
- Developed batched pricing calculations using PyTorch.
- Calibrated the five Heston parameters using bounded nonlinear least squares with multiple initialisations.
- Evaluated pricing errors on a held-out dataset.

## Validation results

The results cover 3,178 validation quotes across five valuation dates.

| Model | MAE (points) | RMSE (points) | Bias (points) |
|---|---:|---:|---:|
| Heston | 11.81 | 16.93 | -5.42 |
| Black–Scholes | 22.27 | 29.56 | -20.46 |

The Heston model's MAE is approximately 47% lower than this particular single-constant-volatility Black–Scholes benchmark. This is not a comparison against a fully calibrated strike- and maturity-dependent Black–Scholes volatility surface.

## Limitations and next steps

Open questions include quote filtering, liquidity and bid–ask effects, parameter identifiability, calibration stability and quadrature convergence.
