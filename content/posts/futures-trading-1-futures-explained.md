---
title: "Futures Trading, Part 1: From Forwards to Futures"
date: 2026-12-23
description: "Forwards, futures contracts, leverage, payoffs, shorting, expiry and rollover, Nifty futures, impact cost, pricing, cash and carry, calendar spreads and open interest, with worked examples."
tags: ["futures", "derivatives", "leverage", "pricing", "quant finance"]
math: true
draft: false
---

Futures are the simplest derivative that a trader can actually use every day. A **derivative** is a security whose value is derived from another asset, called the **underlying**: a stock, an index, a bond, a commodity or a currency. This post builds futures from the ground up, starting with their older cousin, the forward, and finishing with pricing and open interest. Part 2 covers margin and mark to market, and Part 3 covers hedging.

*(The worked examples follow Zerodha Varsity's Module 4. Every number has been recomputed. Where my result differs from the module, I say so.)*

---

## 1. The forward contract

The earliest recorded idea of a forward is in Kautilya's *Arthashastra* (about 320 BC), which describes pricing standing crops and paying farmers well before the harvest. A forward is a private agreement between two parties to exchange an asset for cash, at a **price and date fixed today**.

**Example.** On 9 Dec 2014, ABC Jewelers agrees to buy 15 kg of 999 gold from XYZ Gold Dealers on 9 Mar 2015 at Rs 2,450 per gram.

$$
\text{Contract value} = 15{,}000\ \text{g} \times 2{,}450 = \text{Rs } 3.675\ \text{crore}
$$

ABC is the **buyer** of the forward (it fears prices will rise). XYZ is the **seller** (it fears prices will fall). Each has the opposite view, which is why they can trade with each other.

![Forward payoff on gold](/Shashank-Hugo-Blog/images/forward_payoff.png)

There are only three outcomes on 9 Mar 2015.

| Gold price on 9 Mar | Value of 15 kg | ABC (buyer) | XYZ (seller) |
|---|---|---|---|
| Rs 2,700 | Rs 4.05 cr | gains Rs 37.5 lakh | loses Rs 37.5 lakh |
| Rs 2,450 | Rs 3.675 cr | nothing | nothing |
| Rs 2,050 | Rs 3.075 cr | loses Rs 60 lakh | gains Rs 60 lakh |

*(The module rounds the first figure to Rs 38 lakh and writes Rs 59.5 lakh for the last. Exact arithmetic gives Rs 37.5 lakh and Rs 60 lakh.)*

Whatever one side gains, the other loses. That is the key property of every futures and forward trade: **a transfer of money, not a creation of it.**

### Settlement

- **Physical settlement:** the seller delivers the gold and the buyer pays the full price.
- **Cash settlement:** the two parties exchange only the difference. At Rs 2,700, XYZ simply pays ABC Rs 37.5 lakh.

### Why forwards are risky

1. **Liquidity risk.** You must find a counterparty with exactly the opposite view. Usually an investment bank searches for one, for a fee.
2. **Default (counterparty) risk.** If gold hits Rs 2,700, XYZ may simply not pay.
3. **Regulatory risk.** Forwards are OTC (over the counter) with no regulator, which raises the incentive to default.
4. **Rigidity.** The contract cannot be exited halfway if your view changes.

Futures were designed to remove these four problems while keeping the same transaction structure.

---

## 2. Futures versus forwards

A futures contract is a **standardised, exchange-traded forward** with a clearing guarantee. The exchange is the "financial supermarket" where many people with opposing views meet.

| | Forward | Futures |
|---|---|---|
| Where traded | OTC | Exchange |
| Terms | Customised | Standardised (lot size, expiry) |
| Counterparty risk | High | Practically none (exchange guarantee, margins, M2M) |
| Regulation | None | SEBI in India |
| Exit before expiry | Not possible | Anytime, by selling to someone else |
| Expiry | One date | Several (near, mid, far month) |
| Settlement | Physical or cash | Mostly cash |

Key terms:

- **Lot size:** the minimum quantity you can trade. It differs by asset.
- **Contract value:** $\text{Lot size} \times \text{Futures price}$.
- **Margin:** a good-faith deposit, a percentage of the contract value, blocked while you hold the position (Part 2).
- **Expiry:** the last date of the contract. In India, equity derivatives expire on the last Thursday of the month (the module's era), after which the contract ceases to exist.

> The futures price **mimics** the spot price like a twin. If spot rises, futures rise.

---

## 3. A complete futures trade: TCS

On 15 Dec 2014, TCS management warned about revenue growth for the December quarter and the stock fell 3.6%. The trader thought the fall was exaggerated, because December is always slow for Indian IT firms and the market already knew it. His view: **bullish**.

He buys TCS futures instead of the stock:

- Futures price Rs 2,374.90, lot size 125, expiry 24 Dec 2014.
- Contract value: $125 \times 2{,}374.90 = \text{Rs }296{,}862.50$.

**What happens when he presses "buy"** (all within seconds):

1. **Margin validation** by the broker's risk system (RMS).
2. **Counterparty search** on the exchange.
3. **Digital sign-off** of the agreement.
4. **Margin block** in the trading account.

### Three outcomes by 24 Dec

| TCS on expiry | P&L per share | P&L (125 shares) |
|---|---|---|
| Rs 2,450 | +75.10 | +Rs 9,387.50 |
| Rs 2,374.90 | 0 | 0 |
| Rs 2,300 | -74.90 | -Rs 9,362.50 |

*(The module rounds the third figure to Rs 75 and Rs 9,375.)*

### Squaring off

On 16 Dec TCS futures reach Rs 2,460. The trader can leave by **squaring off**: selling the contract he bought. A buyer is found, the position is "transferred", and the risk moves to the new holder.

P&L = (₹2,460 − ₹2,374.90) × 125 = ₹10,637.50

After the square off, the margin is released and the profit is credited **the same evening**. If he had held on until 23 Dec, when TCS futures were Rs 2,519.25, he would have made $(2519.25-2374.9)\times125 = \text{Rs } 18{,}043.75$. The person who bought from him at Rs 2,460 and held to 23 Dec would have made $(2519.25-2460)\times 125 = \text{Rs } 7{,}406.25$.

| Opening leg | View | Closing leg |
|---|---|---|
| Buy (long) | Bullish | Sell |
| Sell (short) | Bearish | Buy |

---

## 4. Leverage

Why use futures instead of buying the stock? **Leverage.**

A real estate analogy: an apartment costs Rs 1 crore. You pay a 10% booking amount (Rs 10 lakh) and the rest is paid during construction. The price rises 25% to Rs 1.25 crore and you sell. Profit Rs 25 lakh on Rs 10 lakh invested is a **250% return** from a 25% price move.

### TCS, spot versus futures

Capital Rs 1,00,000. Buy on 15 Dec at about Rs 2,362 and sell on 23 Dec at Rs 2,519 (spot and futures assumed equal).

| | Spot | Futures |
|---|---|---|
| Quantity | 42 shares | 2 lots = 250 shares |
| Capital used | Rs 99,204 | Margin Rs 82,670 (14% of Rs 2,95,250 per lot) |
| Exit value minus entry value | 42 x 157 = Rs 6,594 | 250 x 157 = Rs 39,250 |
| Reported return | 5.79% | 47.5% |
| Annualised | ~235% | ~1,925% |

*(The module computes the spot profit as 42 x 2,519 - 1,00,000 = Rs 5,798, treating the whole Rs 1,00,000 as invested although 42 shares cost Rs 99,204. Either way the point is the same.)*

The stock moved only 6.6%, yet the futures return on margin was 47.5%. **Annualising a nine-day return is a teaching device, not a promise.** It assumes you can repeat it every nine days with no losses.

### Measuring leverage

$$
\text{Leverage} = \frac{\text{Contract value}}{\text{Margin}} = \frac{295{,}250}{41{,}335} = 7.14\times
$$

$$
\text{Move that wipes out the margin} = \frac{1}{\text{Leverage}} = 14\%
$$

If the margin were only Rs 7,000, leverage would be 42.2x and a fall of just **2.4%** would erase your capital. The same 2.4% move in your favour would nearly double it. **Leverage is a double-edged sword**, and the more of it you use, the less room you have for being wrong. (The author personally keeps leverage near 10 to 12 times.)

![Spot versus futures return](/Shashank-Hugo-Blog/images/spot_vs_futures_return.png)

---

## 5. The payoff

At every possible exit price you either profit or lose. For a long futures position bought at $F_0$ and exited at $F_T$ with quantity $Q$:

$$
\text{Long payoff} = Q\,(F_T - F_0), \qquad \text{Short payoff} = Q\,(F_0 - F_T)
$$

For 2 lots of TCS at Rs 2,362 ($Q = 250$), every one-rupee move is worth Rs 250.

![Futures payoff](/Shashank-Hugo-Blog/images/futures_payoff.png)

Two properties follow:

1. **Linear payoff.** The profit line is straight. Contrast with options in the next module, whose payoffs bend.
2. **Zero-sum.** One side's gain equals the other side's loss. Summing every position, longs plus shorts, always equals zero.

---

## 6. Shorting

To **short** is to sell first and buy later. You profit if the price falls. A friendly analogy: you and a friend bet on a cricket match, you on India winning (long India), your friend on India losing (short India).

**Spot market shorting (intraday only).** The module's example: HCL Technologies, short 50 shares at Rs 1,990, target Rs 1,950, stoploss Rs 2,000.

- Target hit: $1990 - 1950 = +\text{Rs } 40$ per share.
- Stoploss hit: $1990 - 2000 = -\text{Rs } 10$ per share.
- The **stoploss on a short is always above the entry price.**

**Why only intraday in the spot market?** The exchange does not distinguish a short sale from a normal sale, and it checks delivery obligations after the market closes. If you carry a short overnight you cannot deliver the shares. That is a **short delivery**, settled in an auction with a penalty that can reach about 20% above your short price. Squaring off before close means no obligation exists.

**Futures shorting has no such limit.** You can carry a short futures position overnight, and the margin and M2M work exactly as for a long.

Example: short one lot of HCL futures (125 shares) at Rs 1,990. The daily closes lead to M2M flows of +1,000, +875, -625, -1,125, +2,375 and +625, which total Rs 3,125. Check: $(1990-1965)\times125 = \text{Rs } 3{,}125$.

---

## 7. Expiry, rollover and calendar spreads

At any time the exchange lists **three contracts**: current (near) month, mid month and far month. Current expires, the mid becomes current, and a new far month appears the next morning.

Example, Bharat Forge in January 2015: Jan Rs 1,022.8, Feb Rs 1,032, Mar Rs 1,037.4. **Later expiry means a higher price**, because of the cost of carry (see Section 10).

**Rollover:** you want a view that outlasts the near month, so you square off the near contract close to expiry and buy the next one. Traders usually roll rather than buy far months because the near month is the most **liquid**. TV channels report "rollover data": a high share of longs rolled is read as bullish, high rollover of shorts as bearish. The module calls this a market perception rather than a proven signal.

**Calendar spread:** buy one expiry and sell another of the same stock at the same time. Price moves hit both legs almost equally and cancel.

| Spot falls 10 points (lot 250) | P&L |
|---|---|
| Long Jan only | -Rs 2,500 |
| Long Jan + short Feb | -2,500 + 2,500 = 0 |

A hedged spread needs far less margin: Jan alone Rs 37,362, Feb alone Rs 37,629, but the combination only Rs 7,213. (The module quotes a margin benefit of Rs 67,658, but 74,991 minus 7,213 is **Rs 67,778**.)

---

## 8. Nifty futures

The Nifty 50 futures are the most traded contract in India and among the top index futures in the world.

- Underlying: the Nifty index itself. Example price Rs 8,631, lot size 25, so contract value $= 8631 \times 25 = \text{Rs } 215{,}775$.
- Margins at that time (Zerodha): NRML Rs 17,323 (about 8% of contract value), MIS Rs 6,937, BO and CO Rs 6,233.

### Liquidity and impact cost

**Liquidity** is how easily you can buy or sell without moving the price. Impact cost measures the loss on a **round trip**: buy at the best ask, then immediately sell at the best bid.

$$
\text{Impact cost} = \frac{\text{Ask} - \text{Bid}}{(\text{Ask}+\text{Bid})/2}
$$

| | Ask | Bid | Round-trip loss | Impact cost |
|---|---|---|---|---|
| MRF (stock) | 38,364.95 | 38,266.25 | Rs 98.70 | **0.26%** (module rounds to 0.3%) |
| Nifty futures | 8,769.9 | 8,768.8 | Rs 1.10 | **0.0125%** |

Nifty is about 20 times cheaper to trade. For an illiquid contract, a market order can be costly, so use a limit order.

### Why traders like Nifty futures

1. **Diversified:** 50 stocks remove company-specific (unsystematic) risk.
2. **Hard to manipulate** compared with single stocks.
3. **Very liquid:** tiny impact cost.
4. **Lower margins** than single-stock futures (module quotes 12 to 15% for Nifty versus up to 45 to 60% for some stocks).
5. **A broad economic call** is easier than guessing one company.
6. **Technical analysis works better** on liquid instruments.
7. **Lower volatility:** about 16 to 17% annualised for Nifty versus 30% or more for Infosys.

---

## 9. Margin, M2M and the platform in one paragraph

Futures trading requires an **initial margin** (SPAN plus exposure margin), and profits and losses are settled in cash **every day** (mark to market). That machinery is why the exchange can guarantee that nobody defaults. It is explained in full in **Part 2**.

---

## 10. Futures pricing

Futures trade at a premium to spot because holding the asset until expiry costs interest, less any dividends you earn.

$$
F = S\left[1 + r_f\,\frac{x}{365} - d\right]
$$

where $S$ is spot, $r_f$ the annual risk-free rate (the 91-day T-bill is a proxy, 8.35% at the time), $x$ the days to expiry and $d$ the dividend yield over the period. This is the **fair value**. The difference $F - S$ is the **basis** or spread.

**Infosys**, spot Rs 2,280.50, $r_f = 8.3528\%$, no dividend:

| Contract | Days | Fair value | Market |
|---|---|---|---|
| Current | 7 | 2,284.15 | 2,284 |
| Mid | 34 | 2,298.24 | not shown in the module text |
| Far | 80 | 2,322.25 | not shown in the module text |

*(The module prints Rs 2,283 for the first and Rs 2,299 for the second. Direct computation gives 2,284.15 and 2,298.24, so the current-month market price of Rs 2,284 matches the fair value closely. The module only shows the mid and far market prices as screenshots.)*

The longer the maturity, the larger the gap between fair and market price, because of transaction costs, margins, and expected dividends.

**Premium and discount.** Futures above spot is a **premium** (called **contango** in commodities). Futures below spot is a **discount** (**backwardation**). At expiry the basis is zero: futures **converge** to spot. If you hold a position to expiry, the exchange squares it off at the spot price.

![Basis convergence](/Shashank-Hugo-Blog/images/basis_convergence.png)

### Cash and carry arbitrage

Suppose Wipro spot is Rs 653, $r_f = 8.35\%$, 30 days to expiry, so fair value $653\times(1+0.0835\times30/365) \approx \text{Rs }657.5$. If futures instead trade at **Rs 700**, they are expensive, and you can lock in the difference:

- **Buy spot at 653**, **sell futures at 700**.

| Price at expiry | Spot leg | Futures leg | Net |
|---|---|---|---|
| 675 | +22 | +25 | **+47** |
| 645 | -8 | +55 | **+47** |
| 715 | +62 | -15 | **+47** |

![Cash and carry](/Shashank-Hugo-Blog/images/cash_and_carry.png)

Whatever happens, the profit is 47 points (before costs). The rule for any spread: **buy the cheap leg, sell the expensive one.**

### Calendar spread (arbitrage between expiries)

Wipro: spot 653; current month fair 658 but market 700; mid month fair 663, market 665. The current month looks expensive relative to the mid month, so:

- **Sell current at 700, buy mid at 665.** The spread is 35 points.

| Expiry price | Short current | Long mid | Net |
|---|---|---|---|
| 660 | +40 | -5 | **+35** |
| 690 | +10 | +25 | **+35** |
| 725 | -25 | +60 | **+35** |

The key assumption is that the mid month stays close to its fair value while the current month converges. Margins are low because the position is hedged.

---

## 11. Open interest and volume

**Open interest (OI)** is the number of contracts that are currently open. **Volume** is the number of contracts that traded during the day (each buyer and seller pair counts once).

The module's five-trader example, with five traders and Nifty futures:

| Day | What happened | OI |
|---|---|---|
| Mon | Arjun buys 6 and Varun buys 4 from Neha (new contracts) | 10 |
| Tue | Neha hands 8 shorts to John (transfer only) | **10** |
| Wed | John adds shorts, Arjun and Varun add longs, Neha closes | 15 |
| Thu | Vikram sells 25 and the buyers take them | 30 |
| Fri | Vikram squares off 20 | 10 |

![Open interest](/Shashank-Hugo-Blog/images/open_interest_week.png)

Rules:

- **New position created**: OI goes up.
- **Position closed**: OI goes down.
- **Position transferred** from one trader to another: OI **does not change**.
- Add every long as +1 and every short as -1: the total is always **zero**, which is why derivatives are zero-sum.

Nifty OI was about 2.78 crore contracts in March 2015. Larger OI means a more liquid market.

### Reading price with volume and OI

Neither number means much alone. Pair each with price:

| Price | Volume | Reading |
|---|---|---|
| Up | Up | More longs, bullish |
| Down | Down | Longs covering (long unwinding), a bearish trend may end |
| Down | Up | More shorts, bearish |
| Up | Down | Shorts covering (short covering), a bullish trend may end |

| Price | OI | Reading |
|---|---|---|
| Up | Up | Bullish: new longs |
| Down | Down | Bearish trend may end: positions closing |
| Down | Up | Bearish: new shorts |
| Up | Down | Bullish trend may end: short covering |

OI gives a sense of the strength of each side, not a direction by itself. **Unusually high OI with a rapid price move** signals leverage and euphoria, and a small trigger can set off panic.

---

## Key takeaways

1. A forward is the OTC ancestor of futures. Futures keep the structure but standardise it and add an exchange guarantee.
2. Contract value is lot size times futures price. Margin is a percentage of it.
3. Leverage is contract value divided by margin. It magnifies gains and losses equally.
4. The futures payoff is linear and zero-sum.
5. Shorting means sell first, buy later. In the spot market it is intraday only. In futures you can carry it overnight.
6. Three expiries trade at any time. Rollover moves a position from one to the next.
7. Impact cost measures liquidity. Nifty futures are among the cheapest contracts to trade.
8. Fair value is $S\left(1+r_f\frac{x}{365}-d\right)$. Futures converge to spot at expiry, which makes cash and carry and calendar spreads possible.
9. OI counts open contracts and changes only when positions are opened or closed. Read it with price and volume.

## Try it yourself

1. A stock futures lot is 500 shares at Rs 420, with 15% margin. Find the contract value, margin and leverage. How far must the stock fall before the margin is gone?
2. Using the pricing formula with $r_f = 7\%$, spot 1,000, 45 days and a Rs 5 dividend expected inside the period, find the fair value of the futures. (Convert the dividend to a yield first.)
3. Spot is 1,000, futures trade at 1,020, and the fair value is 1,012. Describe the cash and carry trade. What is the locked-in gain per share before costs, and how much is left after paying the 12-point cost of carry?
4. OI was 40 lakh. A trader with a long of 5 lakh sells to a new buyer, and another trader squares off a short of 3 lakh against a long. What is the OI now?
