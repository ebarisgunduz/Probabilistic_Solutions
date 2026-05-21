# Task 2 — Discrete Distribution Given by a CDF Table

## Given CDF Table

| $x$ | $-1$ | $0$ | $2$ | $4$ | $6$ |
|-----|------|-----|-----|-----|-----|
| $F(x)$ | 0.15 | 0.35 | 0.60 | 0.85 | 1.00 |

where $F(x) = P(X \leq x)$.

---

## Task 0 — Construct a Finite Probability Space

**Underlying random experiment:**
Draw one element at random from the set $\Omega$ according to a probability measure $P$.

**Sample space:**
$$\Omega = \{\omega_1,\, \omega_2,\, \omega_3,\, \omega_4,\, \omega_5\}$$

**Probability measure on $\Omega$:**

| $\omega$ | $\omega_1$ | $\omega_2$ | $\omega_3$ | $\omega_4$ | $\omega_5$ |
|----------|-----------|-----------|-----------|-----------|-----------|
| $P(\{\omega_i\})$ | 0.15 | 0.20 | 0.25 | 0.25 | 0.15 |

**Random variable $X : \Omega \to \mathbb{R}$:**

$$X(\omega_1) = -1,\quad X(\omega_2) = 0,\quad X(\omega_3) = 2,\quad X(\omega_4) = 4,\quad X(\omega_5) = 6$$

**Support of $X$:**
$$\text{supp}(X) = \{-1,\; 0,\; 2,\; 4,\; 6\}$$

> **Note:** The sample space $\Omega$ consists of abstract elementary outcomes $\omega_i$, whereas the support consists of the real values that $X$ assigns to them. Do not confuse the two.

---

## Task 1 — Reconstruct the PMF from the Jumps of the CDF

For a discrete distribution, the PMF is recovered by computing the **jump size** at each point of the support:

$$p(x_k) = P(X = x_k) = F(x_k) - F(x_k^-)$$

where $F(x_k^-) = \lim_{x \nearrow x_k} F(x)$ is the left-hand limit just before the jump.

**Computation:**

| $x_k$ | $F(x_k)$ | $F(x_k^-)$ | $p(x_k) = F(x_k) - F(x_k^-)$ |
|--------|-----------|-------------|-------------------------------|
| $-1$ | $0.15$ | $0$ | $\mathbf{0.15}$ |
| $0$ | $0.35$ | $0.15$ | $\mathbf{0.20}$ |
| $2$ | $0.60$ | $0.35$ | $\mathbf{0.25}$ |
| $4$ | $0.85$ | $0.60$ | $\mathbf{0.25}$ |
| $6$ | $1.00$ | $0.85$ | $\mathbf{0.15}$ |

**Verification:** $\;0.15 + 0.20 + 0.25 + 0.25 + 0.15 = 1.00$ ✓

**PMF in formula form:**

$$p(x) = \begin{cases} 0.15 & x = -1 \\ 0.20 & x = 0 \\ 0.25 & x = 2 \\ 0.25 & x = 4 \\ 0.15 & x = 6 \\ 0 & \text{otherwise} \end{cases}$$

---

## Task 2 — Graph of the PMF

Each bar represents $P(X = x_k)$. The height equals the probability directly.

```
P(X=x)
 0.30 |
 0.25 |        ██      ██
 0.20 |   ██
 0.15 | ██                   ██
 0.10 |
 0.05 |
 0.00 +---+----+-------+-------+---→ x
       -1   0       2       4   6
```

**Key properties:**
- All bars are non-negative: $p(x) \geq 0$
- The bars sum to 1: $\sum_k p(x_k) = 1$
- There is no bar outside the support

---

## Task 3 — CDF Graph (Stepwise / Càdlàg)

The CDF of a discrete variable is a **right-continuous step function** (càdlàg). It is constant between jumps and jumps upward at each support point.

```
F(x)
1.00 |                         ●────────────────→
0.85 |               ●─────────○
0.60 |        ●──────○
0.35 |   ●────○
0.15 | ●─○
0.00 |──○
     +──┬────┬───────┬───────┬──→ x
       -1    0       2       4   6
```

**Convention:**
- `●` = closed point (value included, right-continuous)
- `○` = open point (value not included from the left)
- The function is constant on each interval $[x_k, x_{k+1})$

---

## Task 4 — Points Where the CDF Jumps

The CDF jumps at every point in the support of $X$:

$$x \in \{-1,\; 0,\; 2,\; 4,\; 6\}$$

Between these points the CDF is **constant** (flat). Outside the support:
- $F(x) = 0$ for all $x < -1$
- $F(x) = 1$ for all $x \geq 6$

---

## Task 5 — Why the Jump Size Equals the Probability

**Explanation:**

By definition of the CDF:
$$F(x) = P(X \leq x) = \sum_{x_k \leq x} p(x_k)$$

The jump at point $x_k$ is:
$$\Delta F(x_k) = F(x_k) - F(x_k^-) = \sum_{x_j \leq x_k} p(x_j) - \sum_{x_j < x_k} p(x_j) = p(x_k)$$

The two sums differ by exactly one term: the probability $p(x_k) = P(X = x_k)$. Therefore, the jump size **is** the probability of that value. This is not a coincidence — it is the precise relationship between the PMF and CDF for discrete distributions.

---

## Task 6 — Computing Probabilities Using the CDF

Let $a = 2$ and $b = 4$ for the interval examples.

### $P(X \leq a)$ — directly from the CDF

$$P(X \leq 2) = F(2) = \boxed{0.60}$$

### $P(X < a)$ — use the left-hand limit

$$P(X < 2) = F(2^-) = F(0) = \boxed{0.35}$$

> Since $X$ is discrete, $P(X < 2)$ excludes the value $2$ itself, so we use the CDF evaluated just before $x = 2$.

### $P(X = a)$ — the jump size

$$P(X = 2) = F(2) - F(2^-) = 0.60 - 0.35 = \boxed{0.25}$$

### $P(a < X \leq b)$ — increment of the CDF

$$P(2 < X \leq 4) = F(4) - F(2) = 0.85 - 0.60 = \boxed{0.25}$$

> This equals $P(X = 4) = 0.25$, because 4 is the only support point in $(2,4]$.

### $P(X > a)$ — complement rule

$$P(X > 2) = 1 - F(2) = 1 - 0.60 = \boxed{0.40}$$

### Summary Table

| Expression | Formula | Result |
|-----------|---------|--------|
| $P(X \leq 2)$ | $F(2)$ | $0.60$ |
| $P(X < 2)$ | $F(2^-)$ | $0.35$ |
| $P(X = 2)$ | $F(2) - F(2^-)$ | $0.25$ |
| $P(2 < X \leq 4)$ | $F(4) - F(2)$ | $0.25$ |
| $P(X > 4)$ | $1 - F(4)$ | $0.15$ |

---

## Task 7 — PMF vs CDF: What Each Makes Immediate

| Question | PMF | CDF |
|----------|-----|-----|
| $P(X = x_k)$ | ✅ Read directly from the bar/table | ⚠️ Must compute a jump: $F(x_k) - F(x_k^-)$ |
| $P(X \leq a)$ | ⚠️ Must sum all $p(x_k)$ for $x_k \leq a$ | ✅ Read directly: $F(a)$ |
| $P(a < X \leq b)$ | ⚠️ Must sum over the interval | ✅ Immediate: $F(b) - F(a)$ |
| $P(X > a)$ | ⚠️ Must sum the tail | ✅ Immediate: $1 - F(a)$ |
| Shape / symmetry | ✅ Visually clear | ⚠️ Harder to read from a step function |
| Support points | ✅ Visible as non-zero bars | ✅ Visible as jump locations |

**Conclusion:** The PMF is more intuitive for reading individual probabilities and the shape of the distribution. The CDF is more powerful for computing cumulative or interval probabilities without summing.

---

## Task 8 — Extension: CDF Input Mode (Application Design)

To extend an interactive application to also accept CDF input, the following design is proposed:

**Input mode toggle:** Allow the user to choose between:
1. **PMF mode** — enter $(x_k, p_k)$ pairs directly
2. **CDF mode** — enter $(x_k, F(x_k))$ pairs from a table

**Conversion logic (CDF → PMF):**

```
Given: sorted support values x₁ < x₂ < ... < xₙ and CDF values F(x₁), ..., F(xₙ)

p(x₁) = F(x₁)
p(xₖ) = F(xₖ) - F(xₖ₋₁)   for k = 2, ..., n
```

**Validation checks:**
- $F(x_n) = 1$ (CDF must reach 1)
- $F$ must be non-decreasing: $F(x_k) \geq F(x_{k-1})$
- All computed $p(x_k) \geq 0$

**Output (same in both modes):**
- PMF bar chart
- CDF step graph
- Probability calculator for $P(X \leq a)$, $P(X = a)$, $P(a < X \leq b)$, $P(X > a)$