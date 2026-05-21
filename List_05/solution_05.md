# Task 5 — Poisson Distribution

---

## Task 0: Experiment Description

**Experiment:** Count the number of customers arriving at a coffee shop in a fixed 1-hour window, where arrivals occur independently and at a constant average rate.

- **Sample space:**
$$\Omega = \{0, 1, 2, 3, \ldots\} = \mathbb{Z}_{\geq 0}$$
  Every non-negative integer is a possible count of events in the interval.

- **Elementary outcome example:** $\omega = 7$ — exactly 7 customers arrived during the hour.

- **Random variable:** $X(\omega) = \omega$ — the number of events (arrivals) that occurred in the fixed interval.
  - $X(0) = 0$: no arrivals; $X(3) = 3$: three arrivals, etc.

**Poisson process assumptions:**
1. Events occur independently of each other.
2. The average rate $\lambda > 0$ is constant over the interval.
3. Two events cannot occur at exactly the same instant (no simultaneous events).
4. The probability of an event in a tiny sub-interval is proportional to its length.

---

## Task 1: PMF and Parameter

### Parameter
- $\lambda > 0$ — the **expected number of events** in the fixed interval (also the rate parameter).

### Probability Mass Function (PMF)

$$\boxed{P(X = k) = \frac{e^{-\lambda} \lambda^k}{k!}, \quad k = 0, 1, 2, 3, \ldots}$$

**Verification that probabilities sum to 1:**
$$\sum_{k=0}^{\infty} \frac{e^{-\lambda}\lambda^k}{k!} = e^{-\lambda} \sum_{k=0}^{\infty} \frac{\lambda^k}{k!} = e^{-\lambda} \cdot e^{\lambda} = 1 \checkmark$$

### Key Statistics

| Quantity | Value |
|----------|-------|
| Mean | $E[X] = \lambda$ |
| Variance | $\text{Var}(X) = \lambda$ |
| Std. Dev. | $\sigma = \sqrt{\lambda}$ |
| Mode | $\lfloor \lambda \rfloor$ (and $\lambda - 1$ if $\lambda$ is a positive integer) |
| MGF | $e^{\lambda(e^t - 1)}$ |

> **Remarkable property:** Mean = Variance = $\lambda$. This equality is a diagnostic test — if observed mean $\neq$ observed variance, the Poisson model may not be appropriate (consider Negative Binomial for overdispersion).

---

## Task 2: Support

$$\text{Support} = \{0, 1, 2, 3, \ldots\} = \mathbb{Z}_{\geq 0}$$

**Why the support is all non-negative integers:**
- $k = 0$ is included: it is possible that **no** events occur in the interval; $P(X=0) = e^{-\lambda} > 0$.
- The support is **unbounded above**: for any $k$, $P(X=k) = e^{-\lambda}\lambda^k/k! > 0$. In principle, any number of events could occur, no matter how large.
- The support is **countably infinite**, unlike the Geometric (which starts at 1), the Poisson includes 0.

**Why unbounded?** The Poisson arises as the limit of $\text{Binomial}(n, \lambda/n)$ as $n \to \infty$. As the number of sub-intervals grows without bound, the possible count of successes is also unbounded.

---

## Task 3: PMF Graphs for Several Values of $\lambda$

The PMF $P(X=k) = e^{-\lambda}\lambda^k / k!$ computed for $\lambda \in \{1, 3, 5, 10\}$:

### $\lambda = 1$

| $k$    | 0     | 1     | 2     | 3     | 4     | 5     |
|--------|-------|-------|-------|-------|-------|-------|
| $P(X=k)$ | 0.368 | 0.368 | 0.184 | 0.061 | 0.015 | 0.003 |

### $\lambda = 3$

| $k$    | 0     | 1     | 2     | 3     | 4     | 5     | 6     | 7     |
|--------|-------|-------|-------|-------|-------|-------|-------|-------|
| $P(X=k)$ | 0.050 | 0.149 | 0.224 | 0.224 | 0.168 | 0.101 | 0.050 | 0.022 |

### $\lambda = 5$

| $k$    | 0     | 1     | 2     | 3     | 4     | 5     | 6     | 7     | 8     | 9     |
|--------|-------|-------|-------|-------|-------|-------|-------|-------|-------|-------|
| $P(X=k)$ | 0.007 | 0.034 | 0.084 | 0.140 | 0.175 | 0.175 | 0.146 | 0.104 | 0.065 | 0.036 |

### $\lambda = 10$

| $k$    | 5     | 6     | 7     | 8     | 9     | 10    | 11    | 12    | 13    | 14    |
|--------|-------|-------|-------|-------|-------|-------|-------|-------|-------|-------|
| $P(X=k)$ | 0.038 | 0.063 | 0.090 | 0.113 | 0.125 | 0.125 | 0.114 | 0.095 | 0.073 | 0.052 |

**ASCII PMF sketch (qualitative):**

```
λ = 1                         λ = 3
P |                            P |
  | █                            |      ██
  | █                            |    █  █
  |  █                           |   █    █
  |   █                          |  █      █
  |    ██                        | █        ██
  +--0-1-2-3-4-5--> k            +-0-1-2-3-4-5-6-7-> k

λ = 5                         λ = 10
P |                            P |
  |     ██                       |          ██
  |    █  █                      |        ██  ██
  |   █    █                     |       █      █
  |  █      ██                   |      █        ██
  | █         ██                 |     █            ██
  +-0-2-4-6-8-10-> k             +-4--7--10--13--16-> k
```

---

## Task 4: CDF Graphs for the Same Values of $\lambda$

The CDF is: $F(k) = P(X \leq k) = \sum_{j=0}^{k} \frac{e^{-\lambda}\lambda^j}{j!}$

(No closed form — must be computed by summation or using the **regularized incomplete gamma function**: $F(k) = \frac{\Gamma(k+1, \lambda)}{\Gamma(k+1)} = Q(k+1, \lambda)$.)

### CDF Values

| $k$ | $\lambda=1$ | $\lambda=3$ | $\lambda=5$ | $\lambda=10$ |
|-----|-------------|-------------|-------------|--------------|
| 0   | 0.368       | 0.050       | 0.007       | 0.000        |
| 1   | 0.736       | 0.199       | 0.040       | 0.000        |
| 2   | 0.920       | 0.423       | 0.125       | 0.003        |
| 3   | 0.981       | 0.647       | 0.265       | 0.010        |
| 4   | 0.996       | 0.815       | 0.440       | 0.029        |
| 5   | 0.999       | 0.916       | 0.616       | 0.067        |
| 6   | ≈1.000      | 0.966       | 0.762       | 0.130        |
| 7   | ≈1.000      | 0.988       | 0.867       | 0.220        |
| 8   | ≈1.000      | 0.996       | 0.932       | 0.333        |
| 10  | ≈1.000      | 0.999       | 0.986       | 0.583        |
| 15  | ≈1.000      | ≈1.000      | ≈1.000      | 0.951        |
| 20  | ≈1.000      | ≈1.000      | ≈1.000      | 0.998        |

**Shape:** Each CDF is a right-continuous staircase that starts near 0 (at $k=0$) and climbs toward 1. Larger $\lambda$ means the staircase rises more slowly and reaches ≈1 at a larger $k$.

---

## Task 5: How the Shape Changes as $\lambda$ Increases

| Feature | Small $\lambda$ (e.g., 0.5) | Medium $\lambda$ (e.g., 3–5) | Large $\lambda$ (e.g., 10+) |
|---------|---------------------------|------------------------------|------------------------------|
| **Peak location** | Near $k=0$ | At $k \approx \lambda$ | At $k \approx \lambda$ |
| **Skewness** | Strongly right-skewed | Moderately right-skewed | Approximately symmetric |
| **Spread (std. dev.)** | $\sqrt{\lambda}$ — narrow | Moderate | Wide (but $\sigma/\mu = 1/\sqrt{\lambda} \to 0$) |
| **PMF at 0** | $e^{-\lambda} \approx 1$ (large) | $e^{-\lambda}$ small | $e^{-\lambda} \approx 0$ (negligible) |
| **Bell-shaped?** | No — monotone decreasing | Starting to be bell-shaped | Yes — approaches Normal$(\lambda, \lambda)$ |

**Key transitions:**
- For $\lambda < 1$: PMF is strictly **decreasing** from $k=0$; most mass at 0.
- For $\lambda = 1$: $P(X=0) = P(X=1) = e^{-1}$; the mode is shared.
- For $\lambda > 1$: PMF is **unimodal** (bell-shaped), peaking near $k = \lfloor\lambda\rfloor$.
- As $\lambda \to \infty$: **Central Limit Theorem** applies — Poisson$(\lambda) \approx$ Normal$(\lambda, \lambda)$.

**CDF behavior:**
- Small $\lambda$: CDF rises sharply near 0, quickly reaches 1.
- Large $\lambda$: CDF rises slowly, resembling an S-shaped Normal CDF centered at $\lambda$.

---

## Task 6: Computing Probabilities

Let $\lambda$ be the Poisson parameter. All formulas below use:
$$p_k = P(X=k) = \frac{e^{-\lambda}\lambda^k}{k!}, \qquad F(k) = \sum_{j=0}^{k} p_j$$

---

### $P(X = k)$

$$P(X = k) = \frac{e^{-\lambda} \lambda^k}{k!}$$

**Example** ($\lambda = 3$, $k = 2$):
$$P(X=2) = \frac{e^{-3} \cdot 3^2}{2!} = \frac{0.0498 \times 9}{2} = \boxed{0.224}$$

---

### $P(X \leq k)$

$$P(X \leq k) = F(k) = \sum_{j=0}^{k} \frac{e^{-\lambda}\lambda^j}{j!}$$

**Example** ($\lambda = 3$, $k = 4$):
$$P(X \leq 4) = e^{-3}\left(1 + 3 + \frac{9}{2} + \frac{27}{6} + \frac{81}{24}\right) = 0.0498 \times 16.375 = \boxed{0.815}$$

---

### $P(X \geq k)$

$$P(X \geq k) = 1 - P(X \leq k-1) = 1 - F(k-1)$$

**Example** ($\lambda = 3$, $k = 4$):
$$P(X \geq 4) = 1 - F(3) = 1 - 0.647 = \boxed{0.353}$$

**Example** ($\lambda = 5$, $k = 3$):
$$P(X \geq 3) = 1 - F(2) = 1 - 0.125 = \boxed{0.875}$$

---

### $P(a \leq X \leq b)$

$$P(a \leq X \leq b) = F(b) - F(a-1) = \sum_{k=a}^{b} \frac{e^{-\lambda}\lambda^k}{k!}$$

**Example** ($\lambda = 5$, $a = 3$, $b = 7$):
$$P(3 \leq X \leq 7) = F(7) - F(2) = 0.867 - 0.125 = \boxed{0.742}$$

**Example** ($\lambda = 10$, $a = 8$, $b = 12$):
$$P(8 \leq X \leq 12) = F(12) - F(7) = 0.792 - 0.220 = \boxed{0.572}$$

---

### Quick Reference

| Probability | Formula | Notes |
|------------|---------|-------|
| $P(X = k)$ | $e^{-\lambda}\lambda^k / k!$ | Direct |
| $P(X \leq k)$ | $F(k)$ | CDF directly |
| $P(X < k)$ | $F(k-1)$ | One step below |
| $P(X \geq k)$ | $1 - F(k-1)$ | Complement of $P(X \leq k-1)$ |
| $P(X > k)$ | $1 - F(k)$ | Complement |
| $P(a \leq X \leq b)$ | $F(b) - F(a-1)$ | Inclusive both ends |

---

## Task 7: CDF vs Direct PMF Summation

Both methods are equivalent; the CDF method is more efficient for repeated queries.

### Method 1: Direct PMF Summation

$$P(X \leq 4) \text{ for } \lambda = 3:$$

$$= p_0 + p_1 + p_2 + p_3 + p_4$$
$$= e^{-3}\left(\frac{3^0}{0!} + \frac{3^1}{1!} + \frac{3^2}{2!} + \frac{3^3}{3!} + \frac{3^4}{4!}\right)$$
$$= 0.04979 \times (1 + 3 + 4.5 + 4.5 + 3.375) = 0.04979 \times 16.375 = 0.8153$$

### Method 2: CDF Lookup

$$P(X \leq 4) = F(4) = 0.815 \quad \checkmark \text{ (same answer, instantly)}$$

### Comparison for $P(3 \leq X \leq 7)$, $\lambda = 5$

| Method | Computation |
|--------|-------------|
| PMF sum | $p_3 + p_4 + p_5 + p_6 + p_7 = 0.140 + 0.175 + 0.175 + 0.146 + 0.104 = 0.740$ |
| CDF | $F(7) - F(2) = 0.867 - 0.125 = 0.742$ ✓ (small rounding difference) |

**Conclusion:** The CDF method reduces any interval probability to a **single subtraction** — far more efficient when $b - a$ is large. The PMF method is more transparent for educational purposes, showing each individual probability explicitly.

---

## Task 8: Practical Applications of the Poisson Model

| Application Domain | Specific Example | $\lambda$ interpretation |
|-------------------|-----------------|--------------------------|
| **Telecommunications** | Number of calls arriving at a call centre per minute | Avg. calls/minute |
| **Healthcare** | Number of emergency room arrivals per hour | Avg. admissions/hour |
| **Insurance** | Number of accident claims per day/month | Avg. claims/period |
| **Ecology** | Number of organisms found per unit area in a sample | Avg. count/area |
| **Astronomy** | Number of photons hitting a detector per second | Avg. photons/second |
| **Traffic Engineering** | Number of vehicles passing a checkpoint per minute | Avg. vehicles/minute |
| **Epidemiology** | Number of new disease cases in a region per week | Avg. cases/week |
| **Nuclear Physics** | Number of radioactive decay events per second | Avg. decays/second |
| **Software Engineering** | Number of bugs found per 1000 lines of code | Avg. bugs/KLOC |
| **Finance** | Number of trades executed per second on an exchange | Avg. trades/second |

**Requirements for Poisson to apply:**
1. Events are **rare** relative to the opportunity (or the rate $\lambda$ is moderate).
2. Events occur **independently**.
3. The rate is **constant** over the interval.
4. Events cannot occur simultaneously.

---

## Task 9: Interactive Application — Slider for $\lambda$

### Suggested Application Design

**UI Components:**
- **Slider:** $\lambda \in [0.1,\ 20]$, step = 0.1, with live readout of current $\lambda$.
- **Side-by-side panels:** PMF bar chart | CDF step-function plot.
- **Overlay mode:** Toggle to show multiple $\lambda$ curves simultaneously (e.g., $\lambda = 1, 3, 5, 10$).
- **Statistics panel:** Live display of $E[X] = \lambda$, $\text{Var}(X) = \lambda$, $\sigma = \sqrt{\lambda}$, $P(X=0) = e^{-\lambda}$, mode.
- **Probability calculator:** Input $k$, $a$, $b$ → output $P(X=k)$, $P(X \leq k)$, $P(a \leq X \leq b)$.

### Comparison Curves Summary

| $\lambda$ | Mode | $E[X]$ | $\sigma$ | $P(X=0)$ | Shape |
|-----------|------|--------|----------|----------|-------|
| 0.5       | 0    | 0.5    | 0.707    | 0.607    | Strongly right-skewed |
| 1         | 0, 1 | 1      | 1.000    | 0.368    | Right-skewed |
| 3         | 2, 3 | 3      | 1.732    | 0.050    | Moderately skewed |
| 5         | 4, 5 | 5      | 2.236    | 0.007    | Mildly skewed |
| 10        | 9,10 | 10     | 3.162    | 0.000    | Near-symmetric |
| 20        | 19,20| 20     | 4.472    | ≈0       | Approximately Normal |

### Implementation Pseudocode

```python
import math

def poisson_pmf(lam, k_max=30):
    """Return PMF values P(X=k) for k = 0, ..., k_max."""
    return {k: math.exp(-lam) * lam**k / math.factorial(k)
            for k in range(k_max + 1)}

def poisson_cdf(lam, k_max=30):
    """Return CDF values F(k) = P(X <= k) for k = 0, ..., k_max."""
    pmf = poisson_pmf(lam, k_max)
    cdf, cumulative = {}, 0.0
    for k in range(k_max + 1):
        cumulative += pmf[k]
        cdf[k] = min(cumulative, 1.0)
    return cdf

def prob_between(lam, a, b):
    """P(a <= X <= b)"""
    cdf = poisson_cdf(lam, k_max=max(b, 30))
    return cdf[b] - (cdf[a-1] if a > 0 else 0.0)
```

### Relationship to Other Distributions (for Comparison App)

- **Poisson as limit of Binomial:** $\text{Bin}(n, p) \to \text{Poisson}(\lambda)$ as $n \to \infty$, $p \to 0$, $np = \lambda$.
- **Poisson → Normal:** For large $\lambda$, $\text{Poisson}(\lambda) \approx \mathcal{N}(\lambda, \lambda)$.
- **Inter-arrival times:** If events follow Poisson$(\lambda)$, the time between events follows Exponential$(\lambda)$.
- **Sum of Poissons:** If $X_1 \sim \text{Poisson}(\lambda_1)$ and $X_2 \sim \text{Poisson}(\lambda_2)$ independently, then $X_1 + X_2 \sim \text{Poisson}(\lambda_1 + \lambda_2)$.