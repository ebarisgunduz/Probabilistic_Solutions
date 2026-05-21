# Task 8 — Beta Distribution

---

## Task 0: Experiment Description

**Experiment:** Choose a point uniformly at random from the unit interval $[0,1]$, then re-weight the likelihood of each point according to a shape determined by parameters $\alpha$ and $\beta$. This models a **random proportion** or **random probability**.

- **Sample space:**
$$\Omega = [0, 1]$$
The sample space is the closed unit interval — a continuous, uncountably infinite set.

- **Probability measure on $\Omega$:** The Beta$(\alpha, \beta)$ distribution assigns measure via its PDF $f(x)$ (defined in Task 1). The probability of any single point is 0; probability is assigned to **intervals**.

- **Elementary outcome example:**
$$\omega = 0.73 \in [0,1]$$
This represents, for example, the fraction 73% — perhaps the proportion of voters supporting a candidate, or the conversion rate of a webpage.

- **Random variable:**
$$X(\omega) = \omega$$
The identity map: $X$ simply records the value of the drawn point. So $X \sim \text{Beta}(\alpha, \beta)$ directly models a random quantity constrained to $[0,1]$.

---

## Task 1: PDF and Parameters

### Parameters

| Symbol | Name | Constraint | Meaning |
|--------|------|-----------|---------|
| $\alpha$ | Shape parameter 1 | $\alpha > 0$ | Controls behaviour near $x = 0$ and overall left shape |
| $\beta$ | Shape parameter 2 | $\beta > 0$ | Controls behaviour near $x = 1$ and overall right shape |

### Probability Density Function (PDF)

$$\boxed{f(x;\alpha,\beta) = \frac{x^{\alpha-1}(1-x)^{\beta-1}}{B(\alpha,\beta)}, \quad x \in [0,1]}$$

where the **Beta function** $B(\alpha,\beta)$ is the normalizing constant:

$$B(\alpha,\beta) = \int_0^1 t^{\alpha-1}(1-t)^{\beta-1}\,dt = \frac{\Gamma(\alpha)\,\Gamma(\beta)}{\Gamma(\alpha+\beta)}$$

and $\Gamma(n) = (n-1)!$ for positive integers; $\Gamma(1/2) = \sqrt{\pi}$ for the general case.

### Cumulative Distribution Function (CDF)

$$F(x;\alpha,\beta) = \frac{B(x;\alpha,\beta)}{B(\alpha,\beta)} = I_x(\alpha,\beta)$$

where $B(x;\alpha,\beta) = \int_0^x t^{\alpha-1}(1-t)^{\beta-1}\,dt$ is the **incomplete Beta function** and $I_x(\alpha,\beta)$ is the **regularized incomplete Beta function**. No elementary closed form exists in general.

### Key Statistics

| Quantity | Formula |
|----------|---------|
| Mean | $E[X] = \dfrac{\alpha}{\alpha+\beta}$ |
| Mode | $\dfrac{\alpha-1}{\alpha+\beta-2}$ for $\alpha,\beta > 1$; at endpoints otherwise |
| Variance | $\text{Var}(X) = \dfrac{\alpha\beta}{(\alpha+\beta)^2(\alpha+\beta+1)}$ |
| Skewness | $\dfrac{2(\beta-\alpha)\sqrt{\alpha+\beta+1}}{(\alpha+\beta+2)\sqrt{\alpha\beta}}$ |
| Symmetry | Distribution is symmetric iff $\alpha = \beta$ |

---

## Task 2: Support

$$\text{Support} = [0, 1] \subset \mathbb{R}$$

**Why $[0,1]$?**
- The factor $x^{\alpha-1}$ requires $x \geq 0$ (would be undefined or complex for $x < 0$ when $\alpha < 1$).
- The factor $(1-x)^{\beta-1}$ requires $x \leq 1$.
- Together: $f(x) > 0$ only for $x \in (0,1)$, and the integral over $[0,1]$ equals 1 by construction of $B(\alpha,\beta)$.

**Boundary behaviour:**
- If $\alpha < 1$: $f(x) \to +\infty$ as $x \to 0^+$ (pole at left endpoint).
- If $\alpha > 1$: $f(0) = 0$ (density touches zero at left endpoint).
- If $\alpha = 1$: $f(0) = 1/B(\alpha,\beta)$ (finite, non-zero at boundary).
- Mirror behaviour at $x=1$ governed by $\beta$.

**Special cases within $[0,1]$:**

| $\alpha$ | $\beta$ | Distribution |
|----------|---------|-------------|
| 1 | 1 | Uniform$[0,1]$ |
| $n$ | 1 | Power distribution $f(x) = nx^{n-1}$ |
| $1/2$ | $1/2$ | Arcsine distribution (U-shaped) |

---

## Task 3: PDF Graphs for Several Parameter Choices

### Symmetric Densities ($\alpha = \beta$)

| Case | $\alpha=\beta$ | Shape | Mean | Description |
|------|---------------|-------|------|-------------|
| Uniform | 1 | Flat | 0.5 | $f(x)=1$, no preference |
| Mild bell | 2 | Gentle hill | 0.5 | Smooth unimodal hump |
| Sharp bell | 5 | Tall narrow hill | 0.5 | Concentrated at centre |
| U-shape | 0.5 | Bathtub | 0.5 | Mass near endpoints |

```
f(x) | Symmetric cases
 ∞   |  U    *         *    U     ← α=β=0.5 (U-shape)
     |
 3.0 |              *              ← α=β=5 (sharp bell)
 2.0 |           *     *
     |         *         *
 1.5 |        *           *       ← α=β=2 (gentle bell)
 1.0 |_______*_____________*_     ← α=β=1 (uniform)
 0.5 |      *               *
     +--0---------0.5---------1-> x
```

---

### Left-Skewed Densities ($\alpha > \beta$, mean $> 0.5$)

The density rises steeply toward $x=1$.

| $\alpha$ | $\beta$ | Mean | Mode | Description |
|----------|---------|------|------|-------------|
| 5 | 2 | 0.714 | 0.800 | Moderate left skew |
| 8 | 2 | 0.800 | 0.875 | Strong left skew |
| 2 | 1 | 0.667 | 1.000 | Monotone increasing |

```
f(x) | Left-skewed (α=5, β=2)
 3.0 |                   *
 2.5 |                 *
 2.0 |               *
 1.5 |            *
 1.0 |         *
 0.5 |    *
 0.0 |*
     +--0---------0.5---------1-> x
```

---

### Right-Skewed Densities ($\alpha < \beta$, mean $< 0.5$)

The density peaks near $x=0$ and decays toward $x=1$.

| $\alpha$ | $\beta$ | Mean | Mode | Description |
|----------|---------|------|------|-------------|
| 2 | 5 | 0.286 | 0.200 | Moderate right skew |
| 1 | 3 | 0.250 | 0.000 | Monotone decreasing |
| 0.5 | 5 | 0.091 | 0 (pole) | Heavy mass near 0 |

```
f(x) | Right-skewed (α=2, β=5)
 3.0 |*
 2.5 |  *
 2.0 |    *
 1.5 |       *
 1.0 |            *
 0.5 |                   *
 0.0 |                        *
     +--0---------0.5---------1-> x
```

---

### Density Concentrated Near Endpoints ($\alpha < 1$, $\beta < 1$)

When both $\alpha < 1$ and $\beta < 1$, the PDF diverges at both endpoints — a **U-shape** or **bathtub** distribution.

| $\alpha$ | $\beta$ | Shape |
|----------|---------|-------|
| 0.5 | 0.5 | Symmetric U (Arcsine) |
| 0.3 | 0.7 | Asymmetric U, steeper near 0 |
| 0.1 | 0.1 | Extreme spikes at both endpoints |

```
f(x) | U-shape (α=β=0.5, Arcsine)
  ∞  |*                         *
     |  *                     *
     |    *                 *
 0.5 |       *           *
     |            ***
     +--0---------0.5---------1-> x
```

**Interpretation:** Most probability mass is at or near 0 and 1 — the outcome is almost always "nearly 0" or "nearly 1" with rare intermediate values. Models an "extreme" or "bimodal-at-boundaries" proportion.

---

## Task 4: CDF Graphs

$F(x) = I_x(\alpha,\beta)$ — the regularized incomplete Beta function.

### CDF for Several Parameter Choices (numerical values)

| $x$ | $B(1,1)$ | $B(2,5)$ | $B(5,2)$ | $B(2,2)$ | $B(0.5,0.5)$ |
|-----|----------|----------|----------|----------|--------------|
| 0.0 | 0.000    | 0.000    | 0.000    | 0.000    | 0.000        |
| 0.1 | 0.100    | 0.469    | 0.000    | 0.028    | 0.205        |
| 0.2 | 0.200    | 0.737    | 0.001    | 0.104    | 0.295        |
| 0.3 | 0.300    | 0.874    | 0.006    | 0.216    | 0.369        |
| 0.4 | 0.400    | 0.953    | 0.026    | 0.352    | 0.435        |
| 0.5 | 0.500    | 0.984    | 0.109    | 0.500    | 0.500        |
| 0.6 | 0.600    | 0.995    | 0.267    | 0.648    | 0.565        |
| 0.7 | 0.700    | 0.999    | 0.526    | 0.784    | 0.631        |
| 0.8 | 0.800    | ≈1.000   | 0.794    | 0.896    | 0.705        |
| 0.9 | 0.900    | ≈1.000   | 0.960    | 0.972    | 0.795        |
| 1.0 | 1.000    | 1.000    | 1.000    | 1.000    | 1.000        |

**Shape notes:**
- **Uniform** ($\alpha=\beta=1$): straight diagonal line.
- **Right-skewed** ($\alpha=2, \beta=5$): CDF rises steeply at small $x$, flattens near 1.
- **Left-skewed** ($\alpha=5, \beta=2$): CDF stays near 0 for small $x$, rises sharply near 1.
- **Symmetric** ($\alpha=\beta=2$): S-shaped, symmetric about $(0.5, 0.5)$.
- **U-shaped** ($\alpha=\beta=0.5$): CDF rises fast early, flattens in middle, rises fast again near 1.

---

## Task 5: How Parameters Influence Shape and CDF Growth

### Rule of Thumb: $\alpha$ controls the left, $\beta$ controls the right

| Parameter change | Effect on PDF | Effect on CDF |
|----------------|--------------|---------------|
| $\alpha \uparrow$ (fix $\beta$) | Mode shifts right; left tail suppressed; less right-skew | CDF rises more slowly (mass shifts right) |
| $\beta \uparrow$ (fix $\alpha$) | Mode shifts left; right tail suppressed; less left-skew | CDF rises more quickly (mass shifts left) |
| Both $\uparrow$ equally | Distribution concentrates around mean $\alpha/(\alpha+\beta)$; variance decreases | CDF becomes steeper S-shape |
| Both $\downarrow$ toward 0 | U-shape intensifies; mass at endpoints | CDF rises fast, flat middle, rises fast again |
| $\alpha = \beta$ | Symmetric around 0.5 | CDF symmetric about $(0.5, 0.5)$ |
| $\alpha = 1, \beta = 1$ | Uniform — flat | Linear CDF |
| $\alpha < 1, \beta > 1$ | Decreasing monotone; pole at 0 | CDF rises very sharply from 0 |
| $\alpha > 1, \beta < 1$ | Increasing monotone; pole at 1 | CDF rises very slowly, then jumps near 1 |

### Variance and concentration

$$\text{Var}(X) = \frac{\alpha\beta}{(\alpha+\beta)^2(\alpha+\beta+1)}$$

As $\alpha + \beta \to \infty$ (with ratio fixed): Var $\to 0$ — distribution becomes **degenerate** at the mean $\alpha/(\alpha+\beta)$. Large $\alpha, \beta$ → highly concentrated. Small $\alpha, \beta$ → spread out or U-shaped.

---

## Task 6: Computing Probabilities

All probabilities for continuous distributions are **areas under the PDF**, computed via the regularized incomplete Beta function $I_x(\alpha,\beta)$.

Using $\alpha = 2$, $\beta = 5$ as the running example ($E[X] = 2/7 \approx 0.286$).

---

### $P(X \leq a)$

$$P(X \leq a) = F(a) = I_a(\alpha, \beta) = \int_0^a \frac{t^{\alpha-1}(1-t)^{\beta-1}}{B(\alpha,\beta)}\,dt$$

**Example** ($a = 0.3$):
$$P(X \leq 0.3) = I_{0.3}(2,5) = \boxed{0.874}$$

Interpretation: 87.4% of the distribution lies below 0.3 — consistent with right-skew (mode = 0.2).

**Example** ($a = 0.5$):
$$P(X \leq 0.5) = I_{0.5}(2,5) = \boxed{0.984}$$

---

### $P(X \geq a)$

$$P(X \geq a) = 1 - F(a) = 1 - I_a(\alpha,\beta)$$

**Example** ($a = 0.5$):
$$P(X \geq 0.5) = 1 - 0.984 = \boxed{0.016}$$

Only 1.6% of the distribution lies above 0.5 — the right tail is very thin for this right-skewed distribution.

**Example** ($a = 0.2$):
$$P(X \geq 0.2) = 1 - I_{0.2}(2,5) = 1 - 0.737 = \boxed{0.263}$$

---

### $P(a \leq X \leq b)$

$$P(a \leq X \leq b) = F(b) - F(a) = I_b(\alpha,\beta) - I_a(\alpha,\beta)$$

**Example** ($a=0.2$, $b=0.5$):
$$P(0.2 \leq X \leq 0.5) = I_{0.5}(2,5) - I_{0.2}(2,5) = 0.984 - 0.737 = \boxed{0.247}$$

**Example** ($a=0.1$, $b=0.4$):
$$P(0.1 \leq X \leq 0.4) = I_{0.4}(2,5) - I_{0.1}(2,5) = 0.953 - 0.469 = \boxed{0.484}$$

---

### Quick Reference

| Probability | Formula |
|------------|---------|
| $P(X \leq a)$ | $I_a(\alpha,\beta)$ |
| $P(X \geq a)$ | $1 - I_a(\alpha,\beta)$ |
| $P(X = a)$ | $0$ (continuous — single points have zero probability) |
| $P(a \leq X \leq b)$ | $I_b(\alpha,\beta) - I_a(\alpha,\beta)$ |

> **Note:** Because $X$ is continuous, $P(X \leq a) = P(X < a)$ and $P(X \geq a) = P(X > a)$. Strict vs non-strict inequalities make no difference.

---

## Task 7: Why Probabilities Are Areas Under the PDF

For a **continuous** random variable, the sample space is uncountably infinite — we cannot assign positive probability to individual points (there are too many of them; they would sum to infinity).

**Formal argument:**

If $P(X = x) = c > 0$ for each $x$ in any interval $[a,b]$, then:
$$P(a \leq X \leq b) \geq \sum_{x \in [a,b]} c = \infty \quad \text{(uncountably many terms)}$$
which contradicts $P(a \leq X \leq b) \leq 1$.

**Therefore:** $P(X = x) = 0$ for every single point $x$, and probability is only meaningful for **intervals**:

$$P(a \leq X \leq b) = \int_a^b f(x)\,dx$$

**Intuition:** Think of $f(x)$ as a **probability density** — the height of the PDF at $x$ tells you how densely packed probability is near $x$. Multiplying density by width (infinitesimally: $f(x)\,dx$) gives the probability in a tiny interval $[x, x+dx]$. Summing (integrating) over $[a,b]$ gives the total probability in that region.

**Geometric interpretation:**
- $P(X \leq a)$ = area under the PDF curve to the left of $a$.
- $P(a \leq X \leq b)$ = area of the PDF "slice" between $a$ and $b$.
- Total area under any PDF = 1 (certain event).

**Consequence for the Beta distribution:** Since $F(x) = I_x(\alpha,\beta)$ has no simple closed form, probabilities are computed numerically (e.g., scipy.stats.beta.cdf, R's pbeta, or statistical tables).

---

## Task 8: Practical Applications of the Beta Distribution

| Domain | Application | Parameters |
|--------|-------------|-----------|
| **Bayesian Statistics** | Prior/posterior distribution for an unknown probability $p$ after observing successes and failures | $\alpha-1$ = prior successes, $\beta-1$ = prior failures; updated by data |
| **A/B Testing** | Modelling uncertainty about conversion rates; posterior is Beta after observing clicks | $\alpha$=clicks+1, $\beta$=non-clicks+1 |
| **Project Management (PERT)** | Modelling task completion time as a fraction of max duration | $\alpha, \beta$ fitted to optimistic/pessimistic estimates |
| **Machine Learning** | Beta-Binomial model for overdispersed binary data; Latent Dirichlet Allocation (topic models) | Topic proportions modelled as Beta |
| **Reliability Engineering** | Modelling proportion of time a system is operational | $\alpha, \beta$ fitted to operational/downtime data |
| **Epidemiology** | Prior on disease prevalence; posterior after survey | Updated Beta posterior after testing |
| **Finance** | Modelling recovery rates on defaulted loans (bounded between 0 and 1) | Fitted $\alpha, \beta$ from historical recovery data |
| **Psychology** | Modelling proportions (e.g., fraction of time spent on a task) | Fitted to bounded response data |
| **Ecology** | Species proportions in community composition (Dirichlet = multivariate Beta) | Relative abundance modelling |
| **Quality Control** | Proportion of defective items in a batch | Bayesian updating of defect rate |

**Why Beta is special for proportions:**
- **Conjugate prior** to the Binomial: if $p \sim \text{Beta}(\alpha, \beta)$ and we observe $s$ successes in $n$ trials, the posterior is $p \mid \text{data} \sim \text{Beta}(\alpha+s,\, \beta+n-s)$. This makes Bayesian updating trivially easy.
- **Flexible shape:** Can model virtually any unimodal or U-shaped distribution on $[0,1]$ just by tuning two parameters.

---

## Task 9: Application Design — Parameter Sliders

### Suggested UI Controls

- **Sliders:** $\alpha \in (0, 10]$ and $\beta \in (0, 10]$, step = 0.1, with live readout.
- **Side-by-side:** PDF plot (smooth curve) | CDF plot (smooth S-curve or distorted S).
- **Shape label:** Auto-detect and display shape type:
  - $\alpha = \beta = 1$ → "Uniform"
  - $\alpha = \beta > 1$ → "Symmetric bell"
  - $\alpha < 1$, $\beta < 1$ → "U-shaped (bathtub)"
  - $\alpha > 1$, $\beta > 1$, $\alpha > \beta$ → "Left-skewed"
  - $\alpha > 1$, $\beta > 1$, $\alpha < \beta$ → "Right-skewed"
  - $\alpha < 1$, $\beta \geq 1$ → "Monotone decreasing"
  - $\alpha \geq 1$, $\beta < 1$ → "Monotone increasing"
- **Statistics panel:** Live $E[X]$, Mode, Var$(X)$, Skewness.
- **Probability calculator:** Input $a$, $b$ → output $P(X \leq a)$, $P(X \geq a)$, $P(a \leq X \leq b)$.
- **Bayesian update demo:** Input observed successes $s$ and failures $f$; show how Beta$(\alpha, \beta)$ prior updates to Beta$(\alpha+s, \beta+f)$ posterior.

### Shape Map: $(\alpha, \beta)$ parameter space

```
β
↑
10|  L  L  L  L  B  R  R  R  R  R
 8|  L  L  L  L  B  R  R  R  R  R
 6|  L  L  L  B  B  R  R  R  R  R
 4|  L  L  B  B  S  R  R  R  R
 2|  L  B  S  S  S  S  R  R  R
 1|  MI U  U  U  U  U  U  U  MD
0.5| MI U  U  U  U  U  U  U  MD
   +--0.5-1--2--3--4--5--6--8-10-> α

L  = Left-skewed (α>β, both>1)
R  = Right-skewed (α<β, both>1)
B  = Bell / symmetric (α≈β>1)
S  = Symmetric (α=β)
U  = U-shaped (both<1)
MI = Monotone increasing (α<1, β≥1)
MD = Monotone decreasing (α≥1, β<1)
```

### Implementation Pseudocode

```python
from scipy.stats import beta as beta_dist
import numpy as np

def beta_pdf(alpha, beta, n_points=200):
    x = np.linspace(0, 1, n_points)
    y = beta_dist.pdf(x, alpha, beta)
    return x, y

def beta_cdf(alpha, beta, n_points=200):
    x = np.linspace(0, 1, n_points)
    y = beta_dist.cdf(x, alpha, beta)
    return x, y

def prob_interval(alpha, beta, a, b):
    """P(a <= X <= b)"""
    return beta_dist.cdf(b, alpha, beta) - beta_dist.cdf(a, alpha, beta)

def bayesian_update(alpha_prior, beta_prior, successes, failures):
    """Conjugate update: Beta(α,β) prior + data → Beta(α+s, β+f) posterior"""
    return alpha_prior + successes, beta_prior + failures

# Example: prior Beta(1,1) + 7 successes, 3 failures → posterior Beta(8,4)
a_post, b_post = bayesian_update(1, 1, 7, 3)
# a_post=8, b_post=4, E[X]=8/12=0.667
```

### Comparison Table for Key Parameter Choices

| $(\alpha, \beta)$ | Mean | Variance | Mode | Shape |
|-------------------|------|----------|------|-------|
| $(1, 1)$ | 0.500 | 0.0833 | Any | Uniform |
| $(0.5, 0.5)$ | 0.500 | 0.1250 | 0, 1 | U-shaped (Arcsine) |
| $(2, 2)$ | 0.500 | 0.0500 | 0.500 | Symmetric bell |
| $(5, 5)$ | 0.500 | 0.0227 | 0.500 | Narrow symmetric bell |
| $(2, 5)$ | 0.286 | 0.0265 | 0.200 | Right-skewed |
| $(5, 2)$ | 0.714 | 0.0265 | 0.800 | Left-skewed |
| $(8, 2)$ | 0.800 | 0.0145 | 0.875 | Strongly left-skewed |
| $(0.5, 5)$ | 0.091 | 0.0075 | 0 (pole) | Extreme right mass |
| $(10,10)$ | 0.500 | 0.0119 | 0.500 | Very narrow, nearly Normal |