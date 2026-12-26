---
title: "Futures Trading, Part 3: Hedging with Futures"
date: 2026-12-25
description: "What hedging is, why it beats waiting or selling, systematic versus unsystematic risk, hedging a single stock, beta (and how to compute it with SLOPE), hedging a portfolio with Nifty futures, lot sizing and hedge limits."
tags: ["futures", "hedging", "beta", "portfolio", "risk"]
math: true
draft : false
---

In [Part 1](futures-trading-1-futures-explained.md) we used futures to take a view. In this post we use them for the opposite purpose: to **remove** risk from a position you already hold. That is **hedging**. We cover single stocks first, then portfolios using **beta** and Nifty futures.

*(Examples follow Zerodha Varsity, Module 4, chapter 11, with numbers recomputed. Differences from the module are flagged.)*

---

## 1. What is hedging?

Hedging is a technique to make a position indifferent to adverse market moves. An analogy: you grow a garden, stray cows come to eat it, and you put up a fence. Your portfolio is the garden, a falling market is the cow, and a futures position is the fence.

You can hedge a portfolio or an individual stock, and hedging does **not** require selling what you own.

---

## 2. Why hedge instead of waiting or selling?

Suppose you hold a stock at Rs 100 and fear a fall. You can:

1. **Do nothing** and hope it recovers.
2. **Sell** and hope to buy back lower.
3. **Hedge.**

**Why waiting is dangerous: losses are asymmetric.**

$$
\text{A fall of } 25\%: \; 100 \to 75. \qquad \text{Recovery needed: } \frac{100}{75}-1 = 33.3\%.
$$

A stock falls more easily than it climbs back. Deep losses need a larger percentage gain to repair, and stocks do not rally that easily outside a raging bull market.

**Why selling is not ideal.** You have to time the market twice (exit and re-entry), you trigger transaction costs, and you may lose long-term tax treatment on the holding (the module notes the long-term capital gains benefit).

**Hedging** leaves the stock position in place and neutralises the market's effect, "like a vaccine shot against a virus".

---

## 3. What risk are we hedging?

There are two kinds of risk in any stock.

| | Unsystematic risk | Systematic risk |
|---|---|---|
| Source | The company itself: falling revenue, weak margins, high financing cost, high leverage, management misconduct | The whole economy: GDP slowdown, interest rate tightening, inflation, fiscal deficit, geopolitical events |
| Affects | One company | All stocks |
| Remedy | **Diversification** | **Hedging** |

Example: HCL announces lower revenues. HCL's price falls, but its competitors do not necessarily fall. Splitting Rs 1,00,000 between HCL and another bank halves the damage from an HCL-only shock.

**Research cited in the module says about 21 stocks give essentially all the available diversification.** Beyond that the risk curve is flat. What remains is **systematic risk**, which diversification cannot remove.

![Diversification](/Shashank-Hugo-Blog/images/diversification.png)

*(The curve above is illustrative, not data from the module. It shows the shape: company risk falls as you add stocks, market risk stays.)*

> We **diversify** to cut unsystematic risk and we **hedge** to cut systematic risk. They are not the same thing.

---

## 4. Hedging a single stock

You bought 250 Infosys shares at Rs 2,284, which is Rs 5.71 lakh. Results are coming and you fear a bad number.

- You are **long** in spot. To hedge, take the opposite position in futures: **short** one lot (250 shares) of Infosys futures at Rs 2,285. Contract value is Rs 5,71,250.

| Infosys price | Long spot P&L | Short futures P&L | Net |
|---|---|---|---|
| 2,200 | -84 | +85 | **+1** |
| 2,290 | +6 | -5 | **+1** |
| 2,500 | +216 | -215 | **+1** |

Wherever the price goes, the net is about the same. The position is "frozen", or **directionally neutral**. (The Re 1 is the gap between the 2,284 spot purchase and 2,285 futures sale.)

### Limits of single-stock hedging

1. The stock must have a futures contract, and the number of shares you hold must **match the lot size**. If it does not, the P&L is not offset exactly.
2. If the stock has **no futures** (the module's example is South Indian Bank), use the **beta method** below with Nifty futures.
3. If the position is **small** (say Rs 50,000 or Rs 1,00,000), it is smaller than one lot of Nifty futures and **cannot be hedged with futures**. Options (next module) can hedge small positions.

---

## 5. Beta

**Beta ($\beta$)** measures the sensitivity of a stock to the market. Market indices have beta exactly **1**.

$$
\beta = \frac{\text{Cov}(r_{\text{stock}},\, r_{\text{market}})}{\text{Var}(r_{\text{market}})}
$$

It is the slope of a regression of the stock's returns on the market's returns.

| Beta | Reading |
|---|---|
| Below 0 (e.g. -0.4) | Moves **opposite** to the market. A +1% market move gives -0.4% |
| 0 | Independent of the market (very rare) |
| Between 0 and 1 (e.g. 0.6) | Same direction, **less** volatile: a low-beta stock |
| Above 1 (e.g. 1.2) | Same direction, **more** volatile: a high-beta stock |

**Example.** BPCL with beta 0.7:

- Market +1.5% means BPCL is expected to rise about **1.05%**.
- Market -1% means BPCL is expected to fall about **0.7%**.
- BPCL carries about 30% less systematic risk than the market.

Betas of some blue chips in January 2015: ACC 1.22, Axis Bank 1.40, BPCL 1.42, Cipla 0.59, DLF 1.86, Infosys 0.43, L&T 1.43, Maruti 0.95, Reliance 1.27, SBI 1.58.

### Computing beta in Excel

1. Download six months of daily closes for the stock and for Nifty.
2. Daily return = today's close / yesterday's close - 1.
3. `=SLOPE(known_y's, known_x's)` with **y = stock returns** and **x = Nifty returns**.

For TCS, from 3 Sep 2014 to 3 Mar 2015, this gives a beta of **0.62**. In Python the equivalent is `np.polyfit(nifty_returns, stock_returns, 1)[0]`.

Beta depends on the window and on the market index you use, so it is an estimate, not a constant.

---

## 6. Hedging a portfolio with Nifty futures

Why Nifty? A diversified portfolio has little unsystematic risk left. What remains is market risk, and Nifty futures are a direct, liquid way to take the opposite side of the market.

**The portfolio (Rs 8 lakh):**

| Stock | Beta | Investment (Rs) | Weight | Weighted beta |
|---|---|---|---|---|
| ACC | 1.22 | 30,000 | 3.75% | 0.046 |
| Axis Bank | 1.40 | 1,25,000 | 15.63% | 0.219 |
| BPCL | 1.42 | 1,80,000 | 22.50% | 0.320 |
| Cipla | 0.59 | 65,000 | 8.13% | 0.048 |
| DLF | 1.86 | 1,00,000 | 12.50% | 0.233 |
| Infosys | 0.43 | 75,000 | 9.38% | 0.040 |
| L&T | 1.43 | 85,000 | 10.63% | 0.152 |
| Maruti | 0.95 | 1,40,000 | 17.50% | 0.166 |
| **Total** | | **8,00,000** | 100% | **1.223** |

### Step 1: Portfolio beta

$$
\beta_P = \sum_i w_i\,\beta_i = 1.2229 \approx 1.223
$$

If Nifty rises 1%, the portfolio is expected to rise about 1.223%.

### Step 2: Hedge value

$$
\text{Hedge value} = \beta_P \times \text{Portfolio value} = 1.2229 \times 800{,}000 = \text{Rs } 978{,}350
$$

(The module rounds to Rs 9,78,400.) You need to short about **Rs 9.78 lakh** of Nifty futures, more than the portfolio itself, because the portfolio is high-beta.

### Step 3: Number of lots

Nifty futures at 9,025 and lot size 25 give contract value $9025\times25 = \text{Rs } 225{,}625$.

$$
\text{Lots} = \frac{978{,}350}{225{,}625} = 4.34
$$

Only whole lots trade. **4 lots under-hedges** and **5 lots over-hedges**, so a perfect hedge is usually impossible.

### Does it work? Nifty falls 500 points

Nifty goes from 9,025 to 8,525 (a 5.54% fall).

$$
\text{Short futures gain} = 4.33 \times 25 \times 500 = \text{Rs } 54{,}125
$$

$$
\text{Portfolio loss} \approx 5.54\% \times 1.223 \times 800{,}000 \approx \text{Rs } 54{,}200
$$

The two cancel. (The module shows 54,240 because it rounds the fall to 5.5% and uses beta 1.233 in one line, a typo for 1.223.)

![Portfolio hedge](/Shashank-Hugo-Blog/images/portfolio_hedge.png)

With whole lots:

| Hedge | Futures gain on -500 pts | Net after portfolio loss of 54,200 |
|---|---|---|
| 4 lots | Rs 50,000 | about -4,200 (under-hedged) |
| 5 lots | Rs 62,500 | about +8,300 (over-hedged) |

If the market **rises**, the hedge costs you exactly the same amount: you give up the same gain. That is the price of certainty.

### Hedging a stock with no futures

South Indian Bank has no futures contract. You hold Rs 5 lakh and its beta is 0.75.

$$
\text{Hedge value} = 500{,}000\times0.75 = \text{Rs } 375{,}000 \;\Rightarrow\; \frac{375{,}000}{225{,}625} = 1.66 \text{ lots of Nifty futures}
$$

The hedge is not perfect, because the stock's own (unsystematic) movements remain. It hedges only the **market-related** part.

---

## 7. A checklist for hedging

1. Find each stock's beta.
2. Compute each weight (investment / portfolio value).
3. Weighted beta = weight x beta, and sum to get portfolio beta.
4. Hedge value = portfolio beta x portfolio value.
5. Lots = hedge value / (Nifty futures price x lot size). Round to a whole number.
6. **Short** that many Nifty futures. Margin applies on the short, so keep cash for M2M (see Part 2).
7. Review: beta, lot size and index level all change, so re-balance the hedge. Lift the hedge when the danger passes.

**What a hedge does not do:**

- It does not remove company-specific risk (if your stocks fall for their own reasons, the hedge does not help).
- A beta estimate is noisy, so a hedge may over- or under-protect.
- Whole lots leave a small residual.
- Futures margin and M2M need cash while the hedge is open, even if the portfolio loss is only on paper.
- If the market rises you lose the upside.

---

## Key takeaways

1. Hedging insulates a position from adverse market moves, and the loss on the spot is offset by the gain in futures.
2. A fall of 25% needs a gain of 33.3% to recover, which is a good reason to hedge.
3. Unsystematic (company) risk is diversified. Systematic (market) risk is hedged. About 21 stocks give nearly full diversification.
4. For a single stock with futures, short the same quantity in futures.
5. Index beta is 1. Beta above 1 means a high-beta stock, below 1 a low-beta stock.
6. Beta is the slope of stock returns on market returns (`=SLOPE` in Excel).
7. Hedge value = portfolio beta x portfolio value. Lots = hedge value / Nifty contract value.
8. A perfect hedge is hard to build because of whole lots and estimation error.
9. Small positions below one Nifty lot cannot be hedged with futures. Options can (next module).

## Try it yourself

1. A portfolio of Rs 20 lakh has a beta of 0.8. Nifty futures are at 22,000 with lot size 25. How many lots of Nifty futures hedge it?
2. Nifty falls 4% and your portfolio of beta 1.2 falls 5.2% instead. What does that suggest about the beta estimate and the hedge?
3. Download 6 months of daily closes for a stock and Nifty. Compute beta with `=SLOPE`, then repeat with a 3-month window. How different are the two?
4. Show with numbers why a fall of 50% needs a 100% rise to recover.
