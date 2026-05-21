# Task 6 — Hypergeometric Distribution

---

## Task 0: Experiment Description

**Experiment:** A lot of $N = 20$ manufactured items contains $K = 6$ defective and $14$ non-defective items. A quality inspector draws $n = 5$ items **without replacement** (each item is physically removed before the next is drawn). We record how many defective items appear in the sample.

- **Sample space:**
$$\Omega = \left\{ \omega \subseteq \{1, 2, \ldots, N\} : |\omega| = n \right\}$$
All possible subsets of size $n$ drawn from the population of $N$ items. Each subset is equally likely.
$$|\Omega| = \binom{N}{n} = \binom{20}{5} = 15{,}504$$

- **Elementary outcome example:**
$$\omega = \{d_1, d_3, g_2, g_5, g_9\}$$
A sample containing 2 defective items ($d_1, d_3$) and 3 non-defective items ($g_2, g_5, g_9$).

- **Random variable:** $X(\omega)$ = the number of **distinguished (defective) objects** in the sample $\omega$.
$$X(\{d_1, d_3, g_2, g_5, g_9\}) = 2$$

**Key feature:** Because sampling is **without replacement**, successive draws are **dependent** — removing an item changes the composition of what remains. This is the fundamental distinction from the Binomial model.

---

## Task 1: PMF and Parameters

### Parameters

| Symbol | Name | Meaning |
|--------|------|---------|
| $N$ | Population size | Total number of items in the population |
| $K$ | Number of distinguished objects | Items with the property of interest ("successes" in population) |
| $n$ | Sample size | Number of items drawn without replacement |

**Constraints:** $N, K, n \in \mathbb{Z}^+$; $0 \leq K \leq N$; $0 \leq n \leq N$.

### Probability Mass Function (PMF)

$$\boxed{P(X = k) = \frac{\dbinom{K}{k}\dbinom{N-K}{n-k}}{\dbinom{N}{n}}, \quad k = \max(0,\, n+K-N),\ \ldots,\ \min(n,\, K)}$$

**Intuition:**
- $\binom{K}{k}$: ways to choose $k$ distinguished items from the $K$ available.
- $\binom{N-K}{n-k}$: ways to choose the remaining $n-k$ items from the $N-K$ non-distinguished items.
- $\binom{N}{n}$: total equally-likely ways to choose a sample of size $n$.

### Key Statistics

| Quantity | Formula |
|----------|---------|
| Mean | $E[X] = n\dfrac{K}{N}$ |
| Variance | $\text{Var}(X) = n\dfrac{K}{N}\dfrac{N-K}{N}\dfrac{N-n}{N-1}$ |
| Finite population correction | $\dfrac{N-n}{N-1}$ — factor by which variance is reduced vs Binomial |

---

## Task 2: Support

$$\text{Support} = \{k \in \mathbb{Z} : \max(0,\, n+K-N) \leq k \leq \min(n,\, K)\}$$

**Two bounds, both non-trivial:**

**Lower bound** $k_{\min} = \max(0,\, n+K-N)$:
- $k \geq 0$: obviously cannot have negative distinguished items.
- $k \geq n + K - N$: if the sample size plus the number of distinguished items exceeds the population, some distinguished items *must* be selected (pigeonhole principle). For example: $N=10$, $K=7$, $n=5$: at least $5+7-10=2$ distinguished items must appear.

**Upper bound** $k_{\max} = \min(n,\, K)$:
- $k \leq n$: cannot select more distinguished items than the sample size.
- $k \leq K$: cannot select more distinguished items than exist in the population.

**Example** ($N=20$, $K=6$, $n=5$):
$$k_{\min} = \max(0, 5+6-20) = \max(0,-9) = 0$$
$$k_{\max} = \min(5, 6) = 5$$
$$\text{Support} = \{0, 1, 2, 3, 4, 5\}$$

**Example** ($N=10$, $K=7$, $n=5$):
$$k_{\min} = \max(0, 5+7-10) = 2, \quad k_{\max} = \min(5,7) = 5$$
$$\text{Support} = \{2, 3, 4, 5\}$$

---

## Task 3: PMF Graphs for Several Parameter Choices

Using $P(X=k) = \binom{K}{k}\binom{N-K}{n-k} / \binom{N}{n}$:

---

### Case A: $N=20,\ K=6,\ n=5$ (sparse distinguished, moderate sample)

| $k$ | $\binom{6}{k}$ | $\binom{14}{5-k}$ | $P(X=k)$ |
|-----|---------------|------------------|----------|
| 0   | 1             | 2002             | 0.1293   |
| 1   | 6             | 1001             | 0.3874   |
| 2   | 15            | 364              | 0.3521   |
| 3   | 20            | 91               | 0.1174   |
| 4   | 15            | 14               | 0.0135   |
| 5   | 6             | 1                | 0.0002   |

```
P(X=k) | N=20, K=6, n=5
  0.40 |    █
  0.35 |    █  █
  0.30 |    █  █
  0.15 |    █  █  █
  0.13 | █  █  █  █
  0.01 |             █
  0.00 +--0--1--2--3--4--5--> k
```

Mode at $k=1$; right-skewed.

---

### Case B: $N=20,\ K=10,\ n=5$ (half distinguished, moderate sample)

| $k$ | $P(X=k)$ |
|-----|----------|
| 0   | 0.0163   |
| 1   | 0.1354   |
| 2   | 0.3483   |
| 3   | 0.3483   |
| 4   | 0.1354   |
| 5   | 0.0163   |

```
P(X=k) | N=20, K=10, n=5
  0.35 |       ██
  0.25 |       ██
  0.14 |    █     █
  0.02 | █           █
  0.00 +--0--1--2--3--4--5--> k
```

Mode at $k=2,3$; **symmetric** (as expected when $K = N/2$).

---

### Case C: $N=20,\ K=6,\ n=12$ (large sample)

$$k_{\min} = \max(0, 12+6-20)=\max(0,-2)=0, \quad k_{\max}=\min(12,6)=6$$

| $k$ | $P(X=k)$ |
|-----|----------|
| 0   | 0.0015   |
| 1   | 0.0261   |
| 2   | 0.1515   |
| 3   | 0.3637   |
| 4   | 0.3637   |
| 5   | 0.1515   |
| 6   | 0.0261   |  

*(approx; symmetric around $k=3$ since $nK/N = 12\times6/20=3.6$)*

---

### Case D: $N=10,\ K=7,\ n=5$ (forced overlap)

$$\text{Support} = \{2, 3, 4, 5\}$$

| $k$ | $P(X=k)$ |
|-----|----------|
| 2   | 0.0833   |
| 3   | 0.4167   |
| 4   | 0.4167   |
| 5   | 0.0833   |

Symmetric, bounded away from 0 — the lower bound $k_{\min}=2$ is active.

---

## Task 4: CDF Graphs

$F(k) = P(X \leq k) = \sum_{j=k_{\min}}^{k} P(X=j)$

### CDF for Case A ($N=20, K=6, n=5$)

| $k$ | $F(k)$ |
|-----|--------|
| 0   | 0.1293 |
| 1   | 0.5167 |
| 2   | 0.8688 |
| 3   | 0.9863 |
| 4   | 0.9998 |
| 5   | 1.0000 |

### CDF for Case B ($N=20, K=10, n=5$)

| $k$ | $F(k)$ |
|-----|--------|
| 0   | 0.0163 |
| 1   | 0.1517 |
| 2   | 0.5000 |
| 3   | 0.8483 |
| 4   | 0.9837 |
| 5   | 1.0000 |

**Shape:** The CDF is a right-continuous staircase with exactly $k_{\max} - k_{\min} + 1$ steps. The CDF is 0 below $k_{\min}$ and 1 at $k_{\max}$. For symmetric PMFs, the CDF passes through 0.5 at the central value.

---

## Task 5: How the Distribution Changes

### Effect of Changing Sample Size $n$ (fixed $N=20$, $K=6$)

| $n$ | $E[X]=nK/N$ | Var$(X)$ | Support | Shape |
|-----|------------|----------|---------|-------|
| 2   | 0.60       | 0.449    | $\{0,1,2\}$ | Right-skewed, concentrated near 0 |
| 5   | 1.50       | 0.888    | $\{0,...,5\}$ | Right-skewed, mode at 1 |
| 10  | 3.00       | 1.263    | $\{0,...,6\}$ | More spread, mode at 3 |
| 15  | 4.50       | 0.888    | $\{1,...,6\}$ | Left-skewed (mirror of $n=5$) |
| 18  | 5.40       | 0.449    | $\{4,...,6\}$ | Left-skewed, concentrated near 6 |

**Pattern:** As $n$ increases from 0 to $N$:
- Mean increases linearly from 0 to $K$.
- Variance peaks near $n = N/2$ and is 0 at extremes ($n=0$ or $n=N$).
- Distribution shifts right and the lower bound rises.
- Skewness transitions from right-skewed → symmetric → left-skewed.

---

### Effect of Changing $K$ (fixed $N=20$, $n=5$)

| $K$ | $E[X]=nK/N$ | Shape | Mode |
|-----|------------|-------|------|
| 1   | 0.25       | Strongly right-skewed | 0 |
| 4   | 1.00       | Right-skewed | 1 |
| 10  | 2.50       | Symmetric | 2, 3 |
| 16  | 4.00       | Left-skewed | 4 |
| 19  | 4.75       | Strongly left-skewed | 5 |

**Pattern:** Increasing $K$ shifts the distribution to the right. The distribution is symmetric when $K = N/2$. For $K > N/2$, it mirrors the behavior of $K' = N-K$ (left-skewed).

---

## Task 6: Computing Probabilities

Using $N=20$, $K=6$, $n=5$ throughout. Recall $\binom{N}{n} = \binom{20}{5} = 15504$.

---

### $P(X = k)$

$$P(X=k) = \frac{\binom{6}{k}\binom{14}{5-k}}{15504}$$

**Example** ($k=2$):
$$P(X=2) = \frac{\binom{6}{2}\binom{14}{3}}{15504} = \frac{15 \times 364}{15504} = \frac{5460}{15504} = \boxed{0.3521}$$

---

### $P(X \leq k)$

$$P(X \leq k) = \sum_{j=0}^{k} P(X=j) = F(k)$$

**Example** ($k=2$):
$$P(X \leq 2) = P(X=0)+P(X=1)+P(X=2) = 0.1293+0.3874+0.3521 = \boxed{0.8688}$$

---

### $P(X \geq k)$

$$P(X \geq k) = 1 - F(k-1) = \sum_{j=k}^{k_{\max}} P(X=j)$$

**Example** ($k=2$):
$$P(X \geq 2) = 1 - F(1) = 1 - 0.5167 = \boxed{0.4833}$$

**Example** ($k=3$):
$$P(X \geq 3) = 1 - F(2) = 1 - 0.8688 = \boxed{0.1312}$$

---

### $P(a \leq X \leq b)$

$$P(a \leq X \leq b) = F(b) - F(a-1) = \sum_{j=a}^{b} P(X=j)$$

**Example** ($a=1$, $b=3$):
$$P(1 \leq X \leq 3) = F(3) - F(0) = 0.9863 - 0.1293 = \boxed{0.8570}$$

**Example** ($a=2$, $b=4$):
$$P(2 \leq X \leq 4) = F(4) - F(1) = 0.9998 - 0.5167 = \boxed{0.4831}$$

---

### Quick Reference

| Probability | Formula |
|------------|---------|
| $P(X = k)$ | $\binom{K}{k}\binom{N-K}{n-k} / \binom{N}{n}$ |
| $P(X \leq k)$ | $F(k)$ (sum from $k_{\min}$ to $k$) |
| $P(X \geq k)$ | $1 - F(k-1)$ |
| $P(a \leq X \leq b)$ | $F(b) - F(a-1)$ |

---

## Task 7: Conceptual Comparison with the Binomial Model

| Feature | Binomial$(n, p)$ | Hypergeometric$(N, K, n)$ |
|---------|-----------------|--------------------------|
| **Sampling method** | With replacement (or infinite population) | Without replacement (finite population) |
| **Trial dependence** | Trials are **independent** | Trials are **dependent** |
| **Success probability** | Constant $p$ each trial | Changes each draw: $K/N$, then $(K-1)/(N-1)$, etc. |
| **Parameters** | $n$ (trials), $p$ (success prob.) | $N$ (pop.), $K$ (distinguished), $n$ (sample) |
| **Support** | $\{0, 1, \ldots, n\}$ | $\{\max(0,n+K-N), \ldots, \min(n,K)\}$ |
| **Mean** | $np$ | $nK/N$ (same if $p = K/N$) |
| **Variance** | $np(1-p)$ | $np(1-p)\cdot\dfrac{N-n}{N-1}$ |
| **FPC factor** | 1 (no correction) | $\dfrac{N-n}{N-1} \leq 1$ (always smaller variance) |

**Finite Population Correction (FPC):** $(N-n)/(N-1)$
- When $n \ll N$: FPC $\approx 1$ — Hypergeometric $\approx$ Binomial$(n, K/N)$.
- When $n = N$: FPC $= 0$ — $X = K$ with certainty (you take everything).
- The Binomial **overestimates** variance when sampling without replacement from a finite population.

**Rule of thumb:** Use Binomial approximation when $n/N \leq 0.05$ (sample is ≤5% of population).

---

## Task 8: Practical Applications

| Domain | Application | $N$, $K$, $n$ |
|--------|-------------|----------------|
| **Quality Control** | Number of defective items in a batch sample drawn for inspection | $N$=lot size, $K$=defects, $n$=inspected |
| **Card Games** | Number of aces in a 5-card poker hand dealt from a standard deck | $N$=52, $K$=4, $n$=5 |
| **Ecology** | Capture-recapture: number of tagged animals in a new sample | $N$=population, $K$=tagged, $n$=recaptured |
| **Clinical Trials** | Number of patients with a biomarker in a randomly selected subgroup | $N$=cohort, $K$=biomarker+, $n$=selected |
| **Election Auditing** | Number of ballots for a candidate in an audited sample | $N$=total ballots, $K$=votes for A, $n$=audited |
| **Finance** | Number of defaulting loans in a random sample from a portfolio | $N$=portfolio size, $K$=defaults, $n$=sample |
| **Software Testing** | Number of buggy modules in a randomly selected test subset | $N$=modules, $K$=buggy, $n$=tested |
| **Fisheries** | Number of a target species caught in a net of mixed species | $N$=fish in area, $K$=target species, $n$=caught |

**Why Hypergeometric (not Binomial) here?** In all cases above, once an item is selected it cannot be selected again — the draws are without replacement from a finite, enumerable population.

---

## Task 9: Comparison with Binomial — Application Design

### Side-by-side Comparison ($N=20$, $K=6$, $n=5$, so $p = K/N = 0.30$)

| $k$ | Hypergeometric $P(X=k)$ | Binomial$(5, 0.3)$ $P(X=k)$ | Difference |
|-----|------------------------|------------------------------|------------|
| 0   | 0.1293                 | 0.1681                       | −0.0388    |
| 1   | 0.3874                 | 0.3602                       | +0.0272    |
| 2   | 0.3521                 | 0.3087                       | +0.0434    |
| 3   | 0.1174                 | 0.1323                       | −0.0149    |
| 4   | 0.0135                 | 0.0284                       | −0.0149    |
| 5   | 0.0002                 | 0.0024                       | −0.0022    |
| **Mean** | **1.500**         | **1.500**                    | 0          |
| **Var** | **0.888**          | **1.050**                    | −0.162 (FPC) |

**Observations:**
- Both have identical means ($nK/N = np = 1.5$).
- Hypergeometric has **smaller variance** by the FPC factor: $0.888 = 1.050 \times (20-5)/(20-1) = 1.050 \times 0.789$.
- Hypergeometric puts **less probability in the tails** (0 and 5) — sampling without replacement prevents extreme outcomes.
- As $N \to \infty$ with $K/N = p$ fixed, the two distributions converge exactly.

### Suggested App Features

- **Parameter inputs:** $N$, $K$, $n$ sliders (with constraints enforced: $0 \leq K \leq N$, $0 \leq n \leq N$).
- **Overlay toggle:** Show Hypergeometric PMF bars alongside Binomial$(n, K/N)$ PMF bars for direct visual comparison.
- **Statistics panel:** Display both means and variances side by side, highlighting the FPC factor.
- **Convergence demonstration:** Increase $N$ while holding $K/N = p$ constant — watch Hypergeometric converge to Binomial.
- **Probability calculator:** Input $k$, $a$, $b$ → compute all four probability types for both distributions simultaneously.