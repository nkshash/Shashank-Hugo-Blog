---
title: "From Black–Scholes to Heston: Pricing NIFTY Options with Real Market Data"
date: 2026-12-03
draft: false
description: "I fitted two option-pricing models to NIFTY data. Here is what calibration taught me, and how each model did on quotes it hadn't seen."
math: true
---
 
## The question I started with
 
Black–Scholes is where most of us begin. It's fast, it has a closed-form answer, and it makes one very convenient assumption: volatility is constant.
 
A real option chain doesn't behave that way. Look at NIFTY options across strikes and expiries and the market implies a different volatility almost everywhere. So I wanted to know two things. How far can a single volatility take me? And if I let volatility move randomly, as Heston does, do I get better prices on quotes the model has never seen?
 
That became my [NIFTY option-pricing project](https://github.com/nkshash/Nifty-Option-Pricing-Black-Scholes-and-Heston-Stochastic-Volatility-Models).
 
## Getting the data right
 
I used end-of-day NIFTY index option data from the [NSE derivatives reports](https://www.nseindia.com/all-reports-derivatives): expiry, strike, option type, prices, volume and open interest. The models are fitted to settlement prices.
 
Thinly traded contracts can carry stale prices, and an optimiser will faithfully chase a bad number. So I filtered them out; every quote in the final files traded more than 200 contracts.
 
Each quote also needs a matching spot level, time to expiry, rate and dividend yield. NSE reports the dividend yield as a percentage, which I convert to a continuous yield:
 
$$
q=\ln\!\left(1+\frac{\text{Div Yield\%}}{100}\right)
$$
 
For the carry, I used the relationship between futures and spot:
 
$$
r-q\approx\frac{\ln(F/S)}{T}
$$
 
This sounds like bookkeeping, but it matters. A correct formula with misaligned inputs still gives wrong prices.
 
I then split the data by time:
 
| Sample | Dates (2026) | Quotes | Purpose |
|---|---|---:|---|
| Fitting (`test.csv`) | 31 Aug to 19 Nov | 13,707 | Choose the parameters |
| Validation (`validate.csv`) | 20 to 27 Nov | 3,178 | Test them |
 
Yes, the fitting file is called `test.csv`. It is not the test set.
 
## Black–Scholes: one number to explain everything
 
For spot \(S\), strike \(K\), maturity \(T\), rate \(r\), dividend yield \(q\) and volatility \(\sigma\):
 
$$
d_1=\frac{\ln(S/K)+(r-q+\tfrac{1}{2}\sigma^2)T}{\sigma\sqrt{T}},\qquad d_2=d_1-\sigma\sqrt{T}
$$
 
$$
C=Se^{-qT}N(d_1)-Ke^{-rT}N(d_2),\qquad P=Ke^{-rT}N(-d_2)-Se^{-qT}N(-d_1)
$$
 
Calibration here is simple. There is only \(\sigma\) to choose, so I minimised the mean squared price error with SciPy's `minimize_scalar`.
 
The answer was **13.35% annualised volatility**. On the fitting sample that gave an MAE of 25.99 points, an RMSE of 36.72 points and a bias of −9.18 points. Bias is model price minus market price, so on average the model was too cheap.
 
## Heston: letting variance move
 
Heston treats variance as its own random process that gets pulled back towards a long-run level:
 
$$
dS_t=(r-q)S_t\,dt+\sqrt{v_t}\,S_t\,dW_t^S
$$
 
$$
dv_t=\kappa(\theta-v_t)\,dt+\xi\sqrt{v_t}\,dW_t^v,\qquad dW_t^S\,dW_t^v=\rho\,dt
$$
 
There are now five parameters: starting variance \(v_0\), mean-reversion speed \(\kappa\), long-run variance \(\theta\), volatility of variance \(\xi\) and the correlation \(\rho\) between price and variance shocks.
 
To price an option, I use the model's characteristic function and integrate numerically (a Fourier method) to get two risk-neutral probabilities. Calls come from those, and puts from put–call parity.
 
## Calibration: where the real work is
 
Calibration means finding the five parameters that bring model prices closest to market prices. Writing the pricer was one job. Getting trustworthy parameters out of it was another.
 
### The objective
 
For each quote I take the pricing error divided by spot, then minimise the sum of squares:
 
$$
\min_{v_0,\kappa,\theta,\xi,\rho}\ \frac{1}{2}\sum_{i=1}^{N}\left(\frac{V_i^{model}-V_i^{market}}{S_i}\right)^2
$$
 
Dividing by spot adjusts for changes in the index level. It does not turn the error into a percentage of the premium, so expensive options with large point errors still carry more weight than cheap ones.
 
### Making it fast enough
 
An optimiser reprices the whole sample again and again. I batched the calculations as PyTorch complex tensors on the CPU, using 1,024 Gauss–Legendre points and cutting the integral off at 1,000. PyTorch is only doing tensor arithmetic here; SciPy's `least_squares` does the optimisation.
 
### Bounds and starting points
 
A five-parameter nonlinear fit can settle in different places depending on where it starts. I bounded every parameter, ran ten different starting points and kept the lowest-cost result.
 
The fit on all 13,707 quotes gave:
 
| Parameter | Meaning | Bounds | Fitted value |
|---|---|---|---:|
| \(v_0\) | Starting variance | 0.0001 to 1 | 0.0257 |
| \(\kappa\) | Mean-reversion speed | 0.01 to 10 | 4.88 |
| \(\theta\) | Long-run variance | 0.0001 to 1 | 0.0063 |
| \(\xi\) | Volatility of variance | 0.01 to 3 | 0.639 |
| \(\rho\) | Price–variance correlation | −0.99 to 0 | −0.374 |
 
### What the parameters say
 
- **Volatility starts high and drifts down.** The starting variance corresponds to about 16.0% volatility, and the long-run level to about 7.9%.
- **Reversion is fairly quick.** With \(\kappa=4.88\), half of the expected gap to the long-run level closes in about 0.14 years, or roughly seven weeks.
- **The correlation is negative.** Falls in the index tend to come with rising variance, which helps produce the downside skew. Note that my bounds did not allow a positive value.
- **Nothing is stuck on a bound.** All five values sit inside their ranges.
 
The long-run volatility of 7.9% looks low to me. My option data only reaches about four months to expiry, so I wouldn't read \(\theta\) as a reliable view of long-term NIFTY volatility.
 
### The Feller condition
 
Heston variance stays strictly above zero if \(2\kappa\theta\ge\xi^2\). My fit gives about 0.061 on the left and 0.409 on the right, so the condition is clearly **not** met. Variance can touch zero in the fitted model. The Fourier pricer still produces prices, but this would need care in a Monte Carlo simulation, and it suggests the model is stretching to match the smile.
 
### How good was the fit?
 
On the pooled fitting sample, these parameters give an MAE of **17.56 points**, an RMSE of **24.37 points** and a bias of **−0.97 points**. That is clearly better than Black–Scholes at 25.99 and 36.72.
 
I also looked at calibration date by date, across 56 dates. The average daily MAE was **8.03 points** (median 7.20) and the average daily RMSE **11.84 points** (median 11.19). The optimiser converged on 52 dates; the other four hit the 100-evaluation limit.
 
Don't compare 8.03 with 17.56 as if they were the same test. Refitting every day lets the parameters follow the market. One pooled set has to cover nearly three months. The gap suggests the "constant" parameters don't stay very constant.
 
## The held-out test
 
I froze the pooled parameters and the Black–Scholes volatility, then priced the 3,178 validation quotes using each day's spot, maturity and carry inputs.
 
| Model | MAE (points) | RMSE (points) | Bias (points) |
|---|---:|---:|---:|
| Black–Scholes | 22.27 | 29.56 | −20.46 |
| Heston | **11.81** | **16.93** | **−5.42** |
 
Heston cut MAE by about 47% and RMSE by about 43%. By option type:
 
| Model | Type | Quotes | MAE | RMSE | Bias |
|---|---|---:|---:|---:|---:|
| Black–Scholes | Calls | 1,441 | 20.73 | 27.50 | −17.39 |
| Black–Scholes | Puts | 1,737 | 23.54 | 31.16 | −23.01 |
| Heston | Calls | 1,441 | 14.74 | 19.69 | −4.85 |
| Heston | Puts | 1,737 | 9.38 | 14.25 | −5.88 |
 
Heston didn't win every slice. On 20 November, Black–Scholes priced calls better, with an MAE of 10.34 points against 14.42.
 
You might also notice that Heston's validation error is lower than its error on the fitting sample. That doesn't mean it predicts better than it fits. The two periods contain different quotes and market conditions, and five days is a small window.
 
![Heston validation errors by price, maturity and date, with their distribution](https://raw.githubusercontent.com/nkshash/Nifty-Option-Pricing-Black-Scholes-and-Heston-Stochastic-Volatility-Models/main/results/validation_error_analysis.png)
 
Errors spread out as option prices rise, and there are some clear outliers. The worst day was 23 November, followed by 25 November. Overall the errors cluster around zero with a longer negative side. The chart shows where the model struggled, but not why.
 
## What the volatility surfaces show
 
![Heston put implied-volatility surface, 27 November 2026](https://raw.githubusercontent.com/nkshash/Nifty-Option-Pricing-Black-Scholes-and-Heston-Stochastic-Volatility-Models/main/results/heston-put-implied-volatility-surface.png)
 
![Heston call implied-volatility surface, 27 November 2026](https://raw.githubusercontent.com/nkshash/Nifty-Option-Pricing-Black-Scholes-and-Heston-Stochastic-Volatility-Models/main/results/heston-call-implied-volatility-surface.png)
 
These take Heston prices and translate them back into Black–Scholes implied volatility. Under a single-volatility model this would be a flat sheet. Instead it bends across moneyness and maturity.
 
## What I'd be careful about
 
- **The benchmark is simple.** One volatility for everything is easy to beat. A strike- and expiry-dependent volatility surface would be a tougher opponent.
- **The two objectives differ.** Black–Scholes minimises raw squared errors; Heston minimises spot-scaled ones.
- **Carry inputs can get strange near expiry.** On 20 November, the rate input for the 23 November expiry was about −10.6% annualised. Annualising a small futures–spot gap over a few days can do that. I want to test how sensitive the results are to it.
- **Settlement prices aren't tradable quotes.** I haven't accounted for bid–ask spreads.
- **Multiple starts are not proof.** They improve the odds of a good solution without guaranteeing the best one.
 
## What I'd try next
 
1. Weight errors by vega or liquidity and see how the parameters change.
2. Track daily parameters over time to measure their stability.
3. Use a rolling calibration window and validate over a longer period.
4. Compare against a fitted Black–Scholes volatility surface.
 
My main takeaway: the headline score is only as good as the data, inputs and calibration behind it. Heston did clearly better on this sample, and it also gave me many more things to check.
 
*The code, data and result files are in the [project repository](https://github.com/nkshash/Nifty-Option-Pricing-Black-Scholes-and-Heston-Stochastic-Volatility-Models).*
 
