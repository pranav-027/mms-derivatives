# STUDY NOTES: OPTIONS, COMMODITY DERIVATIVES & ETHICAL ISSUES IN DERIVATIVES

## Course: Managerial Studies | Exam Format: Theory + MCQs

---

# UNIT 1: OPTIONS

## 1.1 Meaning of Options

An **option** is a derivative – a contract that gives the buyer the **right, but not the obligation**, to buy or sell the underlying asset by a certain date (**expiration date**) at a specified price (**strike price**).

### Key Characteristics

- **Two types:** Call (buy) and Put (sell)
- **American-style options:** Can be exercised **any time prior to expiration**
- **European-style options:** Can be exercised **only on expiration date**
- **Underlying assets:** Stocks, ETFs, commodities, currencies, indices, futures contracts
- **Expiry:** Usually **last Thursday** of a calendar month
- **Value becomes zero** on expiry date
- **No obligation to honor** – unlike futures contracts
- Options derive their value from the underlying asset

---

## 1.2 Types of Options

### a) Call Option

A **call option** gives the holder/buyer the right to **buy** the underlying asset at a predetermined price on a given date.

- **Long Call** = Buying a call option
- **Short Call** = Selling a call option
- **Premium** = Price paid by buyer

**Profit Condition:**
$$\text{Spot Price} - \text{Strike Price} > \text{Premium Paid}$$

**Example:** Tata Motors stock with strike price ₹665 and premium ₹12.05, expiring October 26, 2023.

### b) Put Option

A **put option** gives the holder/buyer the right to **sell** the underlying asset to the option seller.

- **Long Put** = Buying a put option
- **Short Put** = Selling a put option

---

## 1.3 Features of an Options Contract

### a) Option Chain

A chart showing **real-time data** on premiums, open interest, option Greeks, etc.

### b) ITM, OTM and ATM (Profitability Indicators)

| Term                       | Meaning                                                                             |
| -------------------------- | ----------------------------------------------------------------------------------- |
| **ITM (In-the-Money)**     | Exercising option gives **profit**                                                  |
| **OTM (Out-of-the-Money)** | Exercising option gives **loss**                                                    |
| **ATM (At-the-Money)**     | Strike price is **nearest to market price**; profit/loss is minimal (Spot = Strike) |

### c) No Obligation to Buy or Sell

Unlike futures, the buyer can choose **not to exercise** if market price is more favorable than strike price.

### d) Lot Size

Cannot buy a single unit – must buy a **minimum number** specified by exchange.
**Example:** Tata Motors lot size = 1,425 contracts; at ₹12.05 each, minimum investment = **₹17,171.25**

### e) Settlement of an Option

- **Physical Settlement** OR **Cash Settlement**
- **All options in India are settled by CASH SETTLEMENT** – no stock delivery; profit transferred to account

### f) Options Greeks

Important ratios that help understand the options market.

### g) American vs. European Options

- **American Options** – Exercised any time up to expiration (select security options at NSE)
- **European Options** – Exercised only on expiration date (all index options at NSE)

---

## 1.4 Understanding Options Pricing

### Two Components of Option Premium

#### a) Intrinsic Value

Difference between the **strike price** and the **actual market price** of the underlying asset.

**Example:** Strike = ₹665; Market = ₹700 → Intrinsic Value = **₹35**

#### b) Time Value

- Affects premium based on **likelihood of becoming ITM**
- Changes with time
- Reason actual option price differs from intrinsic value

---

## 1.5 Advantages of Options Trading

1. **Low Cost of Entry** – High leverage; small amount required vs. buying actual stocks
2. **Hedging Against Risks** – Like buying insurance for portfolio; premium is the maximum risk
3. **Flexibility** – Can be used for any potential price movement view

---

## 1.6 Disadvantages of Options

1. **Lower Liquidity** – Few traders; buy at higher rate, sell at lower rate
2. **Risk** – Sellers may lose unlimited amounts
3. **Complicated** – Need correct call on price movement AND timing

---

## 1.7 Options vs. Futures

| Feature                   | Futures                                              | Options                                       |
| ------------------------- | ---------------------------------------------------- | --------------------------------------------- |
| **Definition**            | Legally binding agreement to buy/sell at fixed price | Right (not obligation) to buy/sell            |
| **Obligation**            | Both parties required                                | Buyer no obligation; seller may have to honor |
| **Risk**                  | High; full market exposure                           | Buyer: limited to premium; Seller: high       |
| **Profit/Loss Potential** | Both unlimited                                       | Buyer: unlimited profit; loss = premium       |
| **Upfront Cost**          | Margin only                                          | Non-refundable premium                        |
| **Execution**             | Auto-executed on expiry                              | Buyer chooses (auto if ITM)                   |
| **Flexibility**           | Less flexible                                        | High flexibility                              |
| **Use Case**              | Hedging/speculation with high certainty              | Cautious investments / volatile markets       |
| **Margin**                | Margin account + daily MTM                           | Sellers need margin; buyers pay premium       |
| **Liquidity**             | More liquid in commodities/index                     | Lower than futures                            |

---

## 1.8 Key Options Terminology

| Term                              | Meaning                                     |
| --------------------------------- | ------------------------------------------- |
| **Underlying Asset**              | Financial instrument the option is based on |
| **Strike Price (Exercise Price)** | Pre-agreed price for buying/selling         |
| **Premium**                       | Cost of option paid by buyer to seller      |
| **Expiration Date**               | Date when contract ends                     |
| **Long**                          | Buying an option                            |
| **Short**                         | Selling/writing an option                   |
| **ITM**                           | Has intrinsic value                         |
| **OTM**                           | No intrinsic value                          |
| **ATM**                           | Spot = Strike                               |

---

## 1.9 Options Pay-offs

**Definition:** Potential gains or losses when buying/selling options. Buyers can have unlimited profits with limited losses; sellers have limited profits and unlimited losses.

| Position        | Description                                                     |
| --------------- | --------------------------------------------------------------- |
| **Long Asset**  | Investor buys underlying asset                                  |
| **Short Asset** | Investor sells underlying asset                                 |
| **Long Call**   | Right to buy; profits if spot > strike; loss limited to premium |
| **Short Call**  | Sells right to buy; loses if spot > strike; profit = premium    |
| **Long Put**    | Right to sell; profits if spot < strike; loss = premium         |
| **Short Put**   | Sells right to sell; loses if spot < strike; profit = premium   |

---

## 1.10 Option Trading Strategies

### Bullish Strategies (Expecting Price Rise)

#### 1. Bull Call Spread

- Buy call at lower strike + Sell call at higher strike (same expiry)
- **Objective:** Profit from moderate price rise
- **Risk:** Net premium paid
- **Reward:** Difference in strikes – net premium

#### 2. Bull Put Spread

- Sell put at higher strike + Buy put at lower strike
- **Objective:** Profit from moderate rise
- **Risk:** Difference in strikes – net credit
- **Reward:** Net credit received

#### 3. Bull Call Ratio Backspread

- Buy more calls than you sell (aggressive bullish)
- **Reward:** Potentially unlimited if price rises significantly

#### 4. Synthetic Call

- Long underlying asset + Buy put option
- Mimics long call payoff
- **Risk:** Premium for put
- **Reward:** Unlimited upside

### Bearish Strategies (Expecting Price Fall)

#### 5. Bear Call Spread

- Sell call at lower strike + Buy call at higher strike
- **Risk:** Difference in strikes – net credit
- **Reward:** Net credit received

#### 6. Bear Put Spread

- Sell put at lower strike + Buy put at higher strike
- **Risk:** Net premium paid
- **Reward:** Difference in strikes – net premium

#### 7. Strip

- Buy 1 call + 2 puts (same strike & expiry)
- **Bearish bias** – unlimited reward, higher for downside

#### 8. Synthetic Put

- Short underlying asset + Buy call
- Mimics long put
- **Reward:** Unlimited if price falls

### Volatility Strategies

#### 9. Long Straddle

- Buy call + Buy put (same strike & expiry)
- For volatile markets
- **Reward:** Unlimited; **Risk:** Net premium

#### 10. Short Straddle

- Sell call + Sell put (same strike & expiry)
- For low-volatility markets
- **Reward:** Net premium; **Risk:** Unlimited

#### 11. Long Strangle

- Buy OTM call + Buy OTM put (different strikes, same expiry)
- **Reward:** Unlimited; **Risk:** Premium

#### 12. Short Strangle

- Sell OTM call + Sell OTM put
- For low volatility
- **Reward:** Net premium; **Risk:** Unlimited

### Intraday Trading Strategies (Same-day buying & selling)

#### 13. Momentum Strategy

- Buy in direction of trend (calls if bullish; puts if bearish)

#### 14. Breakout Strategy

- Identify support/resistance; buy calls if breaks resistance; puts if breaks support

#### 15. Reversal Strategy

- Buy puts in overbought market; calls in oversold market

#### 16. Scalping Strategy

- Multiple daily trades to capture small price movements

#### 17. Moving Average Crossover Strategy

- Use moving averages for buy/sell signals
- Short-term MA > Long-term MA → buy calls

#### 18. Gap and Go Strategy

- Trade based on price gaps at market opening
- Gap up → buy calls; Gap down → buy puts

---

## 1.11 Commonly Used Strategies

### a) Naked Strategies

Sell call/put **without owning the underlying** – aim to profit from premium with high risk.

- **Naked Calls** – Unlimited risk if stock rises
- **Naked Puts** – Substantial risk if stock falls
- Suitable only for **experienced traders** with margin accounts

### b) Basic Strategies

Long-term plans with vision, mission, SWOT analysis, SMART objectives, and KPIs.

### c) Protective Strategies

Proactive techniques to **prevent harm and mitigate risk** (safety gear, hedges, security protocols).

### d) Covered Call

**Income-generating** strategy – hold long position in asset (usually 100 shares) + simultaneously sell call option on same asset. Neutral-to-bullish strategy.

### e) Straddle & Strangle

Discussed above – exploit volatility (long) or stability (short).

---

## 1.12 Neutral Options Strategies

### 1. Iron Condor Strategy

- Combines **bear call spread + bull put spread**
- Sells OTM call + OTM put; buys higher strike call + lower strike put
- **For low-volatility, range-bound markets**
- Limited risk and profit

### 2. Butterfly Spread Strategy

- Three strikes
- Buy ITM call + ITM put + Sell two ATM options
- For specific price range expectation

### 3. Straddle Strategy

- Buy call + put at same strike & expiry
- Profits from significant movement either direction

### 4. Strangle Strategy

- Buy call + put with different strikes
- Wider profit potential than straddle
- Requires significant price movement to be profitable

### 5. Collar Strategy

- Buy 100 shares + Buy protective put + Sell covered call
- Protects profits and controls risk
- **Execution:**
  1. Buy 100 shares
  2. Buy put against stock
  3. Sell call to generate income

---

## 1.13 Risk Management in Options Trading

1. **Position Sizing** – Limit % of portfolio per trade
2. **Don't Over-Leverage** – Use only affordable leverage
3. **Use Stop Losses** – Exit if price moves against you by certain %
4. **Diversify Strategies** – Spread risk across market conditions

---

## 1.14 Option Valuation Strategies

### a) Binomial Option Pricing Model

- Simplest method
- Assumes **perfectly efficient markets**
- Prices option at each point of specified time frame
- Asset price either goes up or down per period
- Calculate payoffs, discount, find present value

### b) Black-Scholes Model

- Discovered in **1973** by **Fischer Black** and **Myron Scholes**
- Both received **Nobel Memorial Prize in Economics**
- Mainly for **European options on stocks**

**Assumptions about Stock Price:**

1. Continuously compounded returns are normally distributed and independent over time
2. Volatility is known and constant
3. Future dividends are known

**Assumptions about Economic Environment:**

1. Risk-free rate known and constant
2. No transaction costs or taxes
3. Possible to short-sell with no cost; borrow at risk-free rate

**Main Variables:**

- **S** = Current price of underlying asset
- **K** = Strike price
- **σ** = Volatility (trickiest input)
- **T** = Time until expiration
- **r** = Risk-free interest rate
- **δ** = Dividend yield

**Key Probabilities:**

- **N(d₁)** = Risk-adjusted probability of receiving stock at expiration if option finishes ITM
- **N(d₂)** = Risk-adjusted probability that option will be exercised

**Limitation:** Cannot be applied to American-style options (early exercise feature)

### c) Monte-Carlo Simulation

- More sophisticated method
- Simulates possible future stock prices
- Discounts expected option payoffs

**Two Scenarios:**

- **Scenario 1** – Binomial model with many periods (h = T/N)
- **Scenario 2** – Continuous time using **Geometric Brownian Motion** (random walk)

**Geometric Brownian Motion Variables:**

- S = Stock price
- ΔS = Change in stock price
- μ = Expected return
- t = Time
- σ = Standard deviation of stock returns

---

## 1.15 Options & Taxation in India

### Classification

- F&O income = **Non-speculative business income**
- Taxed at applicable income tax slab rates (5% to 30%)
- **Not treated as Capital Gains**
- Losses can be **set off** against business income
- Carried forward for **8 years** (if return filed on time)

### Key Aspects

| Aspect                   | Detail                                                                          |
| ------------------------ | ------------------------------------------------------------------------------- |
| **Taxable Income**       | Profits added to total income                                                   |
| **Deductions**           | Broker commissions, internet, advisory fees                                     |
| **Turnover Calculation** | Absolute sum of profits and losses                                              |
| **Audit Required**       | If turnover > ₹10 crore (95% digital), or profit < 6% with turnover ₹2-10 crore |
| **Presumptive Taxation** | Section 44AD – 6% of turnover as presumptive profit                             |
| **ITR Form**             | **ITR-3** for F&O income                                                        |

### Specific Situations

- **ESOPs:** Difference between FMV on exercise and exercise price taxed as perquisite
- **US Index Options (e.g., SPX, RUT):** May qualify for **60/40 long-term/short-term** treatment under Section 1256

### F&O Trading Tax Treatment

- Considered **non-speculative business** (settled on recognized exchanges)
- Profits added to total taxable income
- Losses can be set off and carried forward
- **Advance Tax** required if liability exceeds threshold

---

# UNIT 2: COMMODITY DERIVATIVES

## 2.1 Meaning of Commodity Derivatives

**Commodity derivatives** are financial instruments linked to price movements of underlying commodities (oil, gold, wheat, natural gas).

- Used for **speculation** or **hedging risks**
- Underlying asset = commodity (not directly owned)
- Includes derivatives on agricultural products, energy resources, metals
- Allow profit without physical handling
- Can be **traded on market** or used as **exchange-traded derivatives**

### Types of Commodity Derivative Contracts

1. **Forwards**
2. **Options**
3. **Futures**
4. **Swaps**

---

## 2.2 Features of Commodity Derivatives

1. **Tangible physical asset** as underlying; market distributed nationwide; major activity in production/consumption centers
2. **Supply and quantity uncertain** – participants include farmers, traders, manufacturers, brokers, FPOs
3. **Standardized period** as per Stock Exchange specifications with expiry date
4. Regulated by **SEBI since 28 September 2015** (previously by Forward Markets Commission)
5. **Anonymous trading** between two parties on Stock Exchange; standardized lot sizes; initial margin required
6. **Daily mark-to-market** in cash; final settlement (cash or physical) at expiry
7. **Clearing corporation** ensures performance guarantee

---

## 2.3 Functions of Commodities Derivative Market

1. Facilitating **transparent trading**
2. **Recording transactions** – circulating price movements and market news
3. **Ensuring contract execution** on expiry
4. Providing **default protection** (clearing house regulates and records defaults)
5. **Dispute settlement mechanism** through clearing corporation

---

## 2.4 Commodities Suitable for Futures Trading

**91 commodities** officially designated by Central Government meeting these criteria:

1. **Large and balanced demand and supply** to avoid volatility
2. **No individual/group** can significantly influence demand or supply
3. Adequate price **volatility but with limits** on fluctuations
4. **Free from substantial government regulation** on supply, distribution, prices
5. Capable of **standardization and gradation** in quantity/quality
6. **Long shelf-life** – ability to be stored

---

## 2.5 Commodities Derivatives Exchanges in India

1. **Multi Commodity Exchange of India Ltd. (MCX)**
2. **National Commodity & Derivatives Exchange Ltd. (NCDEX)**
3. **National Stock Exchange of India Ltd. (NSE)**
4. **BSE Ltd.**
5. **Indian Commodity Exchange Ltd. (ICEX)**

---

## 2.6 Structure of Commodity Exchanges

Commodities market exists in two forms:

- **Over-the-Counter (OTC) Market**
- **Exchange-Based Market**

---

## 2.7 Forward Market Commission (FMC)

Functions under **Ministry of Consumer Affairs, Food & Public Distribution, Government of India**.

### Functions

1. **Advise Central Government** on recognition/withdrawal of associations
2. **Observe forward markets** and take action under Forward Contracts (Regulation) Act 1952
3. **Collect and publish information** on supply, demand, prices; submit reports to Central Government
4. **Recommend improvements** in forward market organization
5. **Inspect accounts** of recognized associations or members (audit and report to government)

---

## 2.8 Hedging

### Definition

To **hedge** = take a futures position **equal and opposite** to a position held in cash market – to mitigate adverse price moves.

### Key Points

- Eliminates physical market risks
- Guarantees **minimum profit** for each transaction
- Works because futures and cash prices are **highly correlated**

### Example

A coffee producer fears price decline before harvest:

- **Sells coffee futures** to mitigate risk
- If cash price declines → futures price also declines
- Producer **buys back futures** at lower price → generates profit
- Profit applied to revenue from cash market sale

### Benefits

- Mitigates cash flow fluctuations
- Avoids short-term financing arrangements
- Insulates company from price volatility

---

## 2.9 Hedging Using Commodity Futures

Hedging serves as a **lifeline** by reducing risks. Allows investors, producers, and traders to mitigate losses by taking opposite positions.

**Goal:** Lock in future prices for commodities, stocks, currencies, interest rates – enabling planning, budgeting, and resource management with stability.

### Steps to Hedge Using Futures Contract

1. **Identify the Risk** – Assess potential downside (e.g., wheat farmer fears price drop)
2. **Select a Future** – Choose contract matching needs (volume of crop)
3. **Offsetting Position** –
   - Long (buy) futures to protect against price increases
   - Short (sell) futures to protect against price decreases
4. **Monitoring and Adjusting** – Regular review and adjustment as markets evolve

---

## 2.10 Users of Hedging in Futures Market

### 1. Consumers (Buyers)

Companies relying on raw materials (food manufacturers, energy providers) hedge against price increases for budget stability.

### 2. Investors and Traders

- **Institutional investors** use for hedging
- **Individual traders** use for speculation
- Example: Stock portfolio holders enter futures to protect against downturns

### 3. Corporations

Protect profits in **multinational operations**.

### 4. Individuals

Freelancers, students abroad, anyone needing international money transfer.

---

## 2.11 Risks Involved in Hedging

### 1. Basis Risk

Hedge and underlying asset don't move in **perfect inverse correlation** – residual risk from imperfect relationship.

### 2. Counterparty Risk

Other party in futures contract **fails to fulfill obligations** – delivery or payment failure.

### 3. Liquidity Risk

Difficulty exiting hedging position when needed – may not find buyer/seller, resulting in unfavorable prices.

---

## 2.12 Commodity Derivatives & Taxation

### Key Components

#### a) Commodity Transaction Tax (CTT)

Direct tax on **non-agricultural derivatives** (gold, crude oil, copper) to curb excessive speculation.

| Type                    | Rate                           |
| ----------------------- | ------------------------------ |
| **Futures**             | **0.01%** on sell-side         |
| **Options**             | **0.05%** on premium (on sale) |
| **Exercise of Options** | **0.0001%** on settlement      |

**Agricultural commodities are EXEMPT** from CTT.

#### b) Income Tax

Profits from commodity trading classified as **non-speculative business income** – taxed per income tax slabs.

#### c) Deductibility

**CTT paid is deductible** as expense – reduces taxable income.

---

# UNIT 3: ETHICAL ISSUES IN FINANCIAL DERIVATIVES

## 3.1 Ethical Considerations in Derivatives Trading

Derivatives trading offers significant opportunities for **risk management and speculative gains** – but also presents **ethical challenges** that participants must navigate to maintain integrity and transparency of the financial system.

---

## 3.2 Understanding Ethical Issues

### I. Market Manipulation

**Definition:** Actions designed to deceive or defraud market participants by **controlling or artificially affecting the price** of securities or derivatives.

- Undermines market integrity
- Causes significant financial losses to unsuspecting investors

**Example: Spoofing**
A trader at a major Canadian bank places **large orders to create illusion of demand/supply**, then **cancels them before execution** – misleading other traders into decisions based on false signals.

### II. Insider Trading

**Definition:** Trading a public company's stock or other securities by individuals with access to **non-public, material information**.

- **Illegal and unethical** – violates fair and equal access to information

**Example:** A Canadian executive learns of upcoming merger and **buys call options** on company's stock anticipating price increase.

### III. Responsibilities of Market Participants

Traders, brokers, and financial institutions must:

1. **Ensure Transparency** – Provide clear, accurate information to clients and market
2. **Avoid Conflicts of Interest** – Identify and mitigate where personal interests conflict with professional duties
3. **Adhere to Regulations** – Comply with all relevant laws

#### Case Study: RBC's Ethical Trading Practices

**Royal Bank of Canada (RBC)** implements robust compliance programs:

- Regular training on market conduct
- Advanced monitoring systems to detect/prevent unethical activities

### IV. Role of Regulatory Bodies

In Canada, regulators include:

- **Canadian Investment Regulatory Organization (CIRO)**
- **Ontario Securities Commission (OSC)**

#### Regulatory Measures

1. **Surveillance and Monitoring** – Sophisticated technology to detect suspicious patterns
2. **Enforcement Actions** – Fines, suspensions, criminal charges
3. **Promoting Education** – Resources and training for ethical behavior

---

## 3.3 Best Practices for Ethical Derivatives Trading

1. **Implement Robust Compliance Programs** – Comprehensive frameworks to monitor and enforce ethical practices
2. **Continuous Training and Education** – Regular sessions to keep participants informed
3. **Encourage Whistleblowing** – Safe environment for employees to report unethical behavior

---

## 3.4 Common Challenges and Strategies

### 1. Challenge: Complexity of Derivatives

- Difficulty in fully understanding ethical implications
- **Strategy:** Simplify communication and provide clear guidelines

### 2. Challenge: Rapid Technological Advancements

- Fast pace of change outstrips regulatory frameworks
- **Strategy:** Regulators and institutions must continuously update compliance measures

---

# QUICK REVISION SUMMARY

## Options – Core Concepts

- **Right (not obligation)** to buy/sell at strike price by expiration
- **Call** = Right to **buy**; **Put** = Right to **sell**
- **American** = Anytime; **European** = On expiry only
- **Premium** = Cost paid by buyer; non-refundable
- **Last Thursday** of month = expiry in India
- **All Indian options = CASH SETTLED**

## Options Profitability

- **ITM** = Profit if exercised
- **OTM** = Loss if exercised
- **ATM** = Spot = Strike

## Option Pricing Components

- **Intrinsic Value** = |Spot – Strike|
- **Time Value** = Affects premium based on probability of becoming ITM

## Key Strategies (Memorize)

- **Bullish:** Bull Call Spread, Bull Put Spread, Bull Call Ratio Backspread, Synthetic Call
- **Bearish:** Bear Call Spread, Bear Put Spread, Strip, Synthetic Put
- **Volatility:** Long/Short Straddle, Long/Short Strangle
- **Neutral:** Iron Condor, Butterfly Spread, Collar

## Option Valuation Models

- **Binomial Model** – Simplest; up/down movement assumption
- **Black-Scholes Model** – 1973; Fischer Black & Myron Scholes; for **European options only**
- **Monte-Carlo Simulation** – Sophisticated; uses Geometric Brownian Motion

## Options Taxation in India

- **Non-speculative business income**
- **ITR-3** form
- Slab rates 5%–30%
- Losses carried forward 8 years
- Section 44AD presumptive (6% of turnover)

## Commodity Derivatives – Core Points

- Underlying = physical commodity
- Regulated by **SEBI** since **28 September 2015** (previously FMC)
- **91 commodities** designated for derivative trading
- **5 exchanges:** MCX, NCDEX, NSE, BSE, ICEX
- Two market structures: **OTC** and **Exchange-Based**

## Hedging Steps

1. Identify Risk → 2. Select Future → 3. Offsetting Position → 4. Monitor & Adjust

## Hedging Risks

**B-C-L** → Basis Risk, Counterparty Risk, Liquidity Risk

## Commodity Taxation (CTT)

| Item         | Rate    |
| ------------ | ------- |
| Futures sell | 0.01%   |
| Options sell | 0.05%   |
| Exercise     | 0.0001% |
| Agricultural | EXEMPT  |

## Ethical Issues

- **Market Manipulation** (e.g., spoofing)
- **Insider Trading** (using non-public info)
- **Responsibilities:** Transparency, Avoid Conflict, Adhere to Regulations

## Canadian Regulators

- **CIRO** – Canadian Investment Regulatory Organization
- **OSC** – Ontario Securities Commission

## Best Practices

1. Robust compliance programs
2. Continuous training and education
3. Encourage whistleblowing

---

# IMPORTANT MCQ POINTERS

## Options

1. **Option** = Right but not obligation
2. **Call** = Right to **buy**
3. **Put** = Right to **sell**
4. **American option** = Exercised **any time** before expiry
5. **European option** = Exercised **only on expiry**
6. **Expiry day in India** = **Last Thursday** of month
7. **All Indian options settled by** = **Cash**
8. **Long Call** = Buying call; **Short Call** = Selling call
9. **ITM** = In-the-money (profit if exercised)
10. **OTM** = Out-of-the-money (loss if exercised)
11. **ATM** = Spot price = Strike price
12. **Profit Condition for Call:** Spot – Strike > Premium
13. **Tata Motors lot size example** = 1,425 contracts
14. **Intrinsic Value** = Difference between strike and market price
15. **Time Value** = Affects premium based on becoming ITM
16. **Black-Scholes Model** = **1973**, by Fischer Black & Myron Scholes
17. **Black-Scholes is for** = **European options on stocks**
18. **N(d₁)** = Risk-adjusted probability of receiving stock at expiration
19. **N(d₂)** = Risk-adjusted probability option will be exercised
20. **σ (sigma)** = Volatility (trickiest input)
21. **Iron Condor** = Combines bear call spread + bull put spread
22. **Long Straddle** = Buy call + Buy put (same strike & expiry)
23. **Long Strangle** = Buy call + Buy put (different strikes)
24. **Collar Strategy** = Long stock + Long put + Short call
25. **Naked Call** = Sell call without owning underlying
26. **F&O income classified as** = Non-speculative business income
27. **F&O ITR Form** = **ITR-3**
28. **F&O loss carry forward** = **8 years**
29. **Tax audit threshold** = ₹10 crore (95% digital) or profit < 6% (₹2-10 crore turnover)
30. **Presumptive tax under Section 44AD** = 6% of turnover

## Commodity Derivatives

31. **Commodity derivatives regulated by SEBI** since **28 September 2015**
32. **Previous regulator** = **Forward Markets Commission (FMC)**
33. **Number of designated commodities** = **91**
34. **Indian commodity exchanges** = **5** (MCX, NCDEX, NSE, BSE, ICEX)
35. **Largest commodity exchange in India** = **MCX**
36. **FMC functioned under** = Ministry of Consumer Affairs, Food & Public Distribution
37. **FMC governed by** = Forward Contracts (Regulation) Act, **1952**
38. **Hedging means** = Equal and opposite position in futures
39. **Two markets for commodities** = OTC and Exchange-Based
40. **CTT on futures (sell-side)** = **0.01%**
41. **CTT on options (sell-side)** = **0.05%**
42. **CTT on exercise of options** = **0.0001%**
43. **Agricultural commodities** = **EXEMPT** from CTT
44. **Commodity profits taxed as** = Non-speculative business income
45. **CTT is** = Deductible expense

## Hedging Risks (Memorize)

46. **Basis Risk** = Imperfect inverse correlation
47. **Counterparty Risk** = Other party fails to deliver/pay
48. **Liquidity Risk** = Difficulty exiting position

## Ethical Issues

49. **Spoofing** = Placing large orders then canceling to mislead
50. **Insider Trading** = Using non-public material information
51. **CIRO** = Canadian Investment Regulatory Organization
52. **OSC** = Ontario Securities Commission
53. **RBC** = Royal Bank of Canada (case study for ethical practices)
54. **Three responsibilities of market participants** = Transparency, Avoid Conflicts, Adhere to Regulations
55. **Three regulatory measures** = Surveillance, Enforcement, Education
56. **Three best practices** = Compliance Programs, Training, Whistleblowing

---

**END OF NOTES** – Best of luck for your examination!
