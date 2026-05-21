# Task 7 — Negative Binomial Distribution

---

## Task 0: Experiment Description

**Experiment:** Perform independent Bernoulli trials, each with probability of success $p \in (0,1)$, until exactly the **$r$-th success** occurs. Record the trial number on which the $r$-th success falls.

- **Sample space:**
$$\Omega = \left\{ \omega \in \{F,S\}^* : \omega \text{ ends in } S \text{ and contains exactly } r \text{ S's} \right\}$$
Equivalently, $\omega$ is a binary string ending in $S$, with exactly $r-1$ successes in the first $|\omega|-1$ positions:
$$\Omega = \bigcup_{k=r}^{\infty} \left\{ \omega \in \{F,S\}^k : \omega_k = S,\ \sum_{i=1}^{k-1} \mathbf{1}[\omega_i = S] = r-1 \right\}$$

- **Elementary outcome example** ($r = 3$):
$$\omega = FFSFSFS \quad \rightarrow \quad \text{7 trials: 3 successes, 4 failures, last trial is success}$$
The 3rd success occurs on trial 7.

- **Random variable:** $X(\omega)$ = the trial number on which the **$r$-th success** occurs.
$$X(FFSFSFS) = 7$$

> **Note on parameterization:** Two conventions exist. Here we use the **total number of trials** until the $r$-th success. The alternative counts only the number of *failures* before the $r$-th success. Both are common; we use total trials throughout.

---

## Task 1: PMF and Parameters

### Parameters

| Symbol | Name | Meaning |
|--------|------|---------|
| $r$ | Target successes | Number of successes required; $r \in \{1, 2, 3, \ldots\}$ |
| $p$ | Success probability | Probability of success on each trial; $p \in (0,1)$ |

Let $q = 1 - p$.

### Probability Mass Function (PMF)

$$\boxed{P(X = k) = \binom{k-1}{r-1} p^r q^{k-r}, \quad k = r,\ r+1,\ r+2,\ \ldots}$$

**Derivation:** For the $r$-th success to occur on trial $k$:
1. The $k$-th trial **must** be a success: contributes factor $p$.
2. Among the first $k-1$ trials, exactly $r-1$ must be successes (and $k-r$ failures): contributes $\binom{k-1}{r-1}p^{r-1}q^{k-r}$.

Multiplying: $\binom{k-1}{r-1}p^{r-1}q^{k-r} \cdot p = \binom{k-1}{r-1}p^r q^{k-r}$.

### Key Statistics

| Quantity | Formula |
|----------|---------|
| Mean | $E[X] = \dfrac{r}{p}$ |
| Variance | $\text{Var}(X) = \dfrac{rq}{p^2} = \dfrac{r(1-p)}{p^2}$ |
| Std. Dev. | $\sigma = \dfrac{\sqrt{rq}}{p}$ |
| Mode | $\left\lfloor \dfrac{(r-1)}{p} \right\rfloor + 1$ for $r > 1$; equals $\dfrac{1}{p}$ rounded for $r=1$ |
| MGF | $\left(\dfrac{pe^t}{1-qe^t}\right)^r$ for $t < -\ln q$ |

> **Observation:** Mean = $r/p$ = $r \times$ (mean of Geometric). Variance = $r \times$ (variance of Geometric $= q/p^2$). This reflects the fact that NegBin$(r,p)$ is the sum of $r$ independent Geometric$(p)$ random variables.

---

## Task 2: Support

$$\text{Support} = \{r,\ r+1,\ r+2,\ \ldots\} = \{k \in \mathbb{Z} : k \geq r\}$$

**Why starts at $r$:** The $r$-th success cannot occur before trial $r$ — you need at least $r$ trials to accumulate $r$ successes.

**Why unbounded above:** For any $k \geq r$, there is always positive probability $\binom{k-1}{r-1}p^r q^{k-r} > 0$ that the $r$-th success falls exactly on trial $k$. No finite upper bound exists (for $p < 1$), because any number of failures can precede the $r$-th success.

**Comparison with Geometric:** Geometric$(p)$ = NegBin$(1,p)$ has support $\{1, 2, 3, \ldots\}$ — a special case of the NegBin starting at $r = 1$.

---

## Task 3: PMF Graphs for Several Parameter Choices

Using $P(X=k) = \binom{k-1}{r-1}p^r(1-p)^{k-r}$:

---

### Case A: $r=1$ (Geometric), various $p$

| $k$ | $p=0.3$ | $p=0.5$ | $p=0.7$ |
|-----|---------|---------|---------|
| 1   | 0.300   | 0.500   | 0.700   |
| 2   | 0.210   | 0.250   | 0.210   |
| 3   | 0.147   | 0.125   | 0.063   |
| 4   | 0.103   | 0.063   | 0.019   |
| 5   | 0.072   | 0.031   | 0.006   |
| 6   | 0.050   | 0.016   | 0.002   |

```
P(X=k) | r=1
  0.70 |          p=0.7 ▌
  0.50 |    p=0.5 ▌
  0.30 | p=0.3 ▌
  0.21 | ▌        ▌
  0.15 | ▌  ▌     ▌
  0.10 | ▌  ▌  ▌
  0.05 | ▌  ▌  ▌  ▌  ...
       +--1--2--3--4--5--6--> k
```

---

### Case B: Fixed $p=0.4$, varying $r$

| $k$ | $r=1$ | $r=3$ | $r=5$ | $r=8$ |
|-----|-------|-------|-------|-------|
| 1   | 0.400 | —     | —     | —     |
| 3   | 0.144 | 0.064 | —     | —     |
| 5   | 0.052 | 0.138 | 0.010 | —     |
| 7   | 0.019 | 0.131 | 0.074 | —     |
| 8   | 0.011 | 0.105 | 0.101 | 0.001 |
| 10  | 0.006 | 0.064 | 0.117 | 0.013 |
| 12  | 0.003 | 0.034 | 0.103 | 0.053 |
| 15  | 0.001 | 0.011 | 0.057 | 0.122 |
| 20  | ≈0    | 0.001 | 0.011 | 0.112 |

```
P(X=k) | p=0.4
  0.40 | r=1: ▌ (decaying from k=1)
  0.14 |      r=3: bell peaking ~k=8
  0.12 |           r=5: bell peaking ~k=13
  0.10 |                r=8: bell peaking ~k=20
       +-0---5---10---15---20---25-> k
```

**Pattern:** Larger $r$ shifts the peak rightward to $\approx r/p$, and broadens the distribution.

---

### Case C: Fixed $r=5$, varying $p$

| $k$ | $p=0.3$ | $p=0.5$ | $p=0.7$ |
|-----|---------|---------|---------|
| 5   | 0.002   | 0.031   | 0.168   |
| 7   | 0.012   | 0.109   | 0.253   |
| 9   | 0.035   | 0.164   | 0.172   |
| 10  | 0.051   | 0.164   | 0.103   |
| 12  | 0.086   | 0.122   | 0.029   |
| 15  | 0.103   | 0.042   | 0.004   |
| 17  | 0.091   | 0.018   | ≈0      |
| 20  | 0.057   | 0.005   | ≈0      |

Higher $p$ → peak closer to $k=r$, sharper; lower $p$ → peak far right, broader tail.

---

## Task 4: CDF Graphs

The CDF has no simple closed form and is computed by direct summation:
$$F(k) = P(X \leq k) = \sum_{j=r}^{k} \binom{j-1}{r-1} p^r q^{j-r}$$

Equivalently, using the regularized incomplete beta function: $F(k) = I_p(r,\, k-r+1)$.

### CDF for $r=3$, $p=0.4$

| $k$ | $P(X=k)$ | $F(k)$ |
|-----|----------|--------|
| 3   | 0.064    | 0.064  |
| 4   | 0.115    | 0.179  |
| 5   | 0.138    | 0.317  |
| 6   | 0.138    | 0.456  |
| 7   | 0.124    | 0.580  |
| 8   | 0.105    | 0.685  |
| 9   | 0.083    | 0.769  |
| 10  | 0.064    | 0.833  |
| 12  | 0.034    | 0.915  |
| 15  | 0.011    | 0.973  |
| 20  | 0.001    | 0.997  |

```
F(k) | r=3, p=0.4
1.00 |                  •————————
0.90 |             •————
0.68 |        •————
0.45 |    •————
0.18 | •——
0.06 |•
     +--3---5---7---9--11--13--15-> k
```

**Shape:** Always a right-continuous staircase starting at $k=r$, climbing to 1. The rise is slowest for small $p$ and largest $r$.

---

## Task 5: How the Distribution Changes

### Effect of Changing $p$ (fixed $r=3$)

| $p$ | $E[X]=r/p$ | $\text{Var}(X)=rq/p^2$ | $\sigma$ | Shape |
|-----|-----------|----------------------|----------|-------|
| 0.2 | 15.0      | 60.0                 | 7.75     | Long right tail, very spread |
| 0.4 | 7.5       | 11.25                | 3.35     | Moderate spread |
| 0.6 | 5.0       | 3.33                 | 1.83     | Concentrated near mode |
| 0.8 | 3.75      | 0.938                | 0.968    | Tightly peaked near $r$ |

**Increasing $p$:**
- Mean decreases (success comes sooner on average).
- Variance decreases sharply (less uncertainty).
- Distribution compresses toward $k = r$; becomes more symmetric.
- Peak height increases.

**Decreasing $p$:**
- Mean increases; long waiting time.
- Variance grows as $q/p^2$; heavy right tail.
- Distribution becomes more right-skewed and spread out.

---

### Effect of Changing $r$ (fixed $p=0.4$)

| $r$ | $E[X]=r/p$ | Var$(X)=rq/p^2$ | Support starts | Shape |
|-----|-----------|----------------|----------------|-------|
| 1   | 2.5       | 3.75           | $\{1\}$        | Strictly decreasing (Geometric) |
| 2   | 5.0       | 7.50           | $\{2\}$        | Moderately skewed right |
| 5   | 12.5      | 18.75          | $\{5\}$        | Unimodal, moderate skew |
| 10  | 25.0      | 37.50          | $\{10\}$       | Bell-shaped, mildly skewed |
| 20  | 50.0      | 75.00          | $\{20\}$       | Approximately Normal by CLT |

**Increasing $r$:**
- Support shifts right: minimum possible trial is $k = r$.
- Mean and variance grow linearly with $r$.
- Distribution transitions from monotone-decreasing ($r=1$) to approximately symmetric bell shape (large $r$).
- **Central Limit Theorem:** For large $r$, NegBin$(r,p) \approx \mathcal{N}(r/p,\, rq/p^2)$.

---

## Task 6: Computing Probabilities

Using $r=3$, $p=0.4$, $q=0.6$ throughout.

---

### $P(X = k)$

$$P(X = k) = \binom{k-1}{r-1} p^r q^{k-r} = \binom{k-1}{2}(0.4)^3(0.6)^{k-3}$$

**Example** ($k=5$):
$$P(X=5) = \binom{4}{2}(0.4)^3(0.6)^2 = 6 \times 0.064 \times 0.36 = \boxed{0.1382}$$

**Example** ($k=7$):
$$P(X=7) = \binom{6}{2}(0.4)^3(0.6)^4 = 15 \times 0.064 \times 0.1296 = \boxed{0.1244}$$

---

### $P(X \leq k)$

$$P(X \leq k) = \sum_{j=r}^{k} \binom{j-1}{r-1} p^r q^{j-r} = F(k)$$

**Example** ($k=6$):
$$P(X \leq 6) = P(X=3)+P(X=4)+P(X=5)+P(X=6)$$
$$= 0.064 + 0.115 + 0.138 + 0.138 = \boxed{0.456}$$

---

### $P(X > k)$

$$P(X > k) = 1 - F(k) = 1 - P(X \leq k)$$

**Example** ($k=6$):
$$P(X > 6) = 1 - 0.456 = \boxed{0.544}$$

**Example** ($k=10$):
$$P(X > 10) = 1 - 0.833 = \boxed{0.167}$$

---

### $P(a \leq X \leq b)$

$$P(a \leq X \leq b) = F(b) - F(a-1) = \sum_{j=a}^{b} \binom{j-1}{r-1}p^r q^{j-r}$$

**Example** ($a=5$, $b=9$):
$$P(5 \leq X \leq 9) = F(9) - F(4) = 0.769 - 0.179 = \boxed{0.590}$$

**Example** ($a=3$, $b=7$):
$$P(3 \leq X \leq 7) = F(7) - F(2) = 0.580 - 0 = \boxed{0.580}$$
*(since $F(2) = 0$; support starts at $k=3$)*

---

### Quick Reference

| Probability | Formula |
|------------|---------|
| $P(X=k)$ | $\binom{k-1}{r-1}p^r q^{k-r}$ |
| $P(X \leq k)$ | $\sum_{j=r}^{k} P(X=j)$ or $I_p(r, k-r+1)$ |
| $P(X > k)$ | $1 - F(k)$ |
| $P(a \leq X \leq b)$ | $F(b) - F(a-1)$ |

---

## Task 7: How NegBin Generalizes the Geometric Distribution

The Geometric distribution is the **special case $r = 1$** of the Negative Binomial:

$$\text{NegBin}(1, p) = \text{Geometric}(p)$$

**Direct verification:**
$$P_{\text{NegBin}(1,p)}(X=k) = \binom{k-1}{0}p^1 q^{k-1} = q^{k-1}p = P_{\text{Geometric}(p)}(X=k) \quad \checkmark$$

**Structural generalization:**

| Property | Geometric$(p)$ | NegBin$(r,p)$ |
|----------|---------------|--------------|
| Counts until... | 1st success | $r$-th success |
| Support | $\{1,2,3,\ldots\}$ | $\{r, r+1, r+2, \ldots\}$ |
| PMF | $q^{k-1}p$ | $\binom{k-1}{r-1}p^r q^{k-r}$ |
| Mean | $1/p$ | $r/p$ |
| Variance | $q/p^2$ | $rq/p^2$ |
| Decomposition | — | Sum of $r$ i.i.d. Geometric$(p)$ r.v.'s |

**Convolution property:** If $X_1, X_2, \ldots, X_r \overset{\text{iid}}{\sim} \text{Geometric}(p)$, then:
$$X_1 + X_2 + \cdots + X_r \sim \text{NegBin}(r, p)$$

**Interpretation:** The total waiting time for the $r$-th success = sum of $r$ individual geometric waiting times (for 1st success, then 2nd from there, etc.). The NegBin is simply a **multi-stage extension** of the Geometric.

**Memoryless property:** The Geometric is the only discrete memoryless distribution. The NegBin ($r > 1$) is **not** memoryless — knowing you've had $m$ trials with $s < r$ successes does change your expected remaining wait.

---

## Task 8: Practical Applications

| Domain | Application | $r$, $p$ interpretation |
|--------|-------------|------------------------|
| **Clinical Trials** | Recruit until $r$ eligible patients are enrolled | $r$=target enrollment, $p$=eligibility rate |
| **Quality Control** | Inspect items until $r$ defectives are found | $r$=defectives to identify, $p$=defect rate |
| **Sales / Marketing** | Number of calls until $r$ sales are closed | $r$=sales target, $p$=conversion rate |
| **Epidemiology** | Number of contacts traced until $r$ infected individuals found | $r$=target, $p$=infection rate |
| **Sports** | Number of games played until a team wins $r$ games (e.g., best-of-7 series) | $r$=wins needed, $p$=win probability |
| **Ecology** | Number of traps checked until $r$ specimens are captured | $r$=sample size, $p$=capture rate |
| **Insurance** | Overdispersed claim counts (NegBin as Poisson-Gamma mixture) | $r$=shape, $p$=rate parameter |
| **Genomics** | Modelling overdispersed RNA-seq read counts | $r$=dispersion, $p$=relative expression |
| **Web Analytics** | Page views until $r$ conversions (clicks, purchases) | $r$=conversion target, $p$=per-view rate |

**NegBin as Poisson-Gamma mixture (bonus):** If $\Lambda \sim \text{Gamma}(r, p/(1-p))$ and $X \mid \Lambda \sim \text{Poisson}(\Lambda)$, then marginally $X \sim \text{NegBin}(r, p)$. This makes it ideal for **overdispersed count data** where Var > Mean.

---

## Task 9: Application Design — Comparison with Geometric

### Side-by-side PMF Comparison ($p = 0.4$)

| $k$ | Geo$(0.4)$ = NB$(1,0.4)$ | NB$(2,0.4)$ | NB$(3,0.4)$ | NB$(5,0.4)$ |
|-----|--------------------------|-------------|-------------|-------------|
| 1   | 0.400                    | —           | —           | —           |
| 2   | 0.240                    | 0.160       | —           | —           |
| 3   | 0.144                    | 0.192       | 0.064       | —           |
| 5   | 0.052                    | 0.138       | 0.138       | 0.010       |
| 7   | 0.019                    | 0.075       | 0.131       | 0.074       |
| 10  | 0.006                    | 0.026       | 0.064       | 0.117       |
| 13  | 0.002                    | 0.008       | 0.025       | 0.101       |
| 15  | ≈0                       | 0.003       | 0.011       | 0.057       |

**Key visual differences:**
- Geometric always **peaks at $k=1$** and decays monotonically.
- NegBin with $r > 1$ has a **unimodal bell shape**, peak shifting right to $\approx r/p$.
- All curves share the same per-trial success probability; NegBin is the Geometric replayed $r$ times.

### Suggested App Features

- **Parameters:** Sliders for $r \in \{1, 2, \ldots, 20\}$ and $p \in (0,1]$.
- **Geometric overlay:** Always show NegBin$(1,p)$ as a reference curve.
- **Statistics panel:** $E[X] = r/p$, Var$(X) = rq/p^2$, mode, and the FPC-style ratio Var/Mean $= q/p$.
- **Convolution animation:** Illustrate NegBin$(r,p)$ as the distribution of $X_1 + \cdots + X_r$ where each $X_i \sim$ Geo$(p)$.
- **CDF tab:** Step-function CDF with the ability to query $P(X \leq k)$ and $P(a \leq X \leq b)$.
- **CLT preview:** For large $r$, overlay a Normal$(\mu, \sigma^2)$ approximation curve.

### Implementation Pseudocode

```python
from math import comb, factorial

def negbin_pmf(r, p, k_max=50):
    """P(X=k) for k = r, r+1, ..., k_max"""
    q = 1 - p
    return {k: comb(k-1, r-1) * p**r * q**(k-r)
            for k in range(r, k_max + 1)}

def negbin_cdf(r, p, k_max=50):
    pmf = negbin_pmf(r, p, k_max)
    cdf, cumulative = {}, 0.0
    for k in range(r, k_max + 1):
        cumulative += pmf[k]
        cdf[k] = min(cumulative, 1.0)
    return cdf

# Geometric is r=1 special case:
geo_pmf = negbin_pmf(r=1, p=0.4)
nb3_pmf = negbin_pmf(r=3, p=0.4)
```