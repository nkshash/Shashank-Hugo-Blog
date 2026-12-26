---
title: "Futures Trading, Part 2: Margin and Mark to Market"
date: 2026-12-24
description: "Why margins exist, SPAN and exposure margin, daily mark to market, margin calls, the margin calculator, NRML, MIS, cover and bracket orders, spread margins and trailing stoploss, with worked examples."
tags: ["futures", "margin", "mark to market", "risk management", "SPAN"]
math: true
draft : false
---

In [Part 1](futures-trading-1-futures-explained.md) we saw that futures give leverage because you only deposit a small **margin**. This post explains why that margin exists, how profits and losses are settled **every day** (mark to market), what happens when your account runs low (a margin call), and how the margin you pay depends on what you tell the broker about your trade.

*(Examples follow Zerodha Varsity, Module 4, with the numbers recomputed.)*

---

## 1. Why margins are charged

In a forward there is no one watching, so the loser has a strong incentive to walk away. In futures every trade goes through an exchange, which **guarantees settlement**: it makes sure the winner gets paid and the loser pays. It does that with two tools:

1. **Margins:** a deposit collected up front.
2. **Mark to market (M2M):** daily cash settlement of profits and losses.

Together they make default almost impossible.

---

## 2. Mark to market (M2M)

Every day the futures price changes. At the end of the day, the profit or loss against the **previous day's closing price** is credited or debited to your account. Then the reference price is reset to today's close. The next day is a fresh start.

### Worked example: Hindalco futures

Lot size 2,000. Bought at Rs 165 on 1 Dec at 11:30 AM. Squared off on 4 Dec at 2:15 PM at Rs 170.10.

| Day | Reference price | Close | Daily M2M |
|---|---|---|---|
| 1 Dec | 165 (your buy) | 168.3 | +3.3 x 2,000 = **+6,600** |
| 2 Dec | 168.3 | 172.4 | +4.1 x 2,000 = **+8,200** |
| 3 Dec | 172.4 | 171.6 | -0.8 x 2,000 = **-1,600** |
| 4 Dec | 171.6 | exit 170.1 | -1.5 x 2,000 = **-3,000** |
| **Total** | | | **+10,200** |

Check using the simple method: $(170.10 - 165)\times 2000 = \text{Rs } 10{,}200$. M2M only changes the **timing** of cash flows, not the total.

The money you receive comes from the counterparty, collected from their margin by the exchange.

> M2M is what keeps both sides "fair and square" every single day, so losses cannot pile up unpaid.

---

## 3. Initial margin: SPAN plus exposure

When you open a futures position, the **initial margin (IM)** is blocked:

$$
\text{IM} = \text{SPAN margin} + \text{Exposure margin}
$$

- **SPAN margin** is the minimum required by the exchange. It comes from a risk algorithm whose key input is **volatility**. If expected volatility rises, SPAN rises. It is also called the **maintenance margin**.
- **Exposure margin** is an extra cushion over SPAN to cover M2M losses. It is roughly 4 to 5% of the contract value in the module's example (5% is used below).

Both are percentages of contract value ($\text{lot} \times \text{price}$), so **margin changes every day** as the futures price changes.

Both the **buyer and the seller** pay margin. Margin is similar for long and short.

---

## 4. A full life of a trade: HDFC Bank futures

Bought 1 lot (250 shares) at Rs 938.70 on 10 Dec 2014, squared off on 19 Dec at Rs 955.

- Contract value $= 250\times 938.7 = \text{Rs } 234{,}675$
- SPAN $= 7.5\% \to \text{Rs } 17{,}600$
- Exposure $= 5\% \to \text{Rs } 11{,}733$
- **IM $= 12.5\% \to \text{Rs } 29{,}334$** (blocked)

The table follows the account day by day. *Cash* is the initial margin plus all M2M so far. *Required* is 12.5% of the day's contract value.

| Date | Close | M2M | Cash balance | Required (SPAN + exp.) | SPAN only | Status |
|---|---|---|---|---|---|---|
| 10 Dec | 940 | +325 | 29,659 | 29,375 | 17,625 | OK |
| 11 Dec | 939 | -250 | 29,409 | 29,344 | 17,606 | OK |
| 12 Dec | 930 | -2,250 | 27,159 | 29,062 | 17,438 | Below total, above SPAN |
| 15 Dec | 949 | +4,750 | 31,909 | 29,656 | 17,794 | OK |
| 16 Dec | 933 | -4,000 | 27,909 | 29,156 | 17,494 | Above SPAN |
| 17 Dec | 925 | -2,000 | 25,909 | 28,906 | 17,344 | Above SPAN |
| 18 Dec | 938 | +3,250 | 29,159 | 29,312 | 17,588 | Above SPAN |
| 19 Dec | exit 955 | +4,250 | **33,409** | | | Squared off |

![HDFC cash versus SPAN](/Shashank-Hugo-Blog/images/hdfc_cash_vs_span.png)

Notice 12 Dec: cash (27,159) fell below the full requirement (29,062), but **stayed above SPAN** (17,438). The broker does not call you yet. Only SPAN, the maintenance margin, must be kept.

### Four ways to get the same P&L

$$
\begin{aligned}
&\text{1. Sum of M2Ms:} && 325-250-2250+4750-4000-2000+3250+4250 = 4{,}075\\
&\text{2. Cash released minus cash blocked:} && 33{,}409 - 29{,}334 = 4{,}075\\
&\text{3. Final minus initial contract value:} && 238{,}750 - 234{,}675 = 4{,}075\\
&\text{4. Price difference times lot:} && (955 - 938.7)\times 250 = 4{,}075
\end{aligned}
$$

---

## 5. Margin call

A **margin call** is the broker asking you to add money because your cash has fallen below the SPAN (maintenance) margin. If you do not, the broker will square off the position, often immediately.

**What if the HDFC position had been held to 20 Dec and the price fell to 880?**

| Item | Calculation | Value |
|---|---|---|
| M2M loss | $(955-880)\times 250$ | -18,750 |
| New cash | $33{,}409 - 18{,}750$ | 14,659 |
| New contract value | $250\times 880$ | 220,000 |
| SPAN (7.5%) | | 16,500 |
| Exposure (5%) | | 11,000 |
| Total required | | 27,500 |

Cash (14,659) is **below SPAN** (16,500), so the broker issues a **margin call**, or closes the position.

**A fall of 8% in one day** was enough to cause this, because leverage is about 8x at 12.5% margin.

---

## 6. The margin calculator

Margins vary from contract to contract because volatility varies. A margin calculator (Zerodha's in the module) gives the numbers.

**SPAN calculator.** Choose the exchange (NFO for NSE futures and options, MCX for commodities, CDS for currency), the product (futures or options) and the contract. It then gives the split:

| IDEA Cellular futures, lot 2,000 | Rs |
|---|---|
| SPAN | 22,160 |
| Exposure | 14,730 |
| **Initial margin** | **36,890** |

**Equity futures section.** It lists around 475 contracts with their NRML and MIS margins and also tells you **how many lots your cash can buy**.

*Task 1.* A trader has Rs 80,000. He wants ACC February futures held for three days (NRML Rs 48,686) and Infosys January intraday (MIS Rs 27,079).

$$
48{,}686 + 27{,}079 = 75{,}765 \le 80{,}000 \quad \Rightarrow \text{both trades are possible}
$$

*Task 2.* Rs 1,20,000 for Wipro futures. NRML Rs 36,806 per lot and MIS Rs 14,722 per lot.

$$
\left\lfloor \frac{120000}{36806}\right\rfloor = 3 \text{ lots (NRML)}, \qquad \left\lfloor \frac{120000}{14722}\right\rfloor = 8 \text{ lots (MIS)}
$$

(Intraday gives about 2.7 times the lots for the same cash.)

**BO and CO calculator.** For Biocon February futures, the module shows margin of Rs 9,062 with a stoploss, against Rs 11,545 for MIS and Rs 26,135 for NRML.

---

## 7. Why margin depends on what you tell the broker

Your broker's risk management system (RMS) is a program that approves every order within a fraction of a second. By default it only knows the **contract, quantity and price**. It does not know:

1. **How long** you will hold the trade.
2. **Your stoploss**, which is your maximum loss.

The more of that you reveal, the less uncertainty the RMS sees, and the **lower the margin**. (The module's analogy: tell a shopkeeper you will buy 50 televisions and pay cash today, and the price drops.)

**Overnight risk** is the risk that news arrives while the market is closed. For example, crude oil jumps 5% overnight, and you wake up long on BPCL with a loss. An intraday trade avoids it.

### Product types

| Product | Duration known? | Stoploss known? | Target? | Margin |
|---|---|---|---|---|
| **NRML**: normal, any duration | No | No | No | Highest (full SPAN + exposure) |
| **MIS**: margin intraday square off, closed by about 3:20 PM | Yes (intraday) | No | No | Lower |
| **CO**: cover order, intraday with a mandatory stoploss | Yes | Yes | No | Lower still |
| **BO**: bracket order, intraday with stoploss, target and optional trailing stoploss | Yes | Yes | Yes | Same as CO |

Why is the margin for BO the same as CO? The RMS cares only about **your risk, not your reward**, and the target does not change the risk.

*Example of how much it changes:* Nifty futures at 8,631 x 25 = Rs 215,775. NRML Rs 17,323 (about 8%), MIS Rs 6,937 (3.2%), BO/CO Rs 6,233 (2.9%).

---

## 8. Spreads and margin

When you are long one expiry and short another expiry of the same stock, the two legs offset, so risk and margin fall. Bharat Forge:

| Position | Margin (Rs) |
|---|---|
| Buy January only | 37,362 |
| Sell February only | 37,629 |
| Separately | 74,991 |
| **Buy Jan + sell Feb together** | **7,213** |
| Margin benefit | 67,778 |

*(The module states Rs 67,658. The correct difference is Rs 67,778.)*

A spread is not completely risk free (liquidity, volatility and execution risk remain), but the risk is drastically lower. Initiate one only when there is a real calendar-spread opportunity (see Part 1, Section 10).

---

## 9. The trailing stoploss

A **stoploss** exits a losing trade at a pre-decided price. A **trailing stoploss** moves it **up with the price** (for a long) to lock in profit. Without it, you can be right about direction and still get "stopped out" when a rally retraces.

*Example from the module.* Infosys futures, long at Rs 2,175, target Rs 2,220, stoploss Rs 2,150.

- Risk $= 2175 - 2150 = 25$ and reward $= 2220 - 2175 = 45$, a reward to risk ratio of **1.8**.
- Rule: every time the price rises 15 points, move the stoploss up to lock in profit. The path can run past the original target and capture more.

Key points:

- A trailing stop is available in a bracket order.
- There is no fixed rule for trailing. Use the step that fits the market.
- For a **short**, everything is mirrored: the stoploss sits **above** the entry and trails **down**.

---

## 10. Putting it all together

1. You choose a contract and a product type (NRML, MIS, CO or BO).
2. The RMS validates your margin and the exchange accepts the trade.
3. Initial margin (SPAN + exposure) is blocked. It changes daily with the contract value.
4. Each evening, M2M credits or debits your account.
5. If cash falls below SPAN, you get a **margin call**, or the broker squares you off.
6. When you exit, the margin is released along with the net cash.

---

## Key takeaways

1. Margins and M2M together protect the exchange and the broker from default.
2. Initial margin = SPAN (the exchange minimum, also called maintenance margin) plus exposure margin.
3. Both buyer and seller must deposit margin.
4. M2M settles profit or loss daily against the previous day's close. The total P&L is the same as price difference times quantity.
5. A margin call comes when cash falls below SPAN.
6. SPAN depends on volatility, which is why margins differ and change.
7. The more risk information you give the RMS (duration, stoploss), the lower the margin: NRML > MIS > CO = BO.
8. Hedged positions such as calendar spreads need far less margin.
9. A trailing stoploss lets profits run while protecting what has been made.

## Try it yourself

1. A trader is long 1 lot (500 shares) of a stock future at Rs 200 and the close the next day is Rs 196. What is the M2M? If the initial margin is 15% of contract value, of which SPAN is 10%, how much is blocked at entry, and what is the SPAN requirement at the new price?
2. Rebuild the HDFC table in a spreadsheet with a different path of closing prices. What price path triggers a margin call?
3. A BO has entry 2,175, stoploss 2,150, target 2,220 and trails 15 points. Write the stoploss after the price has touched 2,190, 2,205 and 2,220.
4. Why would an exchange charge **less** margin for a CO than a MIS order?
