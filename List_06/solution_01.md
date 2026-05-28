# Problem 1 — Event Algebra from a Two-Way Table

## Data Table

| Student Type            | Submits on Time (B) | Does Not Submit (Bᶜ) | Total |
|-------------------------|---------------------|----------------------|-------|
| Attends Regularly (A)   | 48                  | 12                   | 60    |
| Does Not Attend (Aᶜ)    | 22                  | 18                   | 40    |
| **Total**               | **70**              | **30**               | **100** |

**Definitions:**
- A = the student attends lectures regularly
- B = the student submits homework on time

---

## Part 1 — Four Disjoint Regions

Each probability is computed as (cell count) / (total):

| Region | Count | Probability |
|--------|-------|-------------|
| P(A ∩ B)   | 48 | **0.48** |
| P(A ∩ Bᶜ)  | 12 | **0.12** |
| P(Aᶜ ∩ B)  | 22 | **0.22** |
| P(Aᶜ ∩ Bᶜ) | 18 | **0.18** |

> ✅ Check: 0.48 + 0.12 + 0.22 + 0.18 = **1.00** ✓

---

## Part 2 — Marginal and Union Probabilities

### P(A)
$$P(A) = P(A \cap B) + P(A \cap B^c) = 0.48 + 0.12 = \mathbf{0.60}$$

### P(B)
$$P(B) = P(A \cap B) + P(A^c \cap B) = 0.48 + 0.22 = \mathbf{0.70}$$

### P(A ∪ B)
Using the addition rule:

$$P(A \cup B) = P(A) + P(B) - P(A \cap B) = 0.60 + 0.70 - 0.48 = \mathbf{0.82}$$

---

## Part 3 — Conditional Probabilities

### P(A | B)
$$P(A \mid B) = \frac{P(A \cap B)}{P(B)} = \frac{0.48}{0.70} = \frac{48}{70} \approx \mathbf{0.6857}$$

### P(B | A)
$$P(B \mid A) = \frac{P(A \cap B)}{P(A)} = \frac{0.48}{0.60} = \frac{48}{60} = \mathbf{0.80}$$

---

## Part 4 — Are A and B Mutually Exclusive?

**No.** Two events are mutually exclusive if they cannot occur simultaneously, i.e., P(A ∩ B) = 0.

$$P(A \cap B) = 0.48 \neq 0$$

Since 48 students both attend lectures regularly **and** submit homework on time, A and B clearly **can** occur together. Therefore, A and B are **not mutually exclusive**.

---

## Part 5 — Are A and B Independent?

**No.** Two events are independent if P(A ∩ B) = P(A) · P(B).

$$P(A) \cdot P(B) = 0.60 \times 0.70 = 0.42$$

$$P(A \cap B) = 0.48 \neq 0.42$$

Since 0.48 ≠ 0.42, A and B are **not independent**. Knowing that a student attends lectures regularly changes the probability that they submit homework on time (and vice versa).

---

## Part 6 — Interpretation of Conditional Probabilities

### P(A | B) ≈ 0.6857
> Among students who **submit homework on time**, approximately **68.6%** also **attend lectures regularly**.

### P(B | A) = 0.80
> Among students who **attend lectures regularly**, **80%** also **submit homework on time**.

**Comparison with marginals:**
- The unconditional probability of submitting on time is P(B) = 0.70.
- But given that a student attends regularly, this rises to P(B | A) = 0.80.

This confirms that attending lectures regularly is **positively associated** with submitting homework on time — students who attend regularly are more likely to submit on time than the general student population.