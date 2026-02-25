# Commodity Models — Complete Course, Exam Corrections & Synthesis

## Energy / Metals / Agriculture — M2 Quantitative Finance

---

# TABLE OF CONTENTS

- [PART 1 — COURSE STRUCTURING](#part-1--course-structuring)
  - [1.1 Architecture of Commodity Markets](#11-architecture-of-commodity-markets)
  - [1.2 Central Modelling Frameworks](#12-central-modelling-frameworks)
  - [1.3 Key Definitions, Propositions, and Formulas](#13-key-definitions-propositions-and-formulas)
  - [1.4 Mathematical Toolbox](#14-mathematical-toolbox)
  - [1.5 Economic Intuition Behind Each Model](#15-economic-intuition-behind-each-model)
  - [1.6 Deep Ideas](#16-deep-ideas)
- [PART 2 — CORRECTION OF THE THREE EXAMS](#part-2--correction-of-the-three-exams)
  - [Exam 2023](#exam-2023-marchés-des-énergies)
  - [Exam 2024](#exam-2024-marchés-des-énergies)
  - [Exam 2025](#exam-2025-marchés-des-énergies)
- [PART 3 — WHAT YOU MUST KNOW MASTER SHEET](#part-3--what-you-must-know-master-sheet)
- [PART 4 — TOOL RECALL TABLE](#part-4--tool-recall-table)

---

# PART 1 — COURSE STRUCTURING

## 1.1 Architecture of Commodity Markets

### 1.1.1 Why Commodities Are Fundamentally Different from Equities

Commodity markets differ from equity markets in several structurally fundamental ways:

1. **Physical good, not a claim on cash flows.** A commodity is a tangible, consumable, transformable, and sometimes perishable good. It is *not* a financial claim on future dividends. This changes the entire pricing framework.

2. **Storage is costly and constrained.** Holding a physical commodity requires storage infrastructure (tanks, underground reservoirs, warehouses), incurs costs (rent, insurance, degradation), and is subject to physical capacity limits. This is radically different from holding shares in a brokerage account at near-zero cost.

3. **Convenience yield exists.** Physical holders of a commodity derive a non-monetary benefit from holding inventory — the ability to meet unexpected demand, avoid supply disruptions, or maintain production continuity. This "convenience yield" has no equivalent in equity markets and fundamentally alters the forward pricing relationship.

4. **Mean-reversion is economically natural.** When oil prices rise, producers increase output and consumers reduce demand; when prices fall, the reverse occurs. This supply-demand feedback creates natural mean-reversion, unlike equities which follow (approximately) random walks.

5. **Forward curves embed real economic information.** The shape of the commodity forward curve (contango, backwardation) directly reflects inventory levels, storage capacity, seasonal demand patterns, and market expectations about supply/demand fundamentals. The equity forward curve is trivially determined by interest rates and dividends.

6. **Seasonality.** Many commodities (natural gas, electricity, agricultural products) exhibit strong seasonal patterns in both price levels and volatility, driven by weather, harvesting cycles, and consumption patterns.

7. **Non-storability (electricity).** Electricity cannot be economically stored at scale, creating unique price dynamics (spikes, negative prices, extreme volatility) that have no parallel in other markets.

8. **Delivery and location matter.** Unlike equities, commodity prices depend on *where* and *when* the physical good is delivered, creating locational spreads and temporal spreads.

### 1.1.2 The Physical Supply Chain

The course covers the following commodity chains:

**Oil and Petroleum Products:**
- Exploration & Production → Transport (pipelines, tankers) → Refining → Distribution
- Three major benchmarks: Brent (Europe/ICE), WTI (US/NYMEX), Dubai Crude (Asia/Singapore)
- Classified by density (API gravity) and sulfur content (sweet vs. sour)
- Refined products: gasoline, naphtha, diesel/gasoil, jet/kerosene, fuel oil

**Natural Gas:**
- Exploration & Production → Transport (pipelines, LNG tankers) → Storage (underground) → Distribution
- Three regional markets historically: North America (Henry Hub), Europe (TTF, NBP), Asia (JKM)
- LNG is converging these markets through arbitrage
- Strong seasonality due to heating demand
- Storage is critical for seasonal balancing (inject in summer, withdraw in winter)

**Coal:**
- Thermal coal (power generation) vs. coking coal (steel production)
- Most abundant fossil fuel reserves (~165 years at current consumption)
- Key producers: China, India, Indonesia, Australia, US
- Under pressure from environmental regulations (CO₂ emissions)

**Electricity:**
- Produced from multiple sources: nuclear, fossil, hydro, wind, solar
- *Non-storable* at scale (fundamental difference from other commodities)
- Mix varies by country: France (nuclear dominant), Germany (coal + renewables), Nordics (hydro)
- Strong daily and seasonal patterns
- Spot market organized through day-ahead and intraday auctions (EPEX)
- Merit order determines marginal price

### 1.1.3 Market Structure

**Forward and Futures Markets:**
- Forward contract: bilateral agreement to buy/sell at a fixed price for future delivery
- Future contract: same but on an organized exchange with clearinghouse (margin calls)
- Forward curve: the set of all forward prices F(0,T) for all maturities T
- **Contango**: F(0,T) increasing in T (far-dated forwards more expensive)
- **Backwardation**: F(0,T) decreasing in T (near-dated forwards more expensive)

**Swap Contracts:**
- A swap is a series of forwards with a single fixed price
- Swap price determined by present-value equivalence with the forward strip
- Can be physical (physical delivery) or financial (cash settlement)

**Spot Markets:**
- Spot ≈ shortest-maturity forward (month-ahead for oil, day-ahead for electricity/gas)
- For electricity: spot market is physically distinct from forward market (day-ahead auction)

**Options and Derivatives:**
- European/American calls and puts on commodity prices
- Spread options (locational, temporal, cross-commodity)
- Swing options (multiple exercise, volume constraints)
- Asian options (average price)

### 1.1.4 Risk Typology

| Risk Type | Description | Hedgeable? |
|-----------|-------------|------------|
| **Price risk** | Uncertain evolution of market prices, volatilities, correlations | Yes (forwards, swaps, options) |
| **Volume risk** | Uncertain demand (weather, outages), production variability | Partially (weather derivatives) |
| **Structural risk** | Regulatory, geopolitical, technology shifts | No (diversification only) |

---

## 1.2 Central Modelling Frameworks

### Model Taxonomy

We organize the models into a clear hierarchy:

```
COMMODITY PRICE MODELS
│
├── FORWARD CURVE MODELS (model F(t,T) directly)
│   ├── Clewlow-Strickland (one-factor exponential volatility)
│   └── Multi-factor HJM-type models
│
├── SPOT MODELS (model S_t, derive F(t,T))
│   ├── One-factor models
│   │   ├── Geometric Brownian Motion (GBM) — baseline
│   │   ├── Mean-reverting log-normal (exponential OU)
│   │   └── Mean-reverting arithmetic (OU process)
│   └── Two-factor models
│       ├── Gibson-Schwartz (spot + convenience yield)
│       └── Schwartz-Smith (short-term + long-term factors)
│
├── STORAGE & EQUILIBRIUM MODELS
│   ├── Kaldor-Working-Brennan storage theory
│   ├── No-arbitrage storage bounds
│   └── Inventory-based models
│
└── DERIVATIVE PRICING MODELS
    ├── Black-Scholes for commodity options
    ├── Margrabe for exchange/spread options
    ├── Bachelier for spread options (normal model)
    ├── Swing option pricing (dynamic programming)
    └── Real option models (power plants, storage)
```

### A. The Clewlow-Strickland Forward Model

**This is the central model of the course.** It models forward prices directly under the risk-neutral measure Q:

$$\frac{dF_{t,T}}{F_{t,T}} = \sigma e^{-\theta(T-t)} dW_t, \quad t \leq T$$

where:
- \( F_{t,T} \) = forward price at time \( t \) for delivery at \( T \)
- \( \sigma > 0 \) = volatility parameter
- \( \theta \geq 0 \) = mean-reversion speed
- \( W_t \) = standard Brownian motion under Q

**Key properties:**
1. \( F_{t,T} \) is a **martingale under Q** (no drift term) — this is a consequence of no-arbitrage
2. The volatility of the forward decays exponentially with time-to-maturity \( (T-t) \)
3. This captures the **Samuelson effect**: near-maturity forwards are more volatile than far-dated ones
4. Single factor: all forwards are driven by the same Brownian motion (perfectly correlated)

### B. The Derived Spot Model (Exponential OU / Mean-Reverting Log-Normal)

Defining \( S_t = F_{t,t} \), one can show (see Exam 2024, Q2) that:

$$\frac{dS_t}{S_t} = \theta(\mu(t) - \ln S_t)\, dt + \sigma\, dW_t$$

where:

$$\mu(t) = \ln F_{0,t} + \frac{1}{\theta}\frac{d}{dt}[\ln F_{0,t}] + \frac{\sigma^2}{4\theta}(1 - e^{-2\theta t})$$

**This is a mean-reverting process in log-prices** with:
- Speed of mean-reversion: \( \theta \)
- Time-varying equilibrium level: \( \mu(t) \), determined by the initial forward curve
- Constant instantaneous volatility: \( \sigma \)

### C. The Ornstein-Uhlenbeck (OU) Process

The hidden state variable \( X_t = \sigma \int_0^t e^{-\theta(t-s)} dW_s \) satisfies:

$$dX_t = -\theta X_t\, dt + \sigma\, dW_t$$

**Properties of the OU process:**
- Mean-reverting to zero with speed \( \theta \)
- \( \mathbb{E}[X_t] = X_0 e^{-\theta t} \)
- \( \mathrm{Var}(X_t) = \frac{\sigma^2}{2\theta}(1 - e^{-2\theta t}) \) (starting from \( X_0 = 0 \))
- Stationary distribution: \( X_\infty \sim \mathcal{N}\left(0, \frac{\sigma^2}{2\theta}\right) \)
- Gaussian process: all finite-dimensional distributions are Gaussian
- **Auto-covariance**: \( \mathrm{Cov}(X_t, X_s) = \frac{\sigma^2}{2\theta} e^{-\theta|t-s|}(1 - e^{-2\theta \min(t,s)}) \)

### D. Margrabe Formula (Exchange Options)

For two log-normal assets \( A_1, A_2 \) with \( A_i(T) = A_i(0) e^{-\frac{1}{2}\sigma_i^2 T + \sigma_i W_i(T)} \):

$$\mathbb{E}^Q[(A_1(T) - A_2(T))^+] = A_1(0)\,\Phi(d_1) - A_2(0)\,\Phi(d_2)$$

where:

$$d_1 = \frac{\ln(A_1(0)/A_2(0)) + \frac{1}{2}\nu^2}{\nu}, \quad d_2 = d_1 - \nu$$

$$\nu^2 = \sigma_1^2 + \sigma_2^2 - 2\rho\sigma_1\sigma_2$$

and \( \rho = \mathrm{Corr}(W_1, W_2) \), \( \Phi \) = standard normal CDF.

### E. Bachelier (Normal) Model for Spread Options

For a spread \( S_t = \alpha_2 S_t^2 - \alpha_1 S_t^1 \) following arithmetic Brownian motion under Q:

$$dS_t = \sigma\, dW_t$$

where \( \sigma = \sqrt{\alpha_1^2 \sigma_1^2 + \alpha_2^2 \sigma_2^2 - 2\alpha_1\alpha_2 \rho\sigma_1\sigma_2} \), then:

$$\mathbb{E}^Q[(S_T - K)^+] = (S_0 - K)\,\Phi(d) + \sigma\sqrt{T}\,\varphi(d)$$

where \( d = \frac{S_0 - K}{\sigma\sqrt{T}} \), \( \varphi \) = standard normal PDF.

### F. Swing Option Pricing

A swing option with daily volume constraints \( q_{\min} \leq q_k \leq q_{\max} \) and annual constraints \( Q_{\min} \leq \sum q_k \leq Q_{\max} \) has premium:

$$V_0 = \sup_{q \in \mathcal{A}} \mathbb{E}^Q\left[\sum_{k=0}^{n-1} q_k (S_{t_k} - K)\right]$$

**Dynamic Programming Equation:**

$$V(t_k, S_k, Q_k) = \sup_{q_k \in [\bar{q}_{\min}, \bar{q}_{\max}]} \left\{ q_k(S_k - K) + \mathbb{E}^Q[V(t_{k+1}, S_{k+1}, Q_k + q_k) \mid S_k] \right\}$$

**Special case** (non-binding annual constraints): reduces to swap + strip of calls.

**Numerical methods:**
1. **Optimal quantization** (Bally-Pagès): deterministic, model-driven, efficient for sensitivity analysis
2. **Longstaff-Schwartz** regression Monte Carlo: flexible but stochastic, memory-intensive

### G. Storage and Real Option Models

**Gas storage** = portfolio of time-spread options. At each date, the operator decides to inject (buy) or withdraw (sell) subject to:
- Inventory constraints: \( 0 \leq I_t \leq I_{\max} \)
- Injection/withdrawal rate constraints (may depend on inventory level)
- Initial and final inventory constraints

**Electricity production asset** = portfolio of spark/dark spread options:
- Produce when \( P_{\text{elec}} - P_{\text{fuel}}/\eta - C_{\text{CO}_2} - C_{\text{var}} > 0 \) (clean spark spread > 0)
- Subject to: minimum run times, startup costs, ramp constraints, maintenance windows
- Valued via Monte Carlo simulation + dynamic programming

---

## 1.3 Key Definitions, Propositions, and Formulas

### Definitions

| Concept | Definition |
|---------|------------|
| **Spot price** \( S_t \) | Price for immediate (or near-immediate) delivery at time \( t \). Defined as \( S_t = F_{t,t} \). |
| **Forward price** \( F_{t,T} \) | Price agreed at \( t \) for delivery at future date \( T \). No cash flow at inception. |
| **Convenience yield** \( \delta \) | Non-monetary benefit from holding physical inventory. Reduces the effective cost of carry. |
| **Storage cost** \( c \) | Cost per unit per time of holding physical inventory (rent, insurance, degradation). |
| **Cost of carry** | Total cost of holding commodity: \( r + c - \delta \) (interest + storage - convenience). |
| **Risk premium** | \( \text{RP}(t,T) = F_{0,T} - \mathbb{E}^{\mathbb{P}}[S_T] \). Difference between forward price and expected future spot under P. |
| **Backwardation** | Forward curve slopes downward: \( F_{0,T_1} > F_{0,T_2} \) for \( T_1 < T_2 \). Signals low inventory / high convenience yield. |
| **Contango** | Forward curve slopes upward: \( F_{0,T_1} < F_{0,T_2} \) for \( T_1 < T_2 \). Signals ample inventory / low convenience yield. |
| **Samuelson effect** | Volatility of forward prices increases as maturity approaches. Captured by \( \sigma e^{-\theta(T-t)} \). |
| **Merit order** | Ranking of electricity generation units by ascending marginal cost. Price = marginal cost of last unit dispatched. |

### Core Propositions

**Proposition 1 (Forward as Q-Martingale).**
Under no-arbitrage, the forward price \( F_{t,T} \) is a martingale under the risk-neutral measure Q:

$$\mathbb{E}^Q[F_{T,T} \mid \mathcal{F}_t] = F_{t,T}, \quad \forall\, t \leq T$$

In particular: \( F_{0,T} = \mathbb{E}^Q[S_T] \).

**Proposition 2 (No-Arbitrage Forward Pricing with Storage).**
For a storable commodity:

$$F_{0,T} = S_0 \, e^{(r + c - \delta)T}$$

where \( r \) = risk-free rate, \( c \) = storage cost rate, \( \delta \) = convenience yield rate.

**Proposition 3 (Storage Arbitrage Bounds).**

- If \( F_{0,T} > S_0 e^{(r+c)T} \): buy spot, store, sell forward → riskless profit (cash-and-carry)
- If \( F_{0,T} < S_0 e^{(r-\delta)T} \) (for holders of inventory): sell spot, buy forward → riskless profit (reverse cash-and-carry)
- At equilibrium: \( S_0 e^{(r-\delta)T} \leq F_{0,T} \leq S_0 e^{(r+c)T} \)

**Proposition 4 (Forward Strip and Period Forward).**
The fair price of a period forward (delivering over \( [T_1, T_2] \)) is:

$$F(t, T_1, T_2) = \frac{1}{T_2 - T_1} \int_{T_1}^{T_2} F_{t,s}\, ds$$

**Proposition 5 (Clewlow-Strickland Explicit Solution).**
Applying Itô's formula to \( \ln F_{t,T} \):

$$F_{t,T} = F_{0,T} \exp\left(-\frac{\sigma^2}{4\theta}\left(e^{-2\theta(T-t)} - e^{-2\theta T}\right) + \sigma \int_0^t e^{-\theta(T-s)} dW_s\right)$$

**Proposition 6 (Spot Price Representation).**

$$S_t = F_{0,t} \exp\left(X_t - \frac{\sigma^2}{4\theta}(1 - e^{-2\theta t})\right)$$

where \( X_t = \sigma \int_0^t e^{-\theta(t-s)} dW_s \) is an OU process with \( dX_t = -\theta X_t\, dt + \sigma\, dW_t \).

**Proposition 7 (Log-Normal Property of S_t).**
Under the Clewlow-Strickland model:

$$\ln S_t \sim \mathcal{N}\left(\ln F_{0,t} - \frac{\sigma^2}{4\theta}(1 - e^{-2\theta t}),\; \frac{\sigma^2}{2\theta}(1 - e^{-2\theta t})\right)$$

Hence \( S_t \) is log-normal and \( \mathbb{E}^Q[S_t] = F_{0,t} \) (consistent with martingale property).

---

## 1.4 Mathematical Toolbox

### A. Change of Measure (Girsanov's Theorem)

**Physical measure P**: reflects real-world dynamics, includes risk premia.
**Risk-neutral measure Q**: used for pricing, constructed so that forward prices are martingales.

Under P: \( dF_{t,T}/F_{t,T} = \lambda_{t,T}\, dt + \sigma_{t,T}\, dW_t^{\mathbb{P}} \) (with market price of risk \( \lambda \))
Under Q: \( dF_{t,T}/F_{t,T} = \sigma_{t,T}\, dW_t^{\mathbb{Q}} \) (driftless, by Girsanov)

The relationship: \( dW_t^{\mathbb{Q}} = dW_t^{\mathbb{P}} + \lambda_t\, dt \)

**Common trap**: forgetting that the drift changes when switching measures. The mean-reversion level under P is different from under Q.

### B. Itô's Formula

For \( f(t, X_t) \) where \( dX_t = \mu_t\, dt + \sigma_t\, dW_t \):

$$df = \left(\frac{\partial f}{\partial t} + \mu_t \frac{\partial f}{\partial x} + \frac{1}{2}\sigma_t^2 \frac{\partial^2 f}{\partial x^2}\right) dt + \sigma_t \frac{\partial f}{\partial x}\, dW_t$$

**Key application**: \( f(x) = \ln x \) to go from \( dF/F = \sigma\, dW \) to \( d\ln F = -\frac{1}{2}\sigma^2\, dt + \sigma\, dW \).

### C. Feynman-Kac Representation

If \( u(t,x) \) solves the PDE:

$$\frac{\partial u}{\partial t} + \mu(t,x)\frac{\partial u}{\partial x} + \frac{1}{2}\sigma^2(t,x)\frac{\partial^2 u}{\partial x^2} - r\, u = 0, \quad u(T,x) = g(x)$$

then:

$$u(t,x) = \mathbb{E}^Q\left[e^{-r(T-t)} g(X_T) \mid X_t = x\right]$$

where \( dX_t = \mu(t,X_t)\, dt + \sigma(t,X_t)\, dW_t^Q \).

**Practical use**: converts a PDE problem into an expectation (Monte Carlo) and vice versa.

### D. Affine Processes and Exponential Solutions

If \( X_t \) is an affine process (OU, CIR, etc.), then expectations of exponentials have closed-form:

$$\mathbb{E}\left[e^{\gamma X_T} \mid X_t\right] = \exp\left(A(t,T) + B(t,T) X_t\right)$$

where \( A \) and \( B \) satisfy Riccati ODEs. For the OU process \( dX = -\theta X\, dt + \sigma\, dW \):

$$B(t,T) = \gamma e^{-\theta(T-t)}, \quad A(t,T) = \frac{\gamma^2 \sigma^2}{4\theta}(1 - e^{-2\theta(T-t)})$$

This is the engine behind all forward price computations in the Clewlow-Strickland framework.

### E. Martingale Property and No-Arbitrage

Under Q, the forward price \( F_{t,T} \) for a traded forward contract must be a martingale (no drift). This is because entering a forward costs nothing at inception, so its expected payoff under Q must be zero:

$$\mathbb{E}^Q[F_{T,T} - F_{t,T} \mid \mathcal{F}_t] = 0$$

This constrains the model and is the fundamental pricing relationship.

### F. Dynamic Programming

For optimal control problems (swing options, storage, power plants):

$$V(t_k, s_k, q_k) = \sup_{u_k \in U} \left\{h(t_k, s_k, u_k) + \mathbb{E}[V(t_{k+1}, s_{k+1}, q_{k+1}) \mid s_k]\right\}$$

Solved backwards in time (Bellman principle). Numerical methods:
- **Quantization**: discretize the state space, compute transition probabilities
- **Regression Monte Carlo** (Longstaff-Schwartz): project continuation value onto basis functions

---

## 1.5 Economic Intuition Behind Each Model

### Backwardation vs. Contango

- **Contango** (\( F_{0,T} > S_0 \)): inventory is plentiful, storage is cheap relative to interest costs. "Normal" market where holders are compensated for storage costs. The market pays you to store.
- **Backwardation** (\( F_{0,T} < S_0 \)): inventory is scarce, convenience yield is high. Physical holders are unwilling to sell spot because the option value of having inventory exceeds the financial return from selling. Historically common in oil (Keynes' "normal backwardation" hypothesis — hedgers pay a risk premium to short sellers).

### Seasonality

Seasonal patterns arise from:
- **Demand side**: heating demand (gas, winter), cooling demand (electricity, summer), harvest cycles (agriculture)
- **Supply side**: hydro availability (spring snowmelt), wind patterns, maintenance schedules (nuclear refueling in spring/fall)
- **Interaction**: storage acts as a buffer, smoothing price differences between seasons. When storage is full (end of injection season), seasonal spread compresses.

### Convenience Yield

The convenience yield captures the benefit of having physical access to a commodity:
- A refiner holding crude oil inventory can maintain operations during supply disruptions
- A gas utility with stored gas can serve customers during cold snaps
- Higher when inventories are low (scarcity premium) → backwardation
- Lower when inventories are high → contango
- In models: \( \delta_t \) enters the cost of carry as \( F = S \cdot e^{(r+c-\delta)T} \)

### Inventory Effects

The relationship between inventory and prices is central to commodity economics:
- **Low inventory** → high spot prices, high convenience yield, backwardation, high volatility
- **High inventory** → low spot prices, low convenience yield, contango, low volatility
- The forward curve *reveals* information about current inventory levels
- This is the essence of the Kaldor-Working-Brennan framework

### Volatility Term Structure (Samuelson Effect)

- Near-maturity forwards are driven by current supply/demand shocks → high volatility
- Far-maturity forwards reflect long-run equilibrium expectations → low volatility
- The exponential decay \( \sigma e^{-\theta(T-t)} \) in Clewlow-Strickland captures this precisely
- \( \theta \) large → rapid decay → strong Samuelson effect → commodity dominated by short-term shocks
- \( \theta \) small → slow decay → forward curve moves more in parallel → longer-term uncertainty

### Mean Reversion

Mean reversion in commodities arises from fundamental supply-demand mechanics:
- High prices → increased production, reduced demand, inventory building → prices fall back
- Low prices → reduced production, increased demand, inventory drawdown → prices rise
- The speed \( \theta \) measures how quickly the market rebalances
- Typical half-life: \( t_{1/2} = \ln 2 / \theta \)
- Oil: \( \theta \approx 0.5-2 \) per year (half-life 4-16 months)
- Gas: \( \theta \approx 1-4 \) per year (half-life 2-8 months)
- Electricity: \( \theta \) very large (rapid reversion, but with jumps)

---

## 1.6 Deep Ideas

### What is Conceptually Fundamental

1. **The forward price is the market's best estimate of future spot under Q.** This is not a forecast — it's a pricing relationship. \( F_{0,T} = \mathbb{E}^Q[S_T] \neq \mathbb{E}^{\mathbb{P}}[S_T] \) in general.

2. **Storage links the spot to the forward.** Without storage, there is no mechanism to enforce no-arbitrage between spot and forward markets (cf. electricity). With storage, the cost-of-carry relationship binds.

3. **Mean reversion is the mathematical expression of supply-demand equilibrium.** It is not an ad hoc modeling choice — it reflects economic fundamentals.

4. **The Samuelson effect is a consequence of mean reversion.** If the spot mean-reverts, then far-dated expectations are "pulled" toward equilibrium, reducing their variance. The exponential volatility decay in the forward model is a *theorem*, not an assumption.

5. **The convenience yield is the shadow price of storage constraints.** When storage is scarce, convenience yield rises, driving backwardation. This connects financial derivatives pricing to physical infrastructure.

### What is Only Technical Machinery

1. **Itô calculus**: the mechanics of computing d(ln F), integrating SDEs, etc. Important to master, but the economic content is in the model choice, not the calculations.

2. **Feynman-Kac theorem**: a mathematical bridge between PDE and expectation. Useful for computational techniques, but the economic insight comes from the pricing problem formulation.

3. **Specific numerical methods** (quantization grids, Longstaff-Schwartz coefficients): implementation details. The conceptual framework (dynamic programming, optimal stopping) is what matters.

4. **Explicit formula manipulation** (computing integrals of exponentials, Gaussian expectations): necessary for exams but not deep — the insight is knowing *which* expectation to compute and *why*.

---

# PART 2 — CORRECTION OF THE THREE EXAMS

---

## Exam 2023 (Marchés des Énergies)

### Question 1 — Electricity Price Spike Analysis (April 4, 2022)

> *Context: The CRE analyzed a price spike on the French electricity market reaching ~3000 €/MWh on April 4, 2022, resulting from an exceptional combination of events.*

---

#### Q1.1 — Supply Chain Components

**Restated question:** Identify the physical production assets, network flexibilities, and market mechanisms mentioned in the CRE analysis.

**Solution:**

**Physical production assets mentioned:**
- **Nuclear power plants** (Dampierre 1 specifically mentioned as unavailable; overall nuclear fleet at exceptionally low availability)
- **Wind farms** (production underestimated during critical hours 7-9am)
- **Cogeneration plants** (production underestimated)
- **Other production assets** in maintenance (started end of March, unavailable April 4)

**Network/transport flexibilities:**
- **Cross-border interconnections** (import capacity from Germany and Belgium was exceptionally low)
- **RTE (grid operator) alerts** — the transmission system operator plays a coordination role

**Market mechanisms mentioned:**
- **Day-ahead auction** (the "enchère journalière" where the price spike occurred)
- **Capacity mechanism** (ended March 31, unavailable on April 4)
- **TEMPO tariffs** (demand-response tariff ended March 31)
- **Demand-response tenders** ("appel d'offres effacement" — also ended March 31)

---

#### Q1.2 — Merit Order Positioning

**Restated question:** Position the physical production assets in the merit order.

**Solution:**

The merit order ranks generation units by ascending marginal cost:

| Position | Technology | Marginal Cost | Dispatched |
|----------|-----------|---------------|------------|
| 1 (cheapest) | Wind / Solar (renewables) | ≈ 0 €/MWh | Always (when available) |
| 2 | Nuclear | ≈ 5-15 €/MWh | Baseload |
| 3 | Hydroelectric (run-of-river) | ≈ 10-20 €/MWh | Baseload |
| 4 | Coal / Lignite | ≈ 40-80 €/MWh | Mid-merit |
| 5 | Combined Cycle Gas (CCGT) | ≈ 50-100 €/MWh | Mid-merit |
| 6 | Oil / Gas peakers | ≈ 100-300+ €/MWh | Peak only |
| 7 | Imports | Variable (depends on neighboring markets) | As needed |

The spot price is set by the marginal cost of the **last unit dispatched** to meet demand.

---

#### Q1.3 — Supply-Demand Imbalance Explanation

**Restated question:** Why were supply and demand out of balance relative to a "normal" situation?

**Solution:**

**Demand side — abnormally high:**
- The night of April 4 was the **coldest April night since 1947** → exceptionally high heating demand
- This is unusual: April is typically mild, and the heating season is considered over

**Supply side — abnormally low:**
- **Nuclear**: already at historically low availability, plus the unplanned outage of Dampierre 1
- **Wind**: production was **overestimated** in forecasts, actual output was lower during critical hours (7-9am)
- **Cogeneration**: also overestimated
- **Maintenance**: many plants had started seasonal maintenance after March 31
- **Demand-response mechanisms**: capacity mechanism, TEMPO tariffs, and demand-response tenders had all ended on March 31 (end of "winter period")
- **Imports**: cross-border capacity with Germany and Belgium was exceptionally low

The combination created a **simultaneous demand shock (cold) and supply shortage (low nuclear, low wind, no flexibility mechanisms)**.

---

#### Q1.4 — Merit Order and Price Spike Mechanism

**Restated question:** Using the merit order concept, explain how the combination of factors led to a 3000 €/MWh price spike.

**Solution:**

The merit order supply curve is **convex and becomes very steep** at high utilization levels:

```
Price
(€/MWh)
  ^
  |                                          /
  |                                         /
  |                                        /   ← Supply curve becomes
3000|......................................./ .     near-vertical
  |                                      / .
  |                                     /  .
  |                               ___--'   .
  |                         __---'         .
  |                   __---'               .
  |            ___---'                     .
  |      __---'                            .
  | __--'                                  .
  |'_____________________________________.____> Quantity (GW)
              Available capacity              Demand
```

1. **Reduced supply** shifted the supply curve **leftward**: nuclear outages, underestimated wind/cogen, maintenance-related plant unavailability all removed capacity from the merit order.

2. **Lost flexibility mechanisms** removed the "tail" of the supply curve: demand response, TEMPO tariffs, and the capacity mechanism would normally provide additional resources at peak times.

3. **Reduced imports** further limited available supply: normally, France can import from neighbors to access cheaper generation, but cross-border capacity was low.

4. **High demand** from the cold snap pushed the demand curve **rightward**.

5. The intersection of demand and supply therefore occurred on the **steep, near-vertical portion** of the merit order, where marginal costs are extremely high (peaking units, very expensive imports, or scarcity pricing).

6. **Behavioral feedback**: RTE alerts likely caused market participants to buy aggressively (seek "long" positions for safety), further pushing up the day-ahead auction price.

**Result:** A price of ~3000 €/MWh, far above the typical 50-100 €/MWh range, because the marginal unit needed to clear the market was either an extremely expensive peaker, an import at scarcity pricing, or effectively the "value of lost load."

---

### Question 2 — Clewlow-Strickland Model and Strip of Calls

> *Model: \( \frac{dF_{t,T}}{F_{t,T}} = \sigma e^{-\theta(T-t)} dW_t \) under Q, with \( S_t = F_{t,t} \).*

---

#### Q2.1 — Derive the SDE for the Spot Process

**Restated question:** Show that \( (S_t)_{t \geq 0} \) satisfies an SDE and give its expression.

**Theorem used:** Itô's formula + explicit solution of the forward SDE.

**Why it applies:** \( S_t = F_{t,t} \) is obtained by evaluating the solved forward at \( T = t \), then differentiating.

**Assumptions:** \( \sigma > 0 \), \( \theta \geq 0 \), \( W \) is a standard Q-Brownian motion, \( F_{0,T} \) is a smooth initial forward curve.

**Step 1: Solve the forward SDE.**

Apply Itô to \( \ln F_{t,T} \):

$$d(\ln F_{t,T}) = -\frac{1}{2}\sigma^2 e^{-2\theta(T-t)} dt + \sigma e^{-\theta(T-t)} dW_t$$

Integrate from \( 0 \) to \( t \):

$$\ln F_{t,T} = \ln F_{0,T} - \frac{\sigma^2}{2}\int_0^t e^{-2\theta(T-s)} ds + \sigma \int_0^t e^{-\theta(T-s)} dW_s$$

Compute the deterministic integral:

$$\int_0^t e^{-2\theta(T-s)} ds = \frac{1}{2\theta}\left(e^{-2\theta(T-t)} - e^{-2\theta T}\right)$$

So:

$$F_{t,T} = F_{0,T} \exp\left(-\frac{\sigma^2}{4\theta}\left(e^{-2\theta(T-t)} - e^{-2\theta T}\right) + \sigma \int_0^t e^{-\theta(T-s)} dW_s\right)$$

**Step 2: Set \( T = t \) to get \( S_t \).**

$$S_t = F_{0,t} \exp\left(-\frac{\sigma^2}{4\theta}(1 - e^{-2\theta t}) + \sigma \int_0^t e^{-\theta(t-s)} dW_s\right)$$

**Step 3: Define the OU process.**

Let \( X_t = \sigma \int_0^t e^{-\theta(t-s)} dW_s \). Then \( dX_t = -\theta X_t\, dt + \sigma\, dW_t \).

We have: \( S_t = F_{0,t}\, e^{X_t - \frac{\sigma^2}{4\theta}(1 - e^{-2\theta t})} \).

**Step 4: Compute \( dS_t \) using Itô.**

Let \( f(t) = \ln F_{0,t} \). Then \( \ln S_t = f(t) + X_t - \frac{\sigma^2}{4\theta}(1 - e^{-2\theta t}) \).

Differentiating:

$$d(\ln S_t) = f'(t)\, dt + dX_t - \frac{\sigma^2}{2}e^{-2\theta t}\, dt$$

$$= f'(t)\, dt + (-\theta X_t\, dt + \sigma\, dW_t) - \frac{\sigma^2}{2}e^{-2\theta t}\, dt$$

Since \( X_t = \ln S_t - f(t) + \frac{\sigma^2}{4\theta}(1 - e^{-2\theta t}) \), substituting:

$$d(\ln S_t) = \left[f'(t) + \theta f(t) + \frac{\sigma^2}{4}(1 - e^{-2\theta t}) - \frac{\sigma^2}{2}e^{-2\theta t} - \theta \ln S_t - \frac{\sigma^2}{4}(1 - e^{-2\theta t})\right] dt + \sigma\, dW_t$$

Wait — let me redo this carefully:

$$-\theta X_t = -\theta\left[\ln S_t - f(t) + \frac{\sigma^2}{4\theta}(1 - e^{-2\theta t})\right] = -\theta \ln S_t + \theta f(t) - \frac{\sigma^2}{4}(1 - e^{-2\theta t})$$

So:

$$d(\ln S_t) = \left[f'(t) - \theta \ln S_t + \theta f(t) - \frac{\sigma^2}{4}(1 - e^{-2\theta t}) - \frac{\sigma^2}{2}e^{-2\theta t}\right] dt + \sigma\, dW_t$$

$$= \left[f'(t) + \theta f(t) - \frac{\sigma^2}{4} + \frac{\sigma^2}{4}e^{-2\theta t} - \frac{\sigma^2}{2}e^{-2\theta t} - \theta \ln S_t\right] dt + \sigma\, dW_t$$

$$= \left[f'(t) + \theta f(t) - \frac{\sigma^2}{4} - \frac{\sigma^2}{4}e^{-2\theta t} - \theta \ln S_t\right] dt + \sigma\, dW_t$$

By Itô, \( dS_t/S_t = d(\ln S_t) + \frac{1}{2}\sigma^2\, dt \), hence:

$$\boxed{\frac{dS_t}{S_t} = \theta\big(\mu(t) - \ln S_t\big)\, dt + \sigma\, dW_t}$$

where:

$$\mu(t) = \ln F_{0,t} + \frac{1}{\theta}\frac{d}{dt}[\ln F_{0,t}] + \frac{\sigma^2}{4\theta}(1 - e^{-2\theta t})$$

**This is a mean-reverting log-normal process under Q,** analogous to the exponential Ornstein-Uhlenbeck process with a time-varying level calibrated to the initial forward curve.

---

#### Q2.2 — Explicit Price of the Strip of Calls

**Restated question:** Compute \( \mathbb{E}^Q\left[\int_{T_1}^{T_2} (S_t - K)^+ dt\right] \) explicitly.

**Theorem used:** Log-normality of \( S_t \), linearity of expectation, Black-Scholes formula.

**Solution:**

By Fubini's theorem (justified by integrability of the log-normal payoff):

$$\mathbb{E}^Q\left[\int_{T_1}^{T_2} (S_t - K)^+ dt\right] = \int_{T_1}^{T_2} \mathbb{E}^Q\left[(S_t - K)^+\right] dt$$

For each fixed \( t \), \( S_t \) is **log-normal** under Q with:
- \( \mathbb{E}^Q[S_t] = F_{0,t} \) (forward price = risk-neutral expectation of spot)
- \( \mathrm{Var}(\ln S_t) = v^2(t) = \frac{\sigma^2}{2\theta}(1 - e^{-2\theta t}) \)

By the Black-Scholes formula for a European call on a log-normal asset:

$$\mathbb{E}^Q[(S_t - K)^+] = F_{0,t}\,\Phi(d_1(t)) - K\,\Phi(d_2(t))$$

where:

$$d_1(t) = \frac{\ln(F_{0,t}/K) + \frac{1}{2}v^2(t)}{v(t)}, \quad d_2(t) = d_1(t) - v(t)$$

Therefore:

$$\boxed{\mathbb{E}^Q\left[\int_{T_1}^{T_2} (S_t - K)^+ dt\right] = \int_{T_1}^{T_2} \left[F_{0,t}\,\Phi(d_1(t)) - K\,\Phi(d_2(t))\right] dt}$$

This integral is computed numerically (no further closed form for the integral over \( t \)).

---

#### Q2.3 — Sensitivity to θ

**Restated question:** How does the premium vary with θ?

**Analysis:**

The variance of log-spot is \( v^2(t) = \frac{\sigma^2}{2\theta}(1 - e^{-2\theta t}) \).

- **\( \theta \to 0 \)**: \( v^2(t) \to \sigma^2 t \) (standard GBM, maximum variance). L'Hôpital's rule: \( \lim_{\theta \to 0} \frac{1-e^{-2\theta t}}{2\theta} = t \).
- **\( \theta \to \infty \)**: \( v^2(t) \to 0 \) (fully deterministic, zero variance).
- **\( v^2(t) \) is strictly decreasing in \( \theta \)** for all \( t > 0 \).

Since call option value is increasing in variance (standard convexity argument: \( \mathbb{E}[(S-K)^+] \) increases when \( S \) has more variance while keeping \( \mathbb{E}[S] = F_{0,t} \) fixed):

$$\boxed{\text{The premium is strictly decreasing in } \theta.}$$

**Economic interpretation:** Higher mean-reversion (\( \theta \) large) means the spot price is pulled more strongly toward equilibrium, reducing the amplitude of fluctuations and hence the value of optionality. The option is most valuable when prices can wander far from the strike (low \( \theta \)), and least valuable when prices revert quickly (high \( \theta \)).

In the limit \( \theta \to \infty \), the premium converges to the **intrinsic value** \( \int_{T_1}^{T_2} (F_{0,t} - K)^+\, dt \).

---

#### Q2.4 — Physical Asset Modeled

**Restated question:** What family of physical assets does this type of option model?

**Solution:**

The strip of calls \( \int_{T_1}^{T_2} (S_t - K)^+ dt \) models a **non-flexible (baseload) electricity production asset** or more generally a **thermal power plant** with:
- Production period \( [T_1, T_2] \)
- Variable cost (marginal cost of production) = \( K \) (includes fuel cost, CO₂ cost, O&M)
- The plant produces (and earns \( S_t - K \)) when spot price exceeds variable cost
- No start-up costs, no minimum run time constraints (simplified "strip of calls" approximation)

More precisely:
- A **gas-fired power plant** (CCGT): K includes gas cost/efficiency + CO₂ + variable O&M → **spark spread calls**
- A **coal-fired plant**: K includes coal cost/efficiency + CO₂ → **dark spread calls**
- Can also model **Take-or-Pay supply contracts** where the holder buys at price K and resells at spot

---

#### Q2.5 — Hedging Strategy

**Restated question:** Propose a hedging strategy for the strip of calls.

**Solution:**

**Static hedge (delta hedge using forwards):**

For each infinitesimal slice \( dt \) at time \( t \in [T_1, T_2] \), the call \( \mathbb{E}^Q[(S_t - K)^+] \) depends on the forward \( F_{0,t} \). The delta with respect to the forward price for delivery at \( t \) is:

$$\Delta(t) = \frac{\partial}{\partial F_{0,t}} \mathbb{E}^Q[(S_t - K)^+] = \Phi(d_1(t))$$

**Hedging strategy:**
1. At inception, buy \( \Phi(d_1(t))\, dt \) units of the forward contract with maturity \( t \), for each \( t \in [T_1, T_2] \).
2. In practice, discretize: buy \( \Phi(d_1(t_k)) \Delta t \) units of each monthly/weekly forward.
3. **Rebalance dynamically** as the forward curve moves (the deltas change with market conditions).

**Alternative (simpler):** Sell the entire forward strip at inception — this locks in the intrinsic value \( \int_{T_1}^{T_2} (F_{0,t} - K)^+ dt \) and eliminates price risk, but sacrifices the optionality (time value).

---

### Question 3 — Time Spread Option and Gas Storage

> *Model: Same Clewlow-Strickland, applied to natural gas.*
> *Option: \( \mathbb{E}^Q[(F_{T,T_1} - F_{T,T_2})^+] \)*

---

#### Q3.1 — Interpretation as Gas Storage Value

**Restated question:** Explain how this time spread option gives a value to a natural gas storage facility.

**Solution:**

A natural gas storage facility allows its operator to:
1. **Inject gas** (buy) when prices are low (typically summer)
2. **Store** the gas underground
3. **Withdraw gas** (sell) when prices are high (typically winter)

The time spread option \( (F_{T,T_1} - F_{T,T_2})^+ \) represents the **right to withdraw at date \( T_1 \) and inject at date \( T_2 \)**, where:
- \( F_{T,T_1} \) = forward price at decision time \( T \) for delivery at \( T_1 \) (e.g., winter, high price)
- \( F_{T,T_2} \) = forward price at decision time \( T \) for delivery at \( T_2 \) (e.g., summer, low price)

The option captures the **seasonal spread optionality**: the operator exercises (uses the storage) only if the winter-summer spread is positive, i.e., \( F_{T,T_1} > F_{T,T_2} \).

More generally, a gas storage facility can be valued as a **portfolio of time spread options** covering all possible injection/withdrawal date combinations, subject to physical constraints (volume, rates, cycling). The single spread option represents the simplest building block of this portfolio.

**The option is exercised (storage is used) when the forward curve is in sufficient contango** between the injection and withdrawal periods, and the spread exceeds storage costs.

---

#### Q3.2 — Margrabe Formula Application

**Restated question:** Using the Margrabe formula, give the explicit premium.

**Theorem used:** Margrabe (1978) formula for exchange options between two log-normal assets.

**Solution:**

Under the Clewlow-Strickland model, \( F_{T,T_i} \) are log-normal random variables (conditional on \( \mathcal{F}_0 \)):

$$\ln F_{T,T_i} = \ln F_{0,T_i} - \frac{\sigma^2}{4\theta}\left(e^{-2\theta(T_i - T)} - e^{-2\theta T_i}\right) + \sigma \int_0^T e^{-\theta(T_i - s)} dW_s$$

Both \( F_{T,T_1} \) and \( F_{T,T_2} \) are Q-martingales evaluated at time \( T \), hence their Q-expectations equal \( F_{0,T_1} \) and \( F_{0,T_2} \) respectively.

**Compute the variances and covariance of the log-forwards:**

$$\sigma_i^2 := \mathrm{Var}(\ln F_{T,T_i}) = \sigma^2 \int_0^T e^{-2\theta(T_i - s)} ds = \frac{\sigma^2}{2\theta}\left(e^{-2\theta(T_i - T)} - e^{-2\theta T_i}\right)$$

$$\mathrm{Cov}(\ln F_{T,T_1}, \ln F_{T,T_2}) = \sigma^2 \int_0^T e^{-\theta(T_1 - s)} e^{-\theta(T_2 - s)} ds = \frac{\sigma^2}{2\theta}\left(e^{-\theta(T_1 + T_2 - 2T)} - e^{-\theta(T_1 + T_2)}\right)$$

**The Margrabe formula gives:**

$$\boxed{\mathbb{E}^Q[(F_{T,T_1} - F_{T,T_2})^+] = F_{0,T_1}\,\Phi(d_1) - F_{0,T_2}\,\Phi(d_2)}$$

where:

$$d_1 = \frac{\ln(F_{0,T_1}/F_{0,T_2}) + \frac{1}{2}\nu^2}{\nu}, \quad d_2 = d_1 - \nu$$

and the exchange volatility is:

$$\nu^2 = \sigma_1^2 + \sigma_2^2 - 2\,\mathrm{Cov}(\ln F_{T,T_1}, \ln F_{T,T_2})$$

This simplifies elegantly:

$$\nu^2 = \frac{\sigma^2}{2\theta}\left(e^{-\theta(T_1 - T)} - e^{-\theta(T_2 - T)}\right)^2\left(1 - e^{-2\theta T}\right)$$

**Proof of the simplification:**

Let \( a = e^{-\theta(T_1 - T)} \), \( b = e^{-\theta(T_2 - T)} \), \( c = e^{-\theta T} \). Then:
- \( \sigma_1^2 = \frac{\sigma^2}{2\theta}(a^2 - a^2 c^2) = \frac{\sigma^2}{2\theta} a^2(1 - c^2) \)
- \( \sigma_2^2 = \frac{\sigma^2}{2\theta} b^2(1 - c^2) \)
- \( \mathrm{Cov} = \frac{\sigma^2}{2\theta} ab(1 - c^2) \)
- \( \nu^2 = \frac{\sigma^2}{2\theta}(1 - c^2)(a^2 + b^2 - 2ab) = \frac{\sigma^2}{2\theta}(a - b)^2(1 - c^2) \)

---

#### Q3.3 — Model Limitations for Gas Storage

**Restated question:** Why is the Clewlow-Strickland model inadequate for gas storage valuation? Propose a better model.

**Solution:**

**Limitations of the one-factor Clewlow-Strickland model:**

1. **Single factor → perfect correlation between forwards.** All forwards at different maturities are driven by the same Brownian motion. The correlation between \( dF_{t,T_1}/F_{t,T_1} \) and \( dF_{t,T_2}/F_{t,T_2} \) is always +1. This **underestimates the volatility of time spreads** because \( \nu^2 \) is too small (the spread can only move because of the differential in the exponential loading, not because of independent factors).

2. **No independent seasonal dynamics.** Gas storage value is driven by the **winter-summer spread**, which in reality has its own dynamics (driven by weather, storage levels, supply disruptions). A one-factor model cannot capture independent movements of different parts of the forward curve.

3. **No convenience yield dynamics.** The convenience yield (which determines the shape of the forward curve) is effectively deterministic in this model. In reality, it fluctuates with inventory levels.

4. **Symmetric log-normal dynamics.** No room for spikes, jumps, or asymmetric behavior often observed in gas markets.

**Proposed improvement — Two-factor model (e.g., Schwartz-Smith or two-factor Clewlow-Strickland):**

$$\frac{dF_{t,T}}{F_{t,T}} = \sigma_1 e^{-\theta_1(T-t)} dW_t^1 + \sigma_2 e^{-\theta_2(T-t)} dW_t^2$$

where \( W^1 \) and \( W^2 \) are independent (or correlated) Brownian motions, with \( \theta_1 \neq \theta_2 \).

**Why this is better:**
- Two independent factors → forwards at different maturities are **imperfectly correlated**
- The time spread has its own volatility driven by the differential response to the two factors
- Can fit the observed **volatility term structure and correlation structure** simultaneously
- Better captures the **independent movements of seasonal spreads** critical for storage valuation
- More parameters allow calibration to observed spread option prices

Alternatively, a model with explicit **seasonal convenience yield dynamics** (Gibson-Schwartz type with seasonal component) would directly capture the economic mechanism driving storage value.

---

## Exam 2024 (Marchés des Énergies)

### Question 1 — Supply Contract / Swing Option

> *Contract: strike K, daily constraints \( 0 \leq q_{\min} \leq q_{\max} \), annual constraints \( 0 \leq Q_{\min} \leq Q_{\max} \), over period \( [0, T] \).*

---

#### Q1.a — Premium Expression

**Restated question:** Recall the expression for the swing option premium.

**Modelling principle:** Risk-neutral optimal control under Q, dynamic programming.

**Solution:**

Let \( t_0 < t_1 < \cdots < t_{n-1} \) be the exercise dates (daily) within \( [0, T] \). The premium is:

$$\boxed{V_0 = \sup_{q \in \mathcal{A}} \mathbb{E}^Q\left[\sum_{k=0}^{n-1} q_k \cdot (S_{t_k} - K)\right]}$$

where the set of admissible controls is:

$$\mathcal{A} = \left\{(q_k)_{k=0}^{n-1} \text{ adapted}: q_{\min} \leq q_k \leq q_{\max}\; \forall k, \;\; Q_{\min} \leq \sum_{k=0}^{n-1} q_k \leq Q_{\max}\right\}$$

Each \( q_k \) is \( \mathcal{F}_{t_k} \)-measurable (the volume decision at date \( t_k \) depends only on information available at that date).

This is a stochastic optimal control problem, solved by the **Bellman dynamic programming equation**:

$$V(t_k, S_k, Q_k^{\text{cum}}) = \sup_{q_k \in [\bar{q}_{\min}(Q_k), \bar{q}_{\max}(Q_k)]} \left\{q_k(S_k - K) + \mathbb{E}^Q\left[V(t_{k+1}, S_{k+1}, Q_k^{\text{cum}} + q_k) \mid \mathcal{F}_{t_k}\right]\right\}$$

where the bounds on \( q_k \) are adjusted to ensure the annual constraints can still be met.

---

#### Q1.b — Decomposition as Swap + Strip of Calls

**Restated question:** When \( Q_{\min} = T \times q_{\min} \) and \( Q_{\max} = T \times q_{\max} \), express the premium as swap + calls.

**Why this applies:** When the annual constraints are exactly \( n \times q_{\min} \) and \( n \times q_{\max} \), they are automatically satisfied by any strategy that respects the daily constraints. The annual constraints become **non-binding**, and the optimization at each date \( t_k \) becomes **independent** (no intertemporal coupling).

**Solution:**

At each date \( t_k \), the optimal volume is:
- If \( S_{t_k} > K \): buy \( q_{\max} \) (maximize gain when spread is positive)
- If \( S_{t_k} \leq K \): buy \( q_{\min} \) (minimize cost when spread is negative)

So the gain at date \( t_k \) is:

$$q_k(S_{t_k} - K) = q_{\min}(S_{t_k} - K) + (q_{\max} - q_{\min})(S_{t_k} - K)^+$$

**Proof:** When \( S_{t_k} > K \): \( q_{\max}(S_{t_k} - K) = q_{\min}(S_{t_k} - K) + (q_{\max} - q_{\min})(S_{t_k} - K) \). ✓
When \( S_{t_k} \leq K \): \( q_{\min}(S_{t_k} - K) = q_{\min}(S_{t_k} - K) + 0 \). ✓

Summing and taking expectations:

$$\boxed{V_0 = \underbrace{q_{\min} \sum_{k=0}^{n-1} (F_{0,t_k} - K)}_{\text{Swap at volume } q_{\min}} + \underbrace{(q_{\max} - q_{\min}) \sum_{k=0}^{n-1} \mathbb{E}^Q[(S_{t_k} - K)^+]}_{\text{Strip of calls, volume } (q_{\max} - q_{\min})}}$$

The first term is a **forward swap** (sum of forwards minus strikes), which can be negative. The second term is a **strip of European calls**, always non-negative.

---

#### Q1.c — Alternative Decomposition (Swap + Puts)

**Restated question:** Using call-put parity, decompose as swap + strip of puts.

**Theorem used:** Call-put parity: \( (S - K)^+ = (S - K) + (K - S)^+ \).

**Solution:**

From call-put parity:

$$(S_{t_k} - K)^+ = (S_{t_k} - K) + (K - S_{t_k})^+$$

Substituting into the result of Q1.b:

$$V_0 = q_{\min} \sum_k (F_{0,t_k} - K) + (q_{\max} - q_{\min}) \sum_k \left[(F_{0,t_k} - K) + \mathbb{E}^Q[(K - S_{t_k})^+]\right]$$

$$= q_{\min} \sum_k (F_{0,t_k} - K) + (q_{\max} - q_{\min}) \sum_k (F_{0,t_k} - K) + (q_{\max} - q_{\min}) \sum_k \mathbb{E}^Q[(K - S_{t_k})^+]$$

$$\boxed{V_0 = \underbrace{q_{\max} \sum_{k=0}^{n-1} (F_{0,t_k} - K)}_{\text{Swap at volume } q_{\max}} + \underbrace{(q_{\max} - q_{\min}) \sum_{k=0}^{n-1} \mathbb{E}^Q[(K - S_{t_k})^+]}_{\text{Strip of puts, volume } (q_{\max} - q_{\min})}}$$

**Interpretation:** Equivalently, the contract holder commits to buying the full volume \( q_{\max} \) each day (a swap), but retains the right to reduce purchases by up to \( (q_{\max} - q_{\min}) \) on each day if prices are below the strike (a put option on each day — the right to "not buy" at a loss).

---

#### Q1.d — Hedging Strategy

**Restated question:** Propose a hedging strategy for the swing option.

**Solution:**

From the decomposition in Q1.b:

1. **Hedge the swap component:** Enter into a forward strip, buying \( q_{\min} \) units of each forward contract \( F_{0,t_k} \) for \( k = 0, \ldots, n-1 \). This perfectly hedges the linear component.

2. **Hedge the strip of calls:** For each call at date \( t_k \), compute the Black-Scholes delta \( \Delta_k = (q_{\max} - q_{\min}) \cdot \Phi(d_1(t_k)) \) and buy this volume of the forward contract with maturity \( t_k \). Rebalance dynamically as the forward curve moves.

**Total hedge:** Buy \( q_{\min} + (q_{\max} - q_{\min})\Phi(d_1(t_k)) \) units of forward for delivery at \( t_k \), for each \( k \).

**In the general case** (binding annual constraints), the hedge requires solving the dynamic programming problem and computing sensitivities of the value function with respect to forward prices.

---

#### Q1.e — Numerical Methods

**Restated question:** In the general case, name two numerical methods for valuing the swing option.

**Solution:**

1. **Optimal quantization** (Bally, Pagès, Printems):
   - Discretize the price process on an optimal grid (minimum L²-distortion quantization)
   - Build a transition probability tree
   - Solve the dynamic programming equation backward on the quantization grid
   - **Advantages**: deterministic (no simulation noise), allows fine sensitivity analysis, the quantization tree is computed once and reused
   - **Disadvantages**: complexity grows with state dimension, "model-driven" (must know the process distribution)

2. **Longstaff-Schwartz regression Monte Carlo**:
   - Simulate many price paths
   - At each step, regress continuation value on basis functions of the state variables
   - Optimize exercise decisions backward along each path
   - **Advantages**: flexible, handles high-dimensional state spaces, applicable to general processes
   - **Disadvantages**: stochastic (noisy), RAM-intensive, difficult sensitivity analysis, convergence depends on basis function choice

---

### Question 2 — Clewlow-Strickland: Full Derivation

> *Model: \( dF_{t,T}/F_{t,T} = \sigma e^{-\theta(T-t)} dW_t \), with \( \theta > 0 \), \( \sigma > 0 \).*

---

#### Q2.a — Solve the Forward SDE

**Restated question:** Fix T, apply Itô to \( \ln F_{t,T} \), solve the SDE.

**Theorem used:** Itô's formula for \( f(x) = \ln x \).

**Solution:**

With \( \sigma(t) := \sigma e^{-\theta(T-t)} \), the SDE is \( dF = F \cdot \sigma(t)\, dW_t \).

Itô applied to \( \ln F_{t,T} \):

$$d(\ln F_{t,T}) = \frac{1}{F} dF - \frac{1}{2F^2}(dF)^2 = \sigma(t)\, dW_t - \frac{1}{2}\sigma^2(t)\, dt$$

$$= \sigma e^{-\theta(T-t)}\, dW_t - \frac{\sigma^2}{2} e^{-2\theta(T-t)}\, dt$$

Integrating from 0 to \( t \):

$$\ln F_{t,T} = \ln F_{0,T} - \frac{\sigma^2}{2}\int_0^t e^{-2\theta(T-s)}\, ds + \sigma \int_0^t e^{-\theta(T-s)}\, dW_s$$

The deterministic integral:

$$\int_0^t e^{-2\theta(T-s)}\, ds = e^{-2\theta T}\int_0^t e^{2\theta s}\, ds = e^{-2\theta T} \cdot \frac{e^{2\theta t} - 1}{2\theta} = \frac{e^{-2\theta(T-t)} - e^{-2\theta T}}{2\theta}$$

Therefore:

$$\boxed{F_{t,T} = F_{0,T}\exp\left(-\frac{\sigma^2}{4\theta}\left(e^{-2\theta(T-t)} - e^{-2\theta T}\right) + \sigma\int_0^t e^{-\theta(T-s)}\, dW_s\right)}$$

**Verification:** \( F_{t,T} \) is log-normal, has no drift (Q-martingale), and \( F_{0,T} = F_{0,T} \). ✓

---

#### Q2.b — Expression of the Spot Price

**Restated question:** Deduce \( S_t = F_{t,t} \).

**Solution:**

Set \( T = t \) in the formula above:

$$\boxed{S_t = F_{0,t}\exp\left(-\frac{\sigma^2}{4\theta}\left(1 - e^{-2\theta t}\right) + \sigma\int_0^t e^{-\theta(t-s)}\, dW_s\right)}$$

This uses \( e^{-2\theta(t-t)} = 1 \) and \( e^{-2\theta t} = e^{-2\theta t} \).

---

#### Q2.c — Representation with Process X_t

**Restated question:** Show \( S_t = F_{0,t}\, e^{X_t - \frac{\sigma^2}{4\theta}(1-e^{-2\theta t})} \) for a process \( X_t \) to be identified.

**Solution:**

Define:

$$\boxed{X_t = \sigma \int_0^t e^{-\theta(t-s)}\, dW_s}$$

This is the stochastic integral appearing in the expression for \( S_t \), and:

$$S_t = F_{0,t}\, \exp\left(X_t - \frac{\sigma^2}{4\theta}(1 - e^{-2\theta t})\right)$$

**Properties of \( X_t \):**
- \( X_0 = 0 \)
- \( \mathbb{E}^Q[X_t] = 0 \) (Itô integral)
- \( \mathrm{Var}(X_t) = \sigma^2 \int_0^t e^{-2\theta(t-s)}\, ds = \frac{\sigma^2}{2\theta}(1 - e^{-2\theta t}) \)

Note that \( \frac{\sigma^2}{4\theta}(1-e^{-2\theta t}) = \frac{1}{2}\mathrm{Var}(X_t) \), so:

$$S_t = F_{0,t}\, e^{X_t - \frac{1}{2}\mathrm{Var}(X_t)}$$

This is the standard exponential martingale form, confirming \( \mathbb{E}^Q[S_t] = F_{0,t} \).

By differentiating via the stochastic Leibniz rule:

$$dX_t = -\theta X_t\, dt + \sigma\, dW_t$$

\( X_t \) is an **Ornstein-Uhlenbeck process** starting at 0, with mean-reversion speed \( \theta \), long-run mean 0, and volatility \( \sigma \).

---

#### Q2.d — SDE for the Spot Process

**Restated question:** Prove that \( dS_t / S_t = \theta(\mu(t) - \ln S_t)\, dt + \sigma\, dW_t \) and identify \( \mu(t) \).

**Theorem used:** Itô's formula, chain rule for stochastic differentials.

**Solution:**

Let \( f(t) = \ln F_{0,t} \). From Q2.c:

$$\ln S_t = f(t) + X_t - \frac{\sigma^2}{4\theta}(1 - e^{-2\theta t}) =: g(t, X_t)$$

**Step 1: Differentiate.**

$$d(\ln S_t) = f'(t)\, dt + dX_t + \frac{\sigma^2}{2}e^{-2\theta t}(-1)\, dt$$

Wait: \( \frac{d}{dt}\left[-\frac{\sigma^2}{4\theta}(1-e^{-2\theta t})\right] = -\frac{\sigma^2}{4\theta} \cdot 2\theta e^{-2\theta t} = -\frac{\sigma^2}{2}e^{-2\theta t} \).

So:

$$d(\ln S_t) = f'(t)\, dt - \frac{\sigma^2}{2}e^{-2\theta t}\, dt + dX_t$$

$$= f'(t)\, dt - \frac{\sigma^2}{2}e^{-2\theta t}\, dt - \theta X_t\, dt + \sigma\, dW_t$$

**Step 2: Express \( X_t \) in terms of \( \ln S_t \).**

$$X_t = \ln S_t - f(t) + \frac{\sigma^2}{4\theta}(1 - e^{-2\theta t})$$

**Step 3: Substitute.**

$$d(\ln S_t) = \left[f'(t) - \frac{\sigma^2}{2}e^{-2\theta t} - \theta\left(\ln S_t - f(t) + \frac{\sigma^2}{4\theta}(1 - e^{-2\theta t})\right)\right] dt + \sigma\, dW_t$$

Expanding:

$$= \left[f'(t) - \frac{\sigma^2}{2}e^{-2\theta t} - \theta\ln S_t + \theta f(t) - \frac{\sigma^2}{4}(1 - e^{-2\theta t})\right] dt + \sigma\, dW_t$$

$$= \left[f'(t) + \theta f(t) - \frac{\sigma^2}{4} - \frac{\sigma^2}{4}e^{-2\theta t} - \theta\ln S_t\right] dt + \sigma\, dW_t$$

**Step 4: Convert to \( dS_t / S_t \) using Itô.**

Since \( S_t = e^{\ln S_t} \), by Itô: \( dS_t / S_t = d(\ln S_t) + \frac{1}{2}\sigma^2\, dt \).

$$\frac{dS_t}{S_t} = \left[f'(t) + \theta f(t) + \frac{\sigma^2}{4}(1 - e^{-2\theta t}) - \theta\ln S_t\right] dt + \sigma\, dW_t$$

$$= \theta\left[\frac{f'(t)}{\theta} + f(t) + \frac{\sigma^2}{4\theta}(1 - e^{-2\theta t}) - \ln S_t\right] dt + \sigma\, dW_t$$

$$\boxed{\frac{dS_t}{S_t} = \theta\big(\mu(t) - \ln S_t\big)\, dt + \sigma\, dW_t}$$

where:

$$\boxed{\mu(t) = \ln F_{0,t} + \frac{1}{\theta}\frac{d}{dt}\big[\ln F_{0,t}\big] + \frac{\sigma^2}{4\theta}\left(1 - e^{-2\theta t}\right)}$$

---

#### Q2.e — Interpretation

**Restated question:** Discuss the dynamics. Is this pertinent for energy prices? Limitations?

**Solution:**

**Nature of the dynamics:**

The SDE \( dS_t / S_t = \theta(\mu(t) - \ln S_t)\, dt + \sigma\, dW_t \) describes a **mean-reverting log-normal process** (exponential OU). In log-prices:

$$d(\ln S_t) \approx \theta(\mu(t) - \ln S_t)\, dt + \sigma\, dW_t$$

(ignoring the Itô correction, which is absorbed into \( \mu(t) \)). Log-prices revert toward the time-varying level \( \mu(t) \) with speed \( \theta \).

**Pertinence for energy prices:**

1. **Mean-reversion**: Energy prices are economically mean-reverting (supply/demand adjustment). The model captures this with parameter \( \theta \). ✓
2. **Calibration to forward curve**: The function \( \mu(t) \) is determined by the initial forward curve \( F_{0,t} \), ensuring perfect calibration. ✓
3. **Samuelson effect**: Volatility of forwards decays with maturity, consistent with empirical observations. ✓
4. **Log-normality**: Ensures positive prices (natural for oil, gas). ✓

**Limitations:**

1. **No jumps or spikes**: Energy markets (especially electricity) exhibit sudden price spikes that a diffusion model cannot capture.
2. **Single factor**: All forward curve movements are perfectly correlated (parallel shifts with exponential decay). Cannot capture independent movements of the short end vs. long end.
3. **Constant volatility parameter σ**: In reality, volatility varies with price level (leverage effect) and over time (stochastic volatility).
4. **No seasonality in volatility**: The model has no mechanism for different volatility in winter vs. summer.
5. **Symmetric returns**: Log-normal returns are symmetric, but energy returns often have positive skewness (right-tail spikes).

---

### Question 3 — Modified Spot Model for Electricity Price Spikes

> *Define \( \tilde{S}_t = f_\alpha(\ln S_t) \) if \( 1 + \alpha \ln S_t > \varepsilon \), with \( f_\alpha(x) = (1 + \alpha x)^{1/\alpha} \).*

---

#### Q3.a — Merit Order

**Restated question:** Recall the concept of merit order.

**Solution:**

The **merit order** is the principle by which electricity generation units are dispatched in order of ascending **marginal cost** to meet demand:

1. Production units are ranked from cheapest to most expensive marginal cost:
   - Renewables (wind, solar): marginal cost ≈ 0
   - Nuclear: marginal cost ≈ 5-15 €/MWh
   - Hydro (run-of-river): marginal cost ≈ 10-20 €/MWh
   - Coal/lignite: marginal cost ≈ 40-80 €/MWh (including CO₂)
   - Gas CCGT: marginal cost ≈ 50-100 €/MWh
   - Oil/gas peakers: marginal cost ≈ 100-300+ €/MWh

2. The grid operator dispatches units starting from the cheapest until total supply meets demand.

3. The **market clearing price** (spot price) equals the **marginal cost of the last unit dispatched** (the "marginal unit").

4. All dispatched units receive this same price (uniform pricing), so infra-marginal units earn rents.

This creates a **supply curve that is convex and steepens at high demand levels**, because the transition from mid-merit (coal, gas) to peaking units involves a sharp increase in marginal cost.

---

#### Q3.b — Why Price Spikes Occur

**Restated question:** Explain why the day-ahead electricity market can produce price spikes.

**Solution:**

Price spikes arise when **demand approaches or exceeds available generation capacity**. In this regime:

1. The merit order supply curve becomes **nearly vertical** — each additional MW of demand requires dispatching increasingly expensive peaking units.

2. A small increase in demand (e.g., from a cold snap) or decrease in supply (e.g., unplanned nuclear outage) causes the market clearing point to jump to a much higher price.

3. At the extreme, if demand exceeds available capacity, the price must rise to the **Value of Lost Load (VOLL)**, which can be several thousand €/MWh (representing the cost to consumers of not being served).

**Example conditions for price spikes:**
- Very cold winter morning (high heating demand)
- Low nuclear availability (corrosion issues, as in France 2022)
- Low wind production
- Reduced cross-border import capacity
- Demand-response mechanisms unavailable (e.g., outside winter period)

As seen in the CRE analysis of April 4, 2022, the **combination of simultaneous adverse factors** can push the operating point into the extreme steep portion of the merit order, producing a spike to ~3000 €/MWh.

---

#### Q3.c — How the α < 0 Model Captures Spikes

**Restated question:** For \( \alpha < 0 \), explain how \( \tilde{S}_t = (1 + \alpha \ln S_t)^{1/\alpha} \) models price spikes.

**Mathematical principle:** Nonlinear transformation of a diffusion process to create heavy tails / explosive behavior.

**Solution:**

For \( \alpha < 0 \), write \( \alpha = -|\alpha| \), so:

$$\tilde{S}_t = (1 - |\alpha| \ln S_t)^{-1/|\alpha|}$$

As \( \ln S_t \to 1/|\alpha| \) from below (i.e., \( S_t \to e^{1/|\alpha|} \)), we have:

$$1 - |\alpha| \ln S_t \to 0^+ \implies \tilde{S}_t \to +\infty$$

The function \( f_\alpha \) creates a **vertical asymptote** at \( \ln S_t = 1/|\alpha| \). This means:

1. For moderate values of \( S_t \) (far from the singularity), \( \tilde{S}_t \approx e^{\ln S_t} = S_t \) (since \( f_0(x) = e^x \) corresponds to the standard log-normal model).

2. As the underlying factor \( \ln S_t \) approaches \( 1/|\alpha| \), the **modified price \( \tilde{S}_t \) explodes** — it produces a spike even though the underlying log-price process \( \ln S_t \) varies smoothly.

**Economic interpretation — connection to merit order:**

The parameter \( \alpha < 0 \) mimics the **convex, steepening supply curve** of the electricity market:
- When the underlying state variable \( \ln S_t \) is moderate (ample supply margin), the price behaves normally.
- When \( \ln S_t \) approaches the critical level (demand approaching available capacity), the price spikes violently — just like the merit order curve becoming vertical.

The threshold \( \varepsilon > 0 \) and the cap \( \varepsilon^{1/\alpha} \) prevent actual divergence, bounding the maximum price, which is realistic (markets have price caps or physical limits).

The smaller \( |\alpha| \), the more explosive the behavior (steeper supply curve at high demand). As \( \alpha \to 0^- \), the model converges to the standard log-normal model \( \tilde{S}_t = S_t \).

---

## Exam 2025 (Marchés des Énergies)

### Question 1 — Negative Prices on Electricity Markets

> *Figure 1 shows the number of negative-price hours on major European electricity markets between 2016 and 2024.*

---

#### Q1.a — Merit Order and Negative Price Formation

**Restated question:** Explain the merit order in detail and under what circumstances negative spot prices can form.

**Solution:**

**Merit order** (see Exam 2024, Q3.a for the definition). The key additional concept for negative prices:

**Negative prices arise when supply exceeds demand at zero price.** This can happen because:

1. **Renewable generators with subsidies (feed-in tariffs):** Wind and solar farms with guaranteed feed-in tariffs earn revenue regardless of market price. They have negative effective marginal costs (they lose money only if the price goes below -subsidy level). They therefore continue producing even at negative prices.

2. **Nuclear and thermal baseload rigidity:** Nuclear plants cannot easily shut down and restart (thermal stress, safety procedures). Shutting down for a few hours and restarting is technically infeasible or extremely costly. They may prefer to pay to produce (accept negative prices) rather than incur shutdown/restart costs.

3. **Demand is low:** Weekends, holidays, mild weather, nighttime → minimum demand, while baseload generation and renewables continue producing.

4. **At negative prices, some consumers (flexible loads, storage, pumped hydro) increase consumption**, but if the surplus is too large, prices must become sufficiently negative to clear the market.

**Negative price formation mechanism:** When the sum of renewable production + inflexible baseload exceeds demand + storage capacity + export capacity, the price must turn negative to incentivize:
- Flexible generators to shut down (those that can)
- Storage/pumped hydro to absorb excess
- Exports to neighboring markets
- Some renewable generators to curtail (if subsidy structure allows)

---

#### Q1.b — Increase in Negative-Price Hours

**Restated question:** Explain the significant increase in negative-price hours between 2016 and 2024.

**Solution:**

The primary driver is the **rapid growth of renewable energy capacity**, especially wind and solar:

1. **Installed renewable capacity has grown dramatically** across Europe (EU target: 42.5% renewables by 2030). Solar capacity alone has roughly tripled in many European markets between 2016 and 2024.

2. **Intermittent renewables with near-zero marginal cost** displace conventional generation in the merit order. During periods of high renewable production (sunny midday, windy nights), the "must-run" supply (renewables + nuclear baseload) increasingly exceeds demand.

3. **Subsidy structures (feed-in tariffs, contracts for difference)** insulate renewable generators from market prices, meaning they produce regardless of whether the price is negative.

4. **Insufficient flexibility:** Grid-scale storage (batteries, pumped hydro), demand response, and cross-border interconnection have not grown as fast as renewable capacity, so the system cannot absorb surpluses as efficiently.

5. **Phase-out of flexible conventional capacity:** As coal and gas plants are retired (due to climate policies and economics), the system loses flexible generation that could previously have been shut down during surplus periods.

The trend is structural and expected to continue as renewable penetration increases, until storage and demand flexibility catch up.

---

#### Q1.c — Country Differences in Negative Price Exposure

**Restated question:** Explain why some European countries are more exposed to negative prices than others.

**Solution:**

Several factors differentiate countries:

1. **Renewable penetration level:**
   - **Germany**: very high wind + solar penetration → most exposed to negative prices. Combines large renewable fleet with significant baseload (lignite historically, though declining).
   - **Spain, Portugal**: high solar penetration → negative prices during sunny midday hours.
   - **France**: moderate renewable penetration but large inflexible nuclear fleet → negative prices when nuclear + renewables exceed demand (especially in mild seasons, spring/fall weekends).
   - **Nordic countries**: high hydro (flexible!) → can absorb surpluses by reducing hydro output or pumping, so fewer negative prices despite high renewable share.

2. **Generation mix flexibility:**
   - Countries with **large hydro resources** (Norway, Sweden, Switzerland, Austria) have natural storage and flexibility → fewer negative prices.
   - Countries with **nuclear-dominated** generation (France) have limited downward flexibility → more exposed.
   - Countries with **gas-dominated** generation (UK, Italy) have flexible mid-merit → can adjust more easily.

3. **Interconnection capacity:**
   - Well-interconnected countries can export surpluses to neighbors → fewer negative prices.
   - Poorly interconnected or island systems (UK to some degree, Iberian peninsula historically) face more extreme prices.

4. **Storage capacity:**
   - Countries with pumped hydro storage (Austria, Switzerland, Norway) can absorb excess → fewer negative prices.
   - Countries investing in batteries (Germany, UK) will reduce future negative price exposure.

5. **Market design and subsidy structure:**
   - Markets where renewables receive feed-in tariffs (rather than merchant exposure) generate more negative prices because producers don't curtail voluntarily.
   - Markets with effective demand-response mechanisms reduce negative price episodes.

---

### Question 2 — Linear Hedging of Non-Flexible Production Assets

> *Given: \( \mathbb{E}[F_{t,T}] = F_{0,T} \) and \( F(t, T_1, T_2) = \frac{1}{T_2 - T_1}\int_{T_1}^{T_2} F_{t,s}\, ds \). Producer wants to secure sales over \( [T_1, T_2] \).*

---

#### Q2.a — Linear Hedging Strategy

**Restated question:** Recall the linear hedging strategy from the course.

**Solution:**

The **linear hedging strategy** consists of progressively selling forward the production over a pre-defined hedging window \( [0, T_1] \), rather than selling it all at once or waiting to sell on the spot market.

Specifically, at each time \( t \in [0, T_1] \), the producer sells a fraction \( \frac{dt}{T_1} \) of total production \( P \) at the prevailing period forward price \( F(t, T_1, T_2) \).

The total hedged volume grows linearly from 0 (at \( t = 0 \)) to \( P \) (at \( t = T_1 \)):
- Hedged volume at time \( t \): \( \frac{t}{T_1} \cdot P \)
- Unhedged (residual) volume at time \( t \): \( \left(1 - \frac{t}{T_1}\right) \cdot P \)

**Revenue from the strategy:**

$$G_{\text{linear}} = \int_0^{T_1} \frac{P}{T_1} \cdot F(t, T_1, T_2)\, dt$$

The hedged portion earns forward prices locked in at different times \( t \); the unhedged portion (if any remains) would be sold at spot.

In the version where all production is fully hedged by \( T_1 \):

$$G_{\text{linear}} = P \cdot \frac{1}{T_1} \int_0^{T_1} F(t, T_1, T_2)\, dt$$

---

#### Q2.b — Expected Gain Equivalence

**Restated question:** Show that the expected gain of the linear strategy equals that of selling everything on the spot market.

**Theorem used:** Martingale property of forward prices under Q.

**Assumption:** \( \mathbb{E}[F_{t,T}] = F_{0,T} \) for all \( t \leq T \) (forward prices are martingales).

**Solution:**

**Spot strategy gain:**

$$G_{\text{spot}} = P \cdot \frac{1}{T_2 - T_1}\int_{T_1}^{T_2} S_t\, dt = P \cdot \frac{1}{T_2 - T_1}\int_{T_1}^{T_2} F_{t,t}\, dt$$

Expected value:

$$\mathbb{E}[G_{\text{spot}}] = P \cdot \frac{1}{T_2 - T_1}\int_{T_1}^{T_2} \mathbb{E}[S_t]\, dt = P \cdot \frac{1}{T_2 - T_1}\int_{T_1}^{T_2} F_{0,t}\, dt = P \cdot F(0, T_1, T_2)$$

**Linear hedging strategy gain:**

$$G_{\text{linear}} = \frac{P}{T_1}\int_0^{T_1} F(t, T_1, T_2)\, dt$$

Expected value:

$$\mathbb{E}[G_{\text{linear}}] = \frac{P}{T_1}\int_0^{T_1} \mathbb{E}[F(t, T_1, T_2)]\, dt$$

By the martingale property: \( \mathbb{E}[F(t, T_1, T_2)] = F(0, T_1, T_2) \) for all \( t \leq T_1 \).

Therefore:

$$\mathbb{E}[G_{\text{linear}}] = \frac{P}{T_1}\int_0^{T_1} F(0, T_1, T_2)\, dt = P \cdot F(0, T_1, T_2)$$

$$\boxed{\mathbb{E}[G_{\text{linear}}] = \mathbb{E}[G_{\text{spot}}] = P \cdot F(0, T_1, T_2)}$$

The two strategies have the **same expected gain**. This is a direct consequence of the martingale property of forward prices.

---

#### Q2.c — Risk Comparison

**Restated question:** How do the risks of the two strategies compare?

**Solution:**

Although both strategies have the same expected gain, their **risk profiles differ significantly**:

**Spot strategy (no hedge):**
- Full exposure to price volatility over the delivery period \( [T_1, T_2] \)
- Revenue is random: \( G_{\text{spot}} = P \cdot \bar{S}_{[T_1,T_2]} \)
- High variance: \( \mathrm{Var}(G_{\text{spot}}) \) depends on the full volatility of the spot over the delivery period
- The producer bears all market risk

**Linear hedging strategy:**
- Revenue is progressively locked in as forwards are sold over \( [0, T_1] \)
- Revenue: \( G_{\text{linear}} = \frac{P}{T_1}\int_0^{T_1} F(t, T_1, T_2)\, dt \) — an average of forward prices observed over the hedging window
- **Lower variance** than the spot strategy because:
  1. Forward prices are less volatile than spot prices (Samuelson effect: the period forward \( F(t, T_1, T_2) \) integrates over multiple maturities, smoothing out volatility)
  2. Averaging over \( [0, T_1] \) further reduces variance (law of large numbers / averaging effect)
  3. As the hedging window \( T_1 \) increases, the average becomes smoother and variance decreases

- At the extreme: if the producer sells **everything at once** at \( t = 0 \), the gain is deterministic: \( G = P \cdot F(0, T_1, T_2) \), zero variance (perfect hedge, but no opportunity to benefit from favorable price movements).

**Summary:**

| Strategy | Expected Gain | Risk (Variance) |
|----------|--------------|----------------|
| Pure spot (no hedge) | \( P \cdot F(0, T_1, T_2) \) | **Highest** |
| Linear hedging | \( P \cdot F(0, T_1, T_2) \) | **Intermediate** (decreasing in \( T_1 \)) |
| Static hedge at \( t=0 \) | \( P \cdot F(0, T_1, T_2) \) | **Zero** |

The linear strategy offers a **risk-return tradeoff**: same expected gain as pure spot, but significantly lower risk (though not zero). It is a pragmatic middle ground between full speculation (spot) and full hedging (static forward sale), commonly used by energy producers for its simplicity and robustness.

---

### Question 3 — Bachelier Model for Spread Option Valuation

> *Two assets: \( dS_t^1 = \mu_{S^1} dt + \sigma_1 dW_t^1 \), \( dS_t^2 = \mu_{S^2} dt + \sigma_2 dW_t^2 \), with \( \mathrm{Corr}(W^1, W^2) = \rho \). Define \( S_t = \alpha_2 S_t^2 - \alpha_1 S_t^1 \).*

---

#### Q3.a — SDE for the Spread Process

**Restated question:** Show \( dS_t = \mu_S\, dt + \sigma\, dW_t \) for a standard BM \( W \) and identify \( \sigma \).

**Theorem used:** Linearity of stochastic integrals, Lévy characterization of Brownian motion.

**Solution:**

By linearity:

$$dS_t = \alpha_2\, dS_t^2 - \alpha_1\, dS_t^1 = (\alpha_2 \mu_{S^2} - \alpha_1 \mu_{S^1})\, dt + (\alpha_2 \sigma_2\, dW_t^2 - \alpha_1 \sigma_1\, dW_t^1)$$

Let \( \mu_S = \alpha_2 \mu_{S^2} - \alpha_1 \mu_{S^1} \) and define:

$$M_t = \alpha_2 \sigma_2 W_t^2 - \alpha_1 \sigma_1 W_t^1$$

\( M_t \) is a continuous martingale with quadratic variation:

$$\langle M \rangle_t = \alpha_2^2 \sigma_2^2 t + \alpha_1^2 \sigma_1^2 t - 2\alpha_1 \alpha_2 \sigma_1 \sigma_2 \rho\, t = \sigma^2 t$$

where:

$$\boxed{\sigma = \sqrt{\alpha_1^2 \sigma_1^2 + \alpha_2^2 \sigma_2^2 - 2\alpha_1 \alpha_2 \rho \sigma_1 \sigma_2}}$$

By **Lévy's characterization theorem**, \( W_t := M_t / \sigma \) is a standard Brownian motion, and:

$$\boxed{dS_t = \mu_S\, dt + \sigma\, dW_t}$$

---

#### Q3.b — Gaussian Distribution of S_t

**Restated question:** Show that \( S_t \) has a Gaussian distribution.

**Solution:**

The SDE \( dS_t = \mu_S\, dt + \sigma\, dW_t \) is an **arithmetic Brownian motion** with explicit solution:

$$S_t = S_0 + \mu_S t + \sigma W_t$$

Since \( W_t \sim \mathcal{N}(0, t) \), the random variable \( S_t \) is a **linear (affine) transformation of a Gaussian**, hence Gaussian:

$$\boxed{S_t \sim \mathcal{N}\left(S_0 + \mu_S t,\; \sigma^2 t\right)}$$

where:
- Mean: \( \mathbb{E}[S_t] = S_0 + \mu_S t = (\alpha_2 S_0^2 - \alpha_1 S_0^1) + (\alpha_2 \mu_{S^2} - \alpha_1 \mu_{S^1})t \)
- Variance: \( \mathrm{Var}(S_t) = \sigma^2 t = (\alpha_1^2 \sigma_1^2 + \alpha_2^2 \sigma_2^2 - 2\alpha_1\alpha_2\rho\sigma_1\sigma_2)\, t \)

---

#### Q3.c — Bachelier Formula for the Spread Option

**Restated question:** Derive a closed-form price for \( (S_T^2 - S_T^1 - K)^+ \) where \( T \) is the exercise date and \( K \) the strike.

**Theorem used:** Risk-neutral pricing with Gaussian (normal) underlying — Bachelier (1900) formula.

**Assumptions:** We work under Q (risk-neutral measure). Under Q, \( \mu_S = 0 \) (since both \( S^1 \) and \( S^2 \) are forward prices or martingales under Q when the underlyings are futures). Set \( \alpha_1 = \alpha_2 = 1 \).

**Solution:**

Under Q, the spread \( S_T = S_T^2 - S_T^1 \sim \mathcal{N}(S_0, \sigma^2 T) \) where \( S_0 = S_0^2 - S_0^1 \).

The option price is:

$$C = \mathbb{E}^Q[(S_T - K)^+]$$

Let \( m = S_0 \) (= \( \mathbb{E}^Q[S_T] \) under Q with zero drift), \( \Sigma = \sigma\sqrt{T} \), and \( d = \frac{m - K}{\Sigma} \).

Using the standard Gaussian integral:

$$\mathbb{E}[(Z - a)^+] = \mathbb{E}[Z \cdot \mathbf{1}_{Z > a}] - a \cdot \mathbb{P}(Z > a)$$

where \( Z \sim \mathcal{N}(m, \Sigma^2) \). Setting \( Z = m + \Sigma \xi \) with \( \xi \sim \mathcal{N}(0,1) \):

$$\mathbb{E}[(Z - a)^+] = (m-a)\Phi\left(\frac{m-a}{\Sigma}\right) + \Sigma\,\varphi\left(\frac{m-a}{\Sigma}\right)$$

Therefore:

$$\boxed{C = (S_0 - K)\,\Phi(d) + \sigma\sqrt{T}\,\varphi(d), \quad d = \frac{S_0 - K}{\sigma\sqrt{T}}}$$

where:
- \( \Phi \) = standard normal CDF
- \( \varphi \) = standard normal PDF
- \( S_0 = S_0^2 - S_0^1 \) (initial spread)
- \( \sigma = \sqrt{\sigma_1^2 + \sigma_2^2 - 2\rho\sigma_1\sigma_2} \) (spread volatility)

This is the **Bachelier (normal) call formula**.

---

#### Q3.d — Comparison with Log-Normal Approach

**Restated question:** Compare advantages and disadvantages of Bachelier vs. log-normal models for spread options.

**Solution:**

**Bachelier (Normal) Model — Advantages:**

1. **Closed-form for spread options with non-zero strike.** The spread \( S^2 - S^1 \) is modeled directly as a Gaussian process, yielding an exact formula for \( (S^2 - S^1 - K)^+ \) for any \( K \).
2. **No correlation approximation needed.** The spread is a single Gaussian process with a well-defined volatility \( \sigma \).
3. **Handles negative values naturally.** Spreads (e.g., spark spread = electricity - gas/efficiency) can be negative, which the Gaussian model handles correctly.
4. **Simple and fast.** Closed-form, no numerical integration needed.

**Bachelier (Normal) Model — Disadvantages:**

1. **Individual prices can become negative.** The arithmetic BM dynamics allow \( S_t^i < 0 \), which is unrealistic for most commodity prices (though less problematic for electricity, which can have negative prices).
2. **Constant absolute volatility.** The model assumes the same absolute price fluctuation regardless of the level — unrealistic for commodities where volatility tends to scale with price.
3. **No multiplicative dynamics.** Cannot capture the percentage-return behavior typical of many financial prices.
4. **Poor calibration to individual asset options.** Cannot simultaneously price vanilla options on the individual assets (which require log-normal or similar models) and spread options.

**Log-Normal Model (Margrabe / Kirk) — Advantages:**

1. **Individual assets are log-normal** — positive prices guaranteed, percentage volatility is realistic.
2. **Well-calibrated to vanilla options** on each individual asset.
3. **Margrabe formula for \( K = 0 \)** is exact and closed-form.

**Log-Normal Model — Disadvantages:**

1. **No exact formula for \( K \neq 0 \).** The difference of two log-normals is not log-normal. Must use approximations (Kirk, Bjerksund-Stensland) or numerical methods.
2. **Correlation is a critical and hard-to-estimate parameter.** Small changes in \( \rho \) can have large effects on spread option prices.
3. **Cannot produce negative spreads** in some parameterizations, which is unrealistic for energy spreads.

**Conclusion:** The Bachelier model is often preferred for spread options in energy markets because the spread itself (not the individual assets) is the economically relevant variable, and it can be negative. The log-normal model is preferred when individual asset behavior matters or when calibrating to vanilla option markets.

---

# PART 3 — WHAT YOU MUST KNOW MASTER SHEET

---

## A) Core Definitions

| # | Concept | Definition | Key Formula |
|---|---------|------------|-------------|
| 1 | **Spot dynamics** | Price for immediate delivery. In the CS model: mean-reverting log-normal under Q. | \( dS_t/S_t = \theta(\mu(t) - \ln S_t)dt + \sigma dW_t \) |
| 2 | **Forward price** | Price agreed today for future delivery. No cash flow at inception. Martingale under Q. | \( F_{0,T} = \mathbb{E}^Q[S_T] \) |
| 3 | **Convenience yield** | Non-monetary benefit from physical inventory holding. Shadow price of storage constraints. | \( F_{0,T} = S_0 e^{(r+c-\delta)T} \) |
| 4 | **Storage cost** | Cost of physically holding the commodity (rent, insurance, degradation). | Part of cost of carry: \( r + c - \delta \) |
| 5 | **Risk premium** | Difference between forward and expected future spot under P. Compensation for bearing risk. | \( \mathrm{RP} = F_{0,T} - \mathbb{E}^{\mathbb{P}}[S_T] \) |
| 6 | **Backwardation** | Forward curve slopes downward. Low inventory, high convenience yield, near-term scarcity. | \( F_{0,T_1} > F_{0,T_2} \) for \( T_1 < T_2 \) |
| 7 | **Contango** | Forward curve slopes upward. Ample inventory, low convenience yield, cost of carry dominates. | \( F_{0,T_1} < F_{0,T_2} \) for \( T_1 < T_2 \) |

## B) Core Theorems

| # | Theorem | Statement | Application |
|---|---------|-----------|-------------|
| 1 | **No-arbitrage forward pricing** | \( F_{0,T} = S_0 e^{(r+c-\delta)T} \) for storable commodities | Links spot to forward via cost of carry |
| 2 | **Forward = Q-martingale** | \( \mathbb{E}^Q[F_{T,T} \mid \mathcal{F}_t] = F_{t,T} \), hence \( F_{0,T} = \mathbb{E}^Q[S_T] \) | Foundation of all forward-based pricing |
| 3 | **Feynman-Kac** | Links PDE \( \partial_t u + \mathcal{L}u = 0 \) to \( u(t,x) = \mathbb{E}^Q[g(X_T) \mid X_t = x] \) | Converts pricing PDE to expectation |
| 4 | **Affine transform** | \( \mathbb{E}[e^{\gamma X_T} \mid X_t] = e^{A(t,T) + B(t,T)X_t} \) for affine \( X \) | Closed-form for log-normal forwards |
| 5 | **Itô's formula** | \( df = (\partial_t f + \mu \partial_x f + \frac{1}{2}\sigma^2 \partial_{xx} f)dt + \sigma \partial_x f\, dW \) | Derives SDE from function of process |
| 6 | **Girsanov** | \( dW^Q = dW^P + \lambda\, dt \); changes drift, preserves volatility | P → Q measure change |
| 7 | **Margrabe** | \( \mathbb{E}^Q[(A_1 - A_2)^+] = A_1(0)\Phi(d_1) - A_2(0)\Phi(d_2) \) for log-normal \( A_i \) | Exchange/spread options at \( K=0 \) |
| 8 | **Bachelier** | \( C = (m-K)\Phi(d) + \sigma\sqrt{T}\varphi(d) \) for Gaussian underlying | Spread options with non-zero \( K \) |

## C) Structural Methods

### C.1 Change of Measure in Commodity Models

- Under P: \( dS/S = (\text{real drift}) dt + \sigma dW^P \)
- Under Q: drift becomes risk-neutral (determined by forward curve)
- The convenience yield adjustment enters the drift: \( \mu^Q = r + c - \delta \) vs. \( \mu^P = r + c - \delta + \lambda\sigma \)
- **Always state which measure you are working under.** This is the single most important point.

### C.2 Deriving Forward Curve from Spot Model

Given spot dynamics \( dS_t = \ldots \), the forward price is:

$$F_{t,T} = \mathbb{E}^Q[S_T \mid \mathcal{F}_t]$$

For the exponential OU spot: \( \ln S_T = e^{-\theta(T-t)}\ln S_t + (1 - e^{-\theta(T-t)})\mu^* + \text{Gaussian noise} \), so:

$$F_{t,T} = \exp\left(e^{-\theta(T-t)}\ln S_t + \text{deterministic terms from } \mu \text{ and } \sigma\right)$$

### C.3 Deriving Spot from Forward Model

Given \( dF_{t,T}/F_{t,T} = \sigma(t,T) dW_t \), solve for \( F_{t,T} \), then set \( T = t \) to get \( S_t = F_{t,t} \).

### C.4 Solving OU-Based Models

For \( dX = -\theta X\, dt + \sigma\, dW \):
1. Solution: \( X_t = X_0 e^{-\theta t} + \sigma \int_0^t e^{-\theta(t-s)} dW_s \)
2. Distribution: \( X_t \sim \mathcal{N}(X_0 e^{-\theta t}, \frac{\sigma^2}{2\theta}(1-e^{-2\theta t})) \)
3. All integrals involving \( X \) are Gaussian → compute by mean + variance

### C.5 Handling Two-Factor Models

For \( dF/F = \sigma_1 e^{-\theta_1(T-t)} dW^1 + \sigma_2 e^{-\theta_2(T-t)} dW^2 \):
- Forwards at different maturities are imperfectly correlated
- Spread volatility depends on both factors
- Calibration requires fitting the full volatility/correlation surface

## D) Typical Exam Patterns

| Pattern | What To Do |
|---------|------------|
| **Derive forward price from spot SDE** | Compute \( \mathbb{E}^Q[S_T \mid \mathcal{F}_t] \) using log-normal / Gaussian properties |
| **Show affine structure** | Write \( \ln F \) as linear in state variables, identify \( A(t,T) \) and \( B(t,T) \) |
| **Compute expectation of OU integral** | Use Gaussian property: mean = 0, variance = \( \sigma^2/(2\theta)(1-e^{-2\theta t}) \) |
| **Compare backwardation vs contango** | Check sign of \( F_{0,T_2} - F_{0,T_1} \); relate to inventory/convenience yield |
| **Interpret parameters economically** | \( \theta \) = mean-reversion speed (market adjustment), \( \sigma \) = price uncertainty |
| **Compute variance term structure** | \( v^2(T) = \sigma^2/(2\theta)(1-e^{-2\theta T}) \); plot vs \( T \); discuss Samuelson |
| **Price a strip of calls** | Use \( \int C_{\text{BS}}(F_{0,t}, K, v(t)) dt \) with log-normal \( S_t \) |
| **Price a spread option** | Margrabe if \( K=0 \) (log-normal), Bachelier if \( K \neq 0 \) (normal), or Kirk approximation |
| **Value a swing option** | Set up dynamic programming, identify state variables, cite numerical methods |

## E) What Almost Always Gets Tested

1. **Mean-reverting processes**: OU solution, variance, distribution. Know the formulas cold.
2. **Risk-neutral vs. physical drift**: State the measure. Forward = Q-martingale. Risk premium = difference.
3. **Forward curve formula**: \( F_{t,T} \) from the Clewlow-Strickland model (Proposition 5 above).
4. **Economic interpretation of parameters**: \( \theta \) (mean-reversion → supply/demand adjustment speed), \( \sigma \) (price uncertainty), \( \mu(t) \) (equilibrium level from forward curve).
5. **Affine exponential solutions**: \( \mathbb{E}[e^{\gamma X_T}] \) for OU process.
6. **Merit order**: definition, convexity of supply curve, price spikes, negative prices.
7. **Swing options / storage / spreads**: connection between financial options and physical assets.

## F) What To Write To Get Full Points

1. **Always state the measure.** "Under Q, ...", "Under P, ...". Every expectation, every SDE.
2. **Explicitly justify the martingale property.** "Since F(t,T) is a Q-martingale (no-arbitrage), its expectation under Q is F(0,T)."
3. **Clearly separate economic intuition from mathematics.** After the computation, always add: "Economically, this means..."
4. **Write the generator before the PDE.** For a diffusion \( dX = \mu dt + \sigma dW \), the generator is \( \mathcal{L} = \mu \partial_x + \frac{1}{2}\sigma^2 \partial_{xx} \). The pricing PDE is \( \partial_t u + \mathcal{L}u - ru = 0 \).
5. **State assumptions.** Integrability (justifies Fubini), adaptedness (justifies Itô integral is a martingale), etc.
6. **Show intermediate steps.** Don't skip from the SDE to the final answer. Show the Itô application, the integration, the substitution.
7. **Verify your answer.** Check dimensions, check limits (\( \theta \to 0 \), \( \theta \to \infty \), \( t \to 0 \), \( T \to t \)), check that martingale conditions are satisfied.
8. **Use precise mathematical notation.** \( \mathbb{E}^Q[\cdot \mid \mathcal{F}_t] \), not just \( E[\cdot] \).

---

## Typical Traps to Avoid

| Trap | Why It's Wrong | Correct Approach |
|------|---------------|------------------|
| **Confusing P and Q** | The drift under P includes risk premium; under Q it doesn't. Different formulas! | Always state: "Under measure Q/P" |
| **Forgetting convenience yield drift** | The spot has different drift than a stock: \( \mu^Q = r + c - \delta \), not just \( r \) | Include \( \delta \) in cost of carry |
| **Misinterpreting mean-reversion speed** | \( \theta \) is not the speed in price units; it's the rate of exponential decay in *log-price* deviation | Half-life = \( \ln 2 / \theta \) |
| **Treating forwards like equities** | Forward contracts cost zero to enter; their dynamics under Q are driftless. Not like stocks with drift \( r \). | \( dF/F = \sigma dW \) (no drift under Q) |
| **Forgetting Itô correction** | When \( \ln S \sim \) OU, then \( S \) = exp(OU), and \( dS/S \neq d(\ln S) \) | Add \( +\frac{1}{2}\sigma^2 dt \) when going from \( d\ln S \) to \( dS/S \) |
| **Using BS with wrong volatility** | The variance of \( \ln S_t \) is \( v^2(t) = \frac{\sigma^2}{2\theta}(1-e^{-2\theta t}) \), not \( \sigma^2 t \) | Use OU variance, not GBM variance |
| **Applying Margrabe with non-zero K** | Margrabe is for exchange options \( (A_1 - A_2)^+ \), not \( (A_1 - A_2 - K)^+ \) | Use Kirk approximation or Bachelier for \( K \neq 0 \) |
| **Ignoring physical constraints** | Storage has injection/withdrawal rate limits, inventory bounds; swing has volume constraints | Always check if constraints are binding |

---

# PART 4 — TOOL RECALL TABLE

## Exam 2023

| Exercise | Tool Used | Why Needed | Underlying Theorem | Type of Problem |
|----------|-----------|------------|-------------------|-----------------|
| 2023-Q1 | Merit order analysis, supply chain decomposition | Analyze electricity price spike event | Supply-demand equilibrium, marginal pricing | Qualitative / Market structure |
| 2023-Q2.1 | Itô's formula on \( \ln F \), explicit SDE solution, \( T=t \) substitution | Derive spot SDE from forward model | Itô calculus, OU process identification | Forward → Spot derivation |
| 2023-Q2.2 | Log-normality of \( S_t \), Black-Scholes call formula, Fubini | Compute strip of calls premium | Risk-neutral pricing, BS formula | Option pricing |
| 2023-Q2.3 | Monotonicity of OU variance in \( \theta \), option convexity in variance | Sensitivity of premium to mean-reversion | Variance of OU, call value ↑ in \( \sigma \) | Parameter sensitivity |
| 2023-Q2.4 | Economic interpretation of strip of calls | Identify physical asset | Real option theory | Economic interpretation |
| 2023-Q2.5 | Delta hedging via forward curve | Construct hedge for production asset | BS delta, forward strip | Hedging strategy |
| 2023-Q3.1 | Time spread = storage optionality | Interpret spread option as storage value | No-arbitrage, storage theory | Economic interpretation |
| 2023-Q3.2 | Margrabe formula for exchange option | Price the time spread option | Margrabe (1978), log-normality | Spread option pricing |
| 2023-Q3.3 | Single-factor limitations, two-factor models | Critique model for storage | Correlation structure, multi-factor HJM | Model adequacy analysis |

## Exam 2024

| Exercise | Tool Used | Why Needed | Underlying Theorem | Type of Problem |
|----------|-----------|------------|-------------------|-----------------|
| 2024-Q1.a | Dynamic programming formulation | Express swing option premium | Bellman principle, optimal control | Swing option pricing |
| 2024-Q1.b | Decoupling via non-binding constraints | Decompose as swap + strip of calls | Separability, call-put decomposition | Option decomposition |
| 2024-Q1.c | Call-put parity: \( (S-K)^+ = (S-K) + (K-S)^+ \) | Alternative decomposition | Call-put parity | Parity transformation |
| 2024-Q1.d | Delta hedging on forward strip | Hedge swing option | BS delta, forward replication | Hedging strategy |
| 2024-Q1.e | Quantization + Longstaff-Schwartz | Name numerical methods | Dynamic programming numerics | Numerical methods |
| 2024-Q2.a | Itô on \( \ln F_{t,T} \), Gaussian integral | Solve forward SDE explicitly | Itô's formula, stochastic integration | SDE solution |
| 2024-Q2.b | Set \( T = t \) in solved forward | Derive spot price expression | Forward-spot relationship | Forward → Spot |
| 2024-Q2.c | OU process identification | Factor \( S_t \) into \( F_{0,t} \cdot e^{X_t - \frac{1}{2}\text{Var}} \) | OU dynamics, exponential martingale | Process identification |
| 2024-Q2.d | Itô + substitution of \( X_t \) | Derive mean-reverting SDE for spot | Itô calculus, chain rule | SDE derivation |
| 2024-Q2.e | Economic interpretation | Discuss pertinence and limits | Mean-reversion economics | Qualitative analysis |
| 2024-Q3.a | Merit order definition | Recall dispatch mechanism | Marginal cost pricing | Definition recall |
| 2024-Q3.b | Supply curve convexity near capacity | Explain electricity price spikes | Merit order steepness | Market mechanism |
| 2024-Q3.c | Nonlinear transformation \( f_\alpha \), singularity analysis | Show how \( \alpha < 0 \) creates spikes | Power-law divergence | Model construction |

## Exam 2025

| Exercise | Tool Used | Why Needed | Underlying Theorem | Type of Problem |
|----------|-----------|------------|-------------------|-----------------|
| 2025-Q1.a | Merit order + negative marginal costs | Explain negative prices | Supply-demand with renewables | Market mechanism |
| 2025-Q1.b | Renewable capacity growth analysis | Explain trend in negative hours | Energy transition dynamics | Qualitative / Trend analysis |
| 2025-Q1.c | Mix comparison across countries | Explain country-level differences | Generation mix, flexibility, interconnection | Comparative analysis |
| 2025-Q2.a | Linear hedging strategy definition | Recall progressive forward selling | Hedging theory | Strategy recall |
| 2025-Q2.b | Martingale property \( \mathbb{E}[F_{t,T}] = F_{0,T} \) | Prove expected gain equivalence | Forward = Q-martingale | Martingale application |
| 2025-Q2.c | Variance comparison, averaging effect | Compare risk of spot vs. hedged | Variance reduction through hedging | Risk analysis |
| 2025-Q3.a | Linear combination of SDEs, Lévy characterization | Derive spread SDE | Linearity, BM characterization | SDE construction |
| 2025-Q3.b | Arithmetic BM = Gaussian distribution | Show normality of spread | Gaussian integral | Distribution identification |
| 2025-Q3.c | Bachelier (normal) call formula | Price spread option with strike | Bachelier (1900) | Option pricing |
| 2025-Q3.d | Model comparison | Bachelier vs. log-normal trade-offs | Modeling frameworks | Critical analysis |

---

# APPENDIX — Quick Reference Formulas

## Clewlow-Strickland Forward Model

$$\frac{dF_{t,T}}{F_{t,T}} = \sigma e^{-\theta(T-t)} dW_t$$

## Explicit Forward Solution

$$F_{t,T} = F_{0,T}\exp\left(-\frac{\sigma^2}{4\theta}(e^{-2\theta(T-t)} - e^{-2\theta T}) + \sigma\int_0^t e^{-\theta(T-s)} dW_s\right)$$

## Spot Price

$$S_t = F_{0,t}\exp\left(X_t - \frac{\sigma^2}{4\theta}(1-e^{-2\theta t})\right), \quad dX_t = -\theta X_t dt + \sigma dW_t$$

## Spot SDE (Mean-Reverting)

$$\frac{dS_t}{S_t} = \theta(\mu(t) - \ln S_t)dt + \sigma dW_t, \quad \mu(t) = \ln F_{0,t} + \frac{f'(t)}{\theta} + \frac{\sigma^2}{4\theta}(1-e^{-2\theta t})$$

## OU Process Properties

$$X_t \sim \mathcal{N}\left(0,\, \frac{\sigma^2}{2\theta}(1-e^{-2\theta t})\right), \quad \text{Var}(\ln S_t) = \frac{\sigma^2}{2\theta}(1-e^{-2\theta t})$$

## Black-Scholes for Each Call in the Strip

$$\mathbb{E}^Q[(S_t - K)^+] = F_{0,t}\Phi(d_1) - K\Phi(d_2), \quad d_{1,2} = \frac{\ln(F_{0,t}/K) \pm \frac{1}{2}v^2(t)}{v(t)}$$

## Margrabe Formula

$$\mathbb{E}^Q[(F_{T,T_1} - F_{T,T_2})^+] = F_{0,T_1}\Phi(d_1) - F_{0,T_2}\Phi(d_2), \quad \nu^2 = \frac{\sigma^2}{2\theta}(e^{-\theta(T_1-T)} - e^{-\theta(T_2-T)})^2(1-e^{-2\theta T})$$

## Bachelier Formula

$$C = (S_0 - K)\Phi(d) + \sigma\sqrt{T}\varphi(d), \quad d = \frac{S_0-K}{\sigma\sqrt{T}}, \quad \sigma = \sqrt{\sigma_1^2 + \sigma_2^2 - 2\rho\sigma_1\sigma_2}$$

## Swing Option (Non-Binding Constraints)

$$V_0 = q_{\min}\sum_k(F_{0,t_k} - K) + (q_{\max}-q_{\min})\sum_k \mathbb{E}^Q[(S_{t_k}-K)^+]$$

---

*Document prepared for M2 Quantitative Finance — Commodity Markets Exam Preparation*
*Covers: Course structuring, three complete exam corrections (2023-2024-2025), synthesis master sheet, and tool recall table*
