# Problem 5 — Independence from Data

## Data Table

| Account Type     | Watched (M) | Did Not Watch (Mᶜ) | Total |
|------------------|-------------|---------------------|-------|
| Premium (A)      | 84          | 36                  | 120   |
| Free (Aᶜ)        | 56          | 24                  | 80    |
| **Total**        | **140**     | **60**              | **200** |

**Definitions:**
- A = the user has a premium account
- M = the user watched a movie during the weekend

---

## Part 1 — Basic Probabilities

$$P(A) = \frac{120}{200} = \mathbf{0.60}$$

$$P(M) = \frac{140}{200} = \mathbf{0.70}$$

$$P(A \cap M) = \frac{84}{200} = \mathbf{0.42}$$

---

## Part 2 — Conditional Probabilities

### P(M | A) — Probability of watching a movie, given the user has a premium account

$$P(M \mid A) = \frac{P(A \cap M)}{P(A)} = \frac{84/200}{120/200} = \frac{84}{120} = \mathbf{0.70}$$

### P(M | Aᶜ) — Probability of watching a movie, given the user has a free account

$$P(M \mid A^c) = \frac{P(A^c \cap M)}{P(A^c)} = \frac{56/200}{80/200} = \frac{56}{80} = \mathbf{0.70}$$

---

## Part 3 — Are A and M Independent?

**Yes — A and M are independent.**

There are two equivalent ways to verify this:

### Method 1: Check P(A ∩ M) = P(A) · P(M)

$$P(A) \cdot P(M) = 0.60 \times 0.70 = 0.42$$

$$P(A \cap M) = 0.42$$

$$\boxed{0.42 = 0.42 \checkmark}$$

### Method 2: Check P(M | A) = P(M | Aᶜ) = P(M)

| Conditional probability | Value |
|---|---|
| P(M \| A) | **0.70** |
| P(M \| Aᶜ) | **0.70** |
| P(M) — unconditional | **0.70** |

All three are equal — knowing the account type gives no information about movie-watching behavior. Both methods confirm independence.

---

## Part 4 — What Does Independence Mean Here?

Independence of A and M means that **having a premium account has no effect on the likelihood of watching a movie over the weekend.**

In practical terms:

- A premium user has a **70%** chance of watching a movie this weekend.
- A free user also has a **70%** chance of watching a movie this weekend.
- The overall probability of watching is also **70%**.

Knowing someone's account type tells us nothing extra about their movie-watching behavior. The two characteristics vary completely separately in this dataset — account type and weekend viewing activity are **unrelated**.

> **Note:** This is a statistical finding from this particular dataset. It does not necessarily mean premium features have no real-world effect — it simply means the data shows no association between these two variables in this sample.