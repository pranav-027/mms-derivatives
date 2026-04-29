# STUDY NOTES: FORWARDS CONTRACTS & INDEX FUTURES

## Course: Managerial Studies | Exam Format: Theory + MCQs

---

# UNIT 1: FORWARDS CONTRACTS

## 1.1 Meaning of Forward Contract

A **forward contract** (often called a "forward") is a **contractual agreement** between two parties to **buy or sell an asset at a specific price on a specified date in the future**.

- Since the contract refers to an underlying asset that will be delivered on a specified date, it is classified as a **type of derivative**.
- Forward contracts are used to **lock in a specific price** to avoid price volatility.

### Positions in a Forward Contract

| Position           | Action                 | Benefits When                           |
| ------------------ | ---------------------- | --------------------------------------- |
| **Long Position**  | Buyer of the contract  | Price of underlying asset **increases** |
| **Short Position** | Seller of the contract | Price of underlying asset **decreases** |

---

## 1.2 Valuation of Forwards

### What is Forward Price?

**Forward Price** = The pre-determined and agreed upon price of an underlying asset in a forward contract. Also known as the **Forward Rate**.

Three essentials of pricing:

1. **Price** to be traded
2. **Date** of trading
3. **Quantity** to be traded

### Key Concepts

- The contract is valued at **0 at commencement** (since no market changes have occurred yet).
- A forward contract's value can become **positive or negative** based on price fluctuations of the underlying asset.
- Forward price accounts for: **opportunity costs, interest (or foregone interest), carrying costs**, and the **current spot price**.
- **When price increases:** Buyer gains, Seller loses
- **When price decreases:** Seller gains, Buyer loses

---

## 1.3 Forward Price Formula

### Basic Formula (Zero Dividends)

$$F = S_0 \times e^{rT}$$

Where:

- **F** = Contract's forward price
- **S₀** = Underlying asset's current spot price (price prevailing on transaction date)
- **e** = Mathematical irrational constant ≈ **2.7183**
- **r** = Risk-free rate (beta rate) applicable to life of contract
- **T** = Delivery date (in years or months)

### Formula with Carrying Costs

$$F = S_0 \times e^{(r+q)T}$$

Where **q** = Carrying costs

### Formula with Dividends

$$F = (S_0 - D) \times e^{rT}$$

Where **D** = Sum of present values of each dividend

---

## 1.4 Worked Example

**Question:** Josh wants to enter a forward contract for an investment asset trading at $1,000. Risk-free rate = 4%. Calculate forward price.

**Solution:**
$$F = \$1,000 \times e^{(0.04 \times 1)} = \$1,040.81$$

---

## 1.5 Theories Supporting the Forward Price Formula

The forward price formula addresses uncertainties in:

- What price the **seller should accept** to maximize returns
- What price the **buyer should pay** to maximize returns

Both parties need a **fair price** since neither wants to lose money.

### Economic Variations

$$\text{Cost of Capital} = (\text{Fair Price} + \text{Future Value of Dividends}) - \text{Spot Price}$$

$$\text{Forward Price} = \text{Spot Price} - \text{Cost of Carrying}$$

The **risk-free force of interest** is used to determine future value of dividends, assuming risk-free reinvestment.

---

## 1.6 Key Points (No-Arbitrage Approach)

The **arbitrageur** follows two fundamental rules:

1. **Do not use your own money**
2. **Do not take any price risk**

### Law of One Price

If two investments have the **same future cash flows**, they should have the **same current price**.

### Key Assumptions

1. Replicating and offsetting instruments are identifiable and investable
2. Market frictions/changes are nil
3. Short selling is allowed with full use of proceeds
4. Borrowing and lending available at known risk-free rate

### Pricing vs. Valuation

- **Pricing** → Determining the appropriate fixed price/rate (initial value = 0)
- **Valuation** → Determining the contract's current value in currency units

### Important Insights

- Futures contract pricing can essentially be treated **same as forward contract pricing**
- Value depends on: price of underlying, financing costs, carrying costs/benefits
- For equities/fixed-income: forward price set so initial value = 0
- **Forward Rate Agreement (FRA)** = Forward contract on interest rates
- Swaps are priced/valued using **replicating or offsetting portfolios** (typically bonds)

---

## 1.7 Alternate Example (Settlement at Maturity)

**Question:** Ali Muhammad owns 6,000 shares of Unilever Ltd (spot price $134). He agrees to sell 2,000 shares to a financial intermediary at $178 in 9 months. Spot price at maturity = $197.

**Formula for Long Position Value at Maturity:**
$$V_T(T) = S_T - F_0(T)$$

**Solution (Financial Intermediary – Long Position):**
$$V_T(T) = \$197 - \$178 = \$19 \text{ per share (Profit)}$$

Muhammad (short position) loses $19 per share.

---

## 1.8 Benefits of Forward Markets

1. **Complete Hedge** – Avoids uncertainties; parties certain of payment rates (e.g., exporters locking exchange rates)
2. **Customization** – Parties choose quantity, time, and price as per requirements
3. **Matching of Exposure** – Parties match exposure to desired time horizon (e.g., 2-month vs. standard 3-month)
4. **Over-the-Counter Products** – Trade beyond stock exchanges; preferred by hedge funds and large institutional investors for flexibility

---

## 1.9 Limitations of Forward Markets

1. **Counterparty Risk** – OTC nature means exposure if other party defaults
2. **Lack of Liquidity** – Not exchange-traded, harder to find counterparty
3. **Limited Transparency** – OTC nature means pricing not readily available

---

## 1.10 Forward vs. Futures Contracts

| Aspect                | Futures Contract                                                          | Forward Contract                                   |
| --------------------- | ------------------------------------------------------------------------- | -------------------------------------------------- |
| **Definition**        | Standardized contract on exchange (specifies quantity, quality, delivery) | Customized contract negotiated between two parties |
| **Trading Venue**     | Organized exchanges (e.g., CME)                                           | Over-the-counter (OTC) or privately                |
| **Contract Size**     | Fixed and standardized                                                    | Customizable                                       |
| **Counterparty Risk** | Guaranteed by clearing house – **less risk**                              | Relies on creditworthiness – **more risk**         |

---

# UNIT 2: FUTURES CONTRACTS

## 2.1 Meaning of Futures Contracts

**Futures** are financial derivatives that bring parties together to trade an item at a **fixed price and date in the future** – regardless of prevailing market rates at expiration.

### Underlying Assets Include:

- **Physical commodities** – Coal, gold, silver
- **Financial instruments** – Shares, bonds, debentures
- **Assets with no physical existence** – Cryptocurrency (traded in crypto markets, not stock exchanges)

### Key Difference from Forwards

- Futures are **standardized**
- Forwards are **customizable** and traded **OTC**
- Futures terms remain same regardless of counterparty

---

## 2.2 Terms Used in a Futures Contract

| Term                               | Meaning                                                                                                                      |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **Underlying Asset**               | The commodity/index/instrument on which contract value is based (e.g., NIFTY 50, SENSEX 100, equity shares, bonds, currency) |
| **Lot Size / Contract Size**       | Standardized quantity of underlying asset traded in one contract                                                             |
| **Expiration / Expiry Date**       | Date by which contract must be settled                                                                                       |
| **Margin (Initial & Maintenance)** | Initial deposit (performance bond) for opening position; minimum to be maintained                                            |
| **Mark-to-Market (MTM)**           | Daily settlement of profits/losses based on closing price                                                                    |
| **Tick Size**                      | Minimum allowable price fluctuation                                                                                          |
| **Open Interest**                  | Total active, non-settled contracts                                                                                          |
| **Settlement Price**               | Official price at end of trading session for MTM                                                                             |
| **Leverage**                       | Ability to control large notional value with small capital                                                                   |
| **Long vs. Short**                 | Long = buyer expecting price rise; Short = seller expecting price fall                                                       |
| **Off-setting**                    | Closing position before expiration by taking opposite action                                                                 |

---

## 2.3 Types of Futures Markets

### a) Financial Futures

Includes **index contracts** (exposure to market indices) and **interest rate (debt) contracts** (exposure to debt instrument's interest rates).

### b) Currency Futures

Allow betting on exchange rates of real/virtual currencies.
**Examples:** Dollar futures, Euro futures, Yen futures

### c) Energy Futures

Access to prices of energy items used by businesses, governments, and individuals.
**Examples:** Green energy, solar energy, wind energy futures

### d) Metal Futures

Bet on metals used in manufacturing/construction.
**Examples:** Gold futures, Silver futures

### e) Livestock Futures

Bet on prices of live animals used in meat production/processing.

### f) Grain Futures

Cover raw grain materials for animal feed, ethanol, corn syrup, soybeans.
**Examples:** Soybean, Corn syrup, Wheat futures

### g) Food and Fiber Futures

Exposure to agricultural products (also known as **Softs**) – cultivated rather than mined; includes dairy products.

---

## 2.4 Options vs. Futures

| Basis                      | Options                                    | Futures                             |
| -------------------------- | ------------------------------------------ | ----------------------------------- |
| **Contractual Obligation** | Right (not obligation) to buy/sell         | Binding obligation to buy/sell      |
| **Risk Exposure**          | Limited to premium paid                    | Unlimited risk                      |
| **Initial Capital**        | Only premium payment                       | Margin deposits required            |
| **Potential Returns**      | Substantial returns with low capital       | Lower outsized returns              |
| **Leverage**               | Controls large position with small capital | Margin-based leverage               |
| **Flexibility**            | Can choose whether/when to exercise        | Must complete on expiration         |
| **Primary Use**            | Mainly hedging                             | Speculation on price changes        |
| **Assignment**             | Seller may be assigned                     | Both parties automatically assigned |

---

## 2.5 Futures Pay-off

The payoff = difference between **futures price at initiation** and **spot price at expiration**.

### For Long Position (Buyer)

$$\text{Payoff} = \text{Spot Price at Expiration} - \text{Futures Price}$$

- **Profit:** Spot > Futures
- **Loss:** Spot < Futures

### For Short Position (Seller)

$$\text{Payoff} = \text{Futures Price} - \text{Spot Price at Expiration}$$

- **Profit:** Spot < Futures
- **Loss:** Spot > Futures

### Worked Example

Investor buys oil futures at $70/barrel. At expiration, spot = $75.

- **Long Payoff:** $75 – $70 = **$5 profit per barrel**
- **Short Payoff (counterparty):** $70 – $75 = **–$5 loss per barrel**

---

## 2.6 Futures Pricing

### Basic Formula

$$\text{Futures Price} = \text{Spot Price} \times (1 + r_f) - d$$

Where:

- **r_f** = Risk-free rate
- **d** = Dividend

### Time-Adjusted Formula

$$\text{Future Price} = \text{Spot Price} \times [1 + r_f(X/365) - d]$$

Where **X** = Number of days to expiry

### Worked Example

- Spot price = ₹2,000
- Risk-free rate = 5% (annualized)
- Dividend = ₹500
- Time to expiry = 7 days

**Step 1:** Time-adjusted r_f = 5 × (7/365) = 0.09
**Step 2:** Futures price = 2,000 × (1 + 0.09) – 500 = **₹1,680**

---

## 2.7 Concepts in Futures Pricing

### a) Buying and Selling

- **Long position** = Buyer
- **Short position** = Seller

### b) Margin

- Money deposited with stockbrokers at trade beginning
- Acts as **assurance** of contract honor at expiry
- If amount falls below maintenance level, parties receive **margin call**

### c) Mark-to-Market

- Daily settlement of futures prices
- Done after closing of trading hours
- Clearinghouses pay price differences daily
- P&L account is **credited/debited** with differential amount on the same day

---

# UNIT 3: INDEX FUTURES

## 3.1 Meaning of Index Futures

**Index Futures** are contracts to buy or sell a **specific index** for an exact price on a particular date – essentially betting on the **movement of a stock market index**.

- Also called **equity index futures** or just **index futures**
- Underlying asset = stock index
- Trader is bound to provide cash value on expiry unless contract is **unwound (offset)** before expiration

### Key Use

**Futures Arbitrage** – Difference in prices in two different markets used by professional traders to profit off slight market movements.

### Example (Arbitrage)

Infosys: NSE = ₹1,366.30; BSE = ₹1,367.50

- Difference = ₹3.00
- For 1,00,000 shares: Profit = 1,00,000 × 3.00 = **₹3,00,000**

---

## 3.2 How Stock Index Futures Work

- Agreements allowing settlement of cash value based on a specific index later
- Participants speculate on **future price movements** of basket of assets
- At maturity, trader fulfills cash value commitment unless cancelled
- **Buyer settles dues in cash; seller ensures delivery of shares**
- Used for **directional speculation** on benchmarks (S&P 500, BSE Sensex, Nifty 50)

---

## 3.3 Calculation of Index Futures

### Key Components

1. **Spot Price** – Current market value of underlying index
2. **Risk-Free Rate** – Adjusted for days to expiry (x/365)
3. **Dividend Yield (d)** – Reduces holding cost
4. **Lot Size / Multiplier** – Total contract value = Futures price × Multiplier

### Example Calculation

- Nifty spot = 15,000; Lot size = 75
- Contract value = 15,000 × 75 = **₹11,25,000**

Actual market price may differ due to **demand, transaction costs, and interest expectations**.

---

## 3.4 Worked Example

**Question:** On 16 May 2012, an investor enters a short position of $1,000 worth 3-month S&P 500 futures with settlement price $1,410. On 16 August 2012, S&P value = $1,415.84. Calculate profit/loss.

**Solution:**

- Investor commits: $1,000 × $1,415.84
- In return for: $1,000 × $1,410
- **Loss = $5,840**

---

## 3.5 Uses of Stock Index Futures

### a) Speculation

- Bullish trader → **Buys** index futures
- Bearish trader → **Shorts** index futures
- High volume of long positions = strong bullish sentiment

### b) Hedging

- Portfolio similar to index → buy/sell index futures to **offset losses**
- Usually not fully correlated → not a perfect hedge

### c) Spread / Relative Value Trading

- Taking long and short positions on index futures
- Profit from **widening/narrowing of spread** rather than absolute movement

---

## 3.6 Types of Indices in India

| Index                 | Description                                                                          |
| --------------------- | ------------------------------------------------------------------------------------ |
| **Nifty 50**          | 50 largest companies on NSE – overall market snapshot                                |
| **Nifty IT**          | 25 largest IT companies on NSE (TCS, Infosys, Wipro, Dixon)                          |
| **Nifty Bank**        | 20 largest banks on NSE (HDFC, KMB, ICICI, Axis, SBI, BOB)                           |
| **S&P BSE Bankex**    | Top banking stocks – >90% of banking sector market cap                               |
| **S&P BSE Sensex 50** | India's oldest index – 30 largest companies on BSE (HUL, RIL, TMCV, IHL, Adani Ent.) |
| **Bharat 22 Index**   | 22 largest companies on BSE – lower margin requirements                              |

### Major Indices in India

- **Nifty 50, Sensex, Nifty Bank** = Three major indices
- Total of approximately **83 indices**

### Most Popular Global Indices

- S&P 500
- Dow Jones Industrial Average
- FTSE 100
- NASDAQ 100
- DAX

### Sectoral Indices

- Nifty Auto, Nifty Chemicals, Nifty Financial Services (Ex Bank), Nifty Oil and Gas, Nifty 500 Healthcare, Nifty Mid-Small IT & Telecom, Nifty Metal, Nifty Commodities, Nifty Infrastructure, Nifty100 Enhanced ESG, Nifty EV & New Age Automotive, Nifty High Beta 50

---

## 3.7 Features of Stock Index Futures in India

1. **Underlying Asset** – Stock market index (Nifty 50, Sensex); index movement, not individual stock
2. **Cash Settlement** – Indices not deliverable; settled in cash based on closing value at expiry
3. **Standardized Contracts** – Uniform lot size, contract value, expiry date (NSE & BSE)
4. **Leverage** – Pay only margin; amplifies gains AND losses
5. **Hedging and Speculation** – For risk mitigation or directional bets
6. **Expiry Cycle** – Monthly contracts; **last Thursday** of month is settlement; weekly expiry available for some
7. **Regulation** – Regulated by **SEBI** for transparency and investor protection

---

## 3.8 Importance of Stock Index Futures

1. **Effective when cash for large stock purchases is limited**
2. Allows **less capital, more potential earnings** through leverage
3. **Speculation tool** for directional trends (bullish/bearish)
4. **Hedging tool** to mitigate losses from falling stock prices
5. Futures gain value when stocks fall – **counterbalances losses**

---

## 3.9 How to Trade Stock Index Futures

1. **Choose index** to trade (e.g., S&P 500)
2. **Determine price movement** required for profit
3. **Decide risk per trade** (lot size; usually 100+ lots)
4. **Decide trading frequency** (daily, weekly)
5. **Contact broker** to execute

Advantages: Avoids unnecessary risk, requires less cash.

---

## 3.10 Who Trades Index Futures

| Trader Type                 | Purpose                                                                  |
| --------------------------- | ------------------------------------------------------------------------ |
| **Hedgers**                 | Portfolio managers protecting against market losses                      |
| **Speculators**             | Profit by predicting index direction                                     |
| **Market Makers**           | Provide liquidity; profit from bid-ask spread                            |
| **Institutional Investors** | Pension funds, hedge funds, banks, LIC, AMCs – manage risk and diversify |

---

## 3.11 Advantages of Index Futures

1. **Hedging** – Protects portfolios from market losses
2. **Leverage** – Margin-based; saves capital
3. **Liquidity** – Easy to buy/sell due to high volumes
4. **Price Discovery** – Reflects market expectations
5. **Speculation** – Profit from rising/falling markets
6. **Standardization** – Pre-defined lot sizes and expiry dates ensure transparency

---

## 3.12 Disadvantages of Index Futures

1. **High Risk** – Leverage amplifies losses; expectations may not materialize
2. **Volatility** – Rapid price changes from environmental, geopolitical, industrial factors
3. **Complexity** – Requires understanding of derivatives or expert advice
4. **Cost** – Margin maintenance costs
5. **Standardization** – Predefined sizes/dates can be limiting
6. **Time-bound** – Losses possible if timing is wrong; expiry dates drive market direction

---

# QUICK REVISION SUMMARY

## Forward Contracts – Core Points

- **Definition:** Customized OTC contract to buy/sell asset at agreed price on future date
- **Long Position** = Buyer (gains when price rises)
- **Short Position** = Seller (gains when price falls)
- **Initial Value** = 0; can become positive/negative later
- **Forward Price Formula:** F = S₀ × e^(rT)
- **With Carrying Costs:** F = S₀ × e^((r+q)T)
- **With Dividends:** F = (S₀ – D) × e^(rT)
- **e ≈ 2.7183**

## Forward Contracts – Pros & Cons

- **Pros:** Complete hedge, customization, exposure matching, OTC flexibility
- **Cons:** Counterparty risk, lack of liquidity, limited transparency

## Futures Contracts – Core Points

- **Standardized** exchange-traded contracts
- Categorized as: Financial, Currency, Energy, Metal, Livestock, Grain, Food/Fiber Futures
- **Pricing Formula:** Futures Price = Spot × (1 + r_f) – d
- **Time-Adjusted:** Spot × [1 + r_f(X/365) – d]
- **Mark-to-Market** done daily after market close
- **Margin Call** triggered when balance drops below maintenance level

## Futures Pay-off

- Long Payoff = Spot at expiry – Futures Price
- Short Payoff = Futures Price – Spot at expiry

## Index Futures – Core Points

- **Underlying:** Stock index (Nifty 50, Sensex, S&P 500, etc.)
- **Cash Settled** (no physical delivery of indices)
- **Contract Value** = Futures Price × Lot Size
- **Last Thursday** = Monthly settlement day in India
- **SEBI** = Regulatory authority for index futures in India
- **Major Indian Indices:** Nifty 50, Sensex, Nifty Bank
- **Approximately 83 indices** in India

## Forward vs. Futures

| Forward                | Futures              |
| ---------------------- | -------------------- |
| OTC                    | Exchange-traded      |
| Customized             | Standardized         |
| High counterparty risk | Low (clearing house) |
| Single date settlement | Daily MTM            |

## Options vs. Futures

| Options                | Futures             |
| ---------------------- | ------------------- |
| Right (not obligation) | Binding obligation  |
| Risk = premium         | Unlimited risk      |
| Premium-based          | Margin-based        |
| Hedging primary        | Speculation primary |

---

# IMPORTANT MCQ POINTERS

1. **Forward contract** = OTC, customized, single delivery date
2. **Buyer of forward** takes **long position**; benefits when price **rises**
3. **Seller of forward** takes **short position**; benefits when price **falls**
4. **Initial value of forward contract** = **Zero**
5. **Forward Price Formula (no dividend):** F = S₀ × e^(rT)
6. **Value of e** ≈ **2.7183**
7. **Carrying costs in formula:** F = S₀ × e^((r+q)T)
8. **With dividends:** F = (S₀ – D) × e^(rT)
9. **Risk-free rate** is also called **beta rate**
10. **No-arbitrage approach** is built on **Law of One Price**
11. **Arbitrageur's two rules:** Don't use own money; Don't take price risk
12. **FRA** = Forward Rate Agreement (forward contract on **interest rates**)
13. **Counterparty risk** is **higher in forwards**, lower in futures (due to clearing house)
14. **Futures are standardized; forwards are customized**
15. **Futures Pricing Formula:** Spot × (1 + r_f) – d
16. **Time-adjusted:** Spot × [1 + r_f(X/365) – d]
17. **Mark-to-Market** = Daily settlement (only in futures)
18. **Margin Call** triggered when balance falls below **maintenance margin**
19. **Long Payoff** = Spot – Futures Price
20. **Short Payoff** = Futures Price – Spot
21. **Cryptocurrency** trades in **crypto market**, not stock exchange
22. **Index Futures** are settled in **cash** (no physical delivery)
23. **Last Thursday** of month = monthly settlement day in India
24. **SEBI** regulates index futures trading in India
25. **Nifty 50** = 50 largest companies on NSE
26. **Nifty Bank** = 20 largest banks on NSE
27. **S&P BSE Sensex 50** = India's **oldest** index – 30 companies on BSE
28. **Bharat 22 Index** = 22 largest companies on BSE
29. **Total indices** in India ≈ **83**
30. **Softs** = Cultivated agricultural products (food/fiber futures)
31. **CME** = Chicago Mercantile Exchange (major futures venue)
32. **Open Interest** = Total active, non-settled contracts
33. **Tick Size** = Minimum price fluctuation
34. **Off-setting** = Closing position before expiry by opposite action
35. **Futures Arbitrage** = Profit from price differences across markets

---

**END OF NOTES** – Best of luck for your examination!
