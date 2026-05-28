# Problem 4 — Inclusion–Exclusion and Double Counting

## Given Information

- Total employees surveyed: **200**
- Employees using Tool A: **130**
- Employees using Tool B: **90**
- Employees using **both** tools: **60**

**Definitions:**
- A = the employee uses Tool A
- B = the employee uses Tool B

---

## Part 1 — Basic Probabilities

$$P(A) = \frac{130}{200} = \mathbf{0.65}$$

$$P(B) = \frac{90}{200} = \mathbf{0.45}$$

$$P(A \cap B) = \frac{60}{200} = \mathbf{0.30}$$

---

## Part 2 — Inclusion–Exclusion: P(A ∪ B)

The inclusion–exclusion principle corrects for double-counting the intersection:

$$P(A \cup B) = P(A) + P(B) - P(A \cap B)$$

$$= 0.65 + 0.45 - 0.30 = \mathbf{0.80}$$

80% of employees use at least one of the two tools.

---

## Part 3 — Three Remaining Regions

The four disjoint regions of the sample space are A \ B, A ∩ B, B \ A, and Aᶜ ∩ Bᶜ.

### A \ B — Uses Tool A only (not B)

$$P(A \setminus B) = P(A) - P(A \cap B) = 0.65 - 0.30 = \mathbf{0.35}$$

### B \ A — Uses Tool B only (not A)

$$P(B \setminus A) = P(B) - P(A \cap B) = 0.45 - 0.30 = \mathbf{0.15}$$

### Aᶜ ∩ Bᶜ — Uses neither tool

$$P(A^c \cap B^c) = 1 - P(A \cup B) = 1 - 0.80 = \mathbf{0.20}$$

### Verification

| Region | Probability |
|---|---|
| A only (A \ B) | 0.35 |
| Both (A ∩ B) | 0.30 |
| B only (B \ A) | 0.15 |
| Neither (Aᶜ ∩ Bᶜ) | 0.20 |
| **Total** | **1.00 ✓** |

---

## Part 4 — Conditional Probabilities

### P(A | B) — Probability of using Tool A, given the employee uses Tool B

$$P(A \mid B) = \frac{P(A \cap B)}{P(B)} = \frac{0.30}{0.45} = \frac{2}{3} \approx \mathbf{0.6\overline{6}}$$

About **66.7%** of Tool B users also use Tool A.

### P(B | A) — Probability of using Tool B, given the employee uses Tool A

$$P(B \mid A) = \frac{P(A \cap B)}{P(A)} = \frac{0.30}{0.65} = \frac{6}{13} \approx \mathbf{0.4615}$$

About **46.2%** of Tool A users also use Tool B.

---

## Part 5 — Why P(A ∪ B) ≠ P(A) + P(B)

$$P(A) + P(B) = 0.65 + 0.45 = 1.10$$

$$P(A \cup B) = 0.80$$

$$1.10 \neq 0.80$$

The reason is that simply adding P(A) and P(B) **counts the overlap twice**. Any employee who uses both tools is included once in the 130 (Tool A count) and again in the 90 (Tool B count). To avoid double-counting, we must subtract the intersection:

$$P(A \cup B) = P(A) + P(B) - P(A \cap B) = 0.65 + 0.45 - 0.30 = 0.80$$

The difference is exactly P(A ∩ B) = 0.30, which is precisely the amount that was over-counted.

---

## Part 6 — Which Group Is Counted Twice in P(A) + P(B)?

The **60 employees who use both Tool A and Tool B** are counted twice.

- They are counted **once** in the 130 employees who use Tool A → contributing to P(A).
- They are counted **again** in the 90 employees who use Tool B → contributing to P(B).

This is exactly why the inclusion–exclusion principle subtracts P(A ∩ B) = 60/200 = 0.30 — to bring each employee back to being counted exactly once in P(A ∪ B).