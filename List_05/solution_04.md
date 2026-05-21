# Task 4 — Geometric Distribution

---

## Task 0: Experiment Description

**Experiment:** Perform independent Bernoulli trials, each with probability of success $p \in (0,1]$, until the **first success** occurs.

- **Sample space:**
$$\Omega = \{\omega : \omega \in \{F, S\}^* \text{ ending in } S\} = \{S,\ FS,\ FFS,\ FFFS,\ \ldots\}$$
  More formally, $\Omega = \{F^{k-1}S : k = 1, 2, 3, \ldots\}$ where $F$ = failure, $S$ = success.

- **Elementary outcome example:** $\omega = FFS$ — two failures followed by one success (first success on trial 3).

- **Random variable:** $X(\omega)$ = the trial number on which the first success occurs.
  - $X(S) = 1$, $X(FS) = 2$, $X(FFS) = 3$, etc.

---

## Task 1: PMF and CDF

### Probability Mass Function (PMF)

$$\boxed{P(X = k) = (1-p)^{k-1} p, \quad k = 1, 2, 3, \ldots}$$

**Reasoning:** To get the first success on trial $k$, we need $k-1$ failures (each with probability $1-p$) followed by 1 success (probability $p$).

### Cumulative Distribution Function (CDF)

$$\boxed{P(X \leq k) = 1 - (1-p)^k, \quad k = 1, 2, 3, \ldots}$$

**Derivation:**
$$P(X \leq k) = \sum_{j=1}^{k} (1-p)^{j-1}p = p \cdot \frac{1-(1-p)^k}{1-(1-p)} = 1-(1-p)^k$$

---

## Task 2: Support and Why It Is Infinite

**Support:** $\mathcal{S} = \{1, 2, 3, \ldots\} = \mathbb{Z}^+$

**Why infinite?** For any $p < 1$, there is always a nonzero probability $(1-p)^{k-1}p > 0$ that the first success occurs on trial $k$, for *every* $k \geq 1$. No matter how many consecutive failures occur, the next trial could still be a failure — the process never *guarantees* success by any finite trial. Therefore, the support must be unbounded (countably infinite).

> **Note:** Only when $p = 1$ does $X \equiv 1$ always (trivially, every trial succeeds), but the standard model assumes $0 < p < 1$.

---

## Task 3: PMF Graphs for Several Values of *p*

The PMF $P(X=k) = (1-p)^{k-1}p$ is a **decreasing geometric sequence** in $k$.

| $k$ | $p=0.2$ | $p=0.5$ | $p=0.8$ |
|-----|---------|---------|---------|
| 1   | 0.200   | 0.500   | 0.800   |
| 2   | 0.160   | 0.250   | 0.160   |
| 3   | 0.128   | 0.125   | 0.032   |
| 4   | 0.102   | 0.063   | 0.006   |
| 5   | 0.082   | 0.031   | 0.001   |
| 6   | 0.066   | 0.016   | ≈0      |
| 7   | 0.052   | 0.008   | ≈0      |
| 8   | 0.042   | 0.004   | ≈0      |

**Shape:** Each PMF starts at its highest point at $k=1$ (equal to $p$ itself) and decays exponentially. Small $p$ → slow decay (long flat tail); large $p$ → rapid decay (most mass at $k=1$).

---

## Task 4: CDF Graphs for the Same Values of *p*

The CDF $P(X \leq k) = 1-(1-p)^k$ is a **concave increasing** step function approaching 1.

| $k$ | $p=0.2$ | $p=0.5$ | $p=0.8$ |
|-----|---------|---------|---------|
| 1   | 0.200   | 0.500   | 0.800   |
| 2   | 0.360   | 0.750   | 0.960   |
| 3   | 0.488   | 0.875   | 0.992   |
| 4   | 0.590   | 0.938   | 0.998   |
| 5   | 0.672   | 0.969   | ≈1.000  |
| 10  | 0.893   | 0.999   | ≈1.000  |
| 20  | 0.988   | ≈1.000  | ≈1.000  |

**Shape:** All CDFs start below 1 and increase toward 1 asymptotically. Higher $p$ reaches near-1 much faster.

---

## Task 5: How the Graphs Change as *p* Varies

| Effect | Larger $p$ | Smaller $p$ |
|--------|-----------|------------|
| PMF at $k=1$ | Higher (closer to 1) | Lower |
| PMF decay rate | Faster (steeper drop-off) | Slower (longer tail) |
| CDF rise | Reaches ≈1 quickly | Rises slowly, long tail |
| Expected wait $E[X]=1/p$ | Shorter | Longer |

- **Large $p$ (e.g., 0.9):** Almost all probability is concentrated at $k=1$ and $k=2$. Success comes quickly.
- **Small $p$ (e.g., 0.1):** Probability is spread across many trials. You often wait a long time for success.
- The PMF always starts at its maximum ($k=1$) and is strictly decreasing — the geometric distribution is the **only memoryless discrete distribution**.

---

## Task 6: Computing Probabilities

Let $q = 1 - p$.

### $P(X = k)$
$$P(X = k) = q^{k-1}p$$

**Example** ($p = 0.3$, $k = 4$): $P(X=4) = 0.7^3 \times 0.3 = 0.343 \times 0.3 = 0.1029$

---

### $P(X \leq k)$
$$P(X \leq k) = 1 - q^k$$

**Example** ($p = 0.3$, $k = 4$): $P(X \leq 4) = 1 - 0.7^4 = 1 - 0.2401 = 0.7599$

---

### $P(X > k)$
$$P(X > k) = 1 - P(X \leq k) = q^k$$

**Example** ($p = 0.3$, $k = 4$): $P(X > 4) = 0.7^4 = 0.2401$

> This is the **memoryless property**: $P(X > k) = (1-p)^k$, i.e., the probability of needing more than $k$ trials equals the probability of $k$ consecutive failures.

---

### $P(a \leq X \leq b)$
$$P(a \leq X \leq b) = P(X \leq b) - P(X \leq a-1) = q^{a-1} - q^b$$

**Example** ($p = 0.3$, $a = 3$, $b = 6$):
$$P(3 \leq X \leq 6) = 0.7^{2} - 0.7^{6} = 0.49 - 0.1176 = 0.3724$$

---

## Task 7: Tail Probabilities in the Context of Waiting Time

The **tail probability** $P(X > k) = (1-p)^k$ represents:

> *The probability of waiting more than $k$ trials before seeing the first success.*

**Interpretation in waiting time:**
- Think of each trial as a time unit (e.g., one day, one call, one attempt).
- $P(X > k)$ = probability you must wait **longer than $k$ time units** for the first success.
- As $k$ increases, $(1-p)^k \to 0$, so long waits become increasingly unlikely — but are never impossible for $p < 1$.

**Memoryless property (key insight):**
$$P(X > m + n \mid X > m) = P(X > n) = (1-p)^n$$

*"Given that you've already waited $m$ trials without success, the probability of waiting at least $n$ more trials is the same as if you just started."* — past failures provide no information about future outcomes.

**Example:** A server receives requests with success probability $p = 0.4$ per attempt. The probability of still waiting after 5 attempts: $P(X > 5) = 0.6^5 \approx 0.078$ — only a ~7.8% chance of needing more than 5 attempts.

---

## Task 8: Practical Applications of the Geometric Model

| Application | Description |
|-------------|-------------|
| **Quality Control** | Number of items inspected before finding the first defect; $p$ = defect rate |
| **Network Engineering** | Number of packet retransmissions before a successful delivery; $p$ = success rate per attempt |
| **Epidemiology** | Number of contacts before a disease transmission event occurs; $p$ = transmission probability |
| **Finance / Insurance** | Number of days/periods until first claim or default event |
| **Clinical Trials** | Number of patients recruited until the first eligible participant is found |
| **Machine Learning** | Number of random hyperparameter searches until finding an acceptable model |
| **Reliability Engineering** | Number of trials of a component until first failure (with $p$ = failure probability per trial) |
| **Gambling** | Number of coin flips / dice rolls until a target outcome first appears |

**Common thread:** Any scenario involving **repeated independent trials** where you count until the **first occurrence** of a binary event is naturally modelled by the Geometric distribution.

---

## Task 9: Adding to a Comparison Application

To add the Geometric distribution to a family-comparison app, include the following:

### Parameters
- $p \in (0, 1]$ — probability of success on each trial

### Key Statistics
| Quantity | Formula |
|----------|---------|
| Mean | $E[X] = \dfrac{1}{p}$ |
| Variance | $\text{Var}(X) = \dfrac{1-p}{p^2}$ |
| Std. Dev. | $\sigma = \dfrac{\sqrt{1-p}}{p}$ |
| Skewness | $\dfrac{2-p}{\sqrt{1-p}}$ |
| MGF | $\dfrac{pe^t}{1-(1-p)e^t}$, for $t < -\ln(1-p)$ |

### Comparison Notes (vs. related distributions)
- **Negative Binomial$(r, p)$:** Geometric is the special case $r = 1$ (waiting for the 1st success; Negative Binomial waits for the $r$-th).
- **Exponential distribution:** The Geometric is the *discrete analogue* of the Exponential — both are memoryless, one in discrete time, one in continuous time.
- **Bernoulli$(p)$:** A single trial; Geometric counts how many Bernoulli trials until success.

### Suggested UI Controls
- Slider for $p \in (0, 1]$
- Display PMF bar chart and CDF step function side by side
- Overlay multiple $p$ values for comparison
- Computed statistics panel (mean, variance, $P(X \leq k)$ for user-specified $k$)