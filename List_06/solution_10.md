# Problem 10 — Comprehensive Problem: Event Algebra, Conditioning, Independence, and Bayes

## Data Table

| Group               | Completed (C) | Did Not Complete (Cᶜ) | Total |
|---------------------|---------------|----------------------|-------|
| Tutorial (T)        | 180           | 70                   | 250   |
| No Tutorial (Tᶜ)    | 120           | 130                  | 250   |
| **Total**           | **300**       | **200**              | **500** |

**Definitions:**
- T = the user received the tutorial
- C = the user completed onboarding

---

## Part 1 — Four Disjoint Regions

| Region | Count | Probability |
|--------|-------|-------------|
| P(T ∩ C)    | 180 | **0.36** |
| P(T ∩ Cᶜ)  | 70  | **0.14** |
| P(Tᶜ ∩ C)  | 120 | **0.24** |
| P(Tᶜ ∩ Cᶜ) | 130 | **0.26** |

> ✅ Check: 0.36 + 0.14 + 0.24 + 0.26 = **1.00** ✓

---

## Part 2 — Marginal and Union Probabilities

### P(T)
$$P(T) = P(T \cap C) + P(T \cap C^c) = 0.36 + 0.14 = \mathbf{0.50}$$

### P(C)
$$P(C) = P(T \cap C) + P(T^c \cap C) = 0.36 + 0.24 = \mathbf{0.60}$$

### P(T ∪ C) — Inclusion–exclusion
$$P(T \cup C) = P(T) + P(C) - P(T \cap C) = 0.50 + 0.60 - 0.36 = \mathbf{0.74}$$

74% of users either received the tutorial, completed onboarding, or both.

---

## Part 3 — Completion Rates by Tutorial Status

### P(C | T) — Completion rate for tutorial users
$$P(C \mid T) = \frac{180}{250} = \mathbf{0.72}$$

### P(C | Tᶜ) — Completion rate for non-tutorial users
$$P(C \mid T^c) = \frac{120}{250} = \mathbf{0.48}$$

| Group | Completion Rate |
|---|---|
| Received tutorial | **72%** |
| No tutorial | **48%** |
| Overall P(C) | **60%** |

---

## Part 4 — Tutorial Rates by Completion Status

### P(T | C) — Probability of having had the tutorial, given the user completed
$$P(T \mid C) = \frac{180}{300} = \mathbf{0.60}$$

### P(T | Cᶜ) — Probability of having had the tutorial, given the user did NOT complete
$$P(T \mid C^c) = \frac{70}{200} = \mathbf{0.35}$$

---

## Part 5 — Are T and C Independent?

**No — T and C are dependent.**

### Method 1: Check P(T ∩ C) = P(T) · P(C)

$$P(T) \cdot P(C) = 0.50 \times 0.60 = 0.30$$

$$P(T \cap C) = 0.36 \neq 0.30$$

### Method 2: Check P(C | T) = P(C)

$$P(C \mid T) = 0.72 \neq 0.60 = P(C)$$

Both methods confirm dependence. Knowing a user received the tutorial meaningfully changes the probability that they completed onboarding.

---

## Part 6 — Does the Tutorial Change the Probability of Completing Onboarding?

**Yes — substantially.**

| Group | Completion Rate | vs. Overall |
|---|---|---|
| Tutorial users | **72%** | +12pp above average |
| No tutorial | **48%** | −12pp below average |

Receiving the tutorial is associated with a **24 percentage-point increase** in the completion rate (72% vs. 48%). This is a large and practically meaningful effect — the tutorial appears to strongly support users in completing the onboarding process.

---

## Part 7 — Difference Between P(C | T) and P(T | C)

| Probability | Value | Conditions on | Question answered |
|---|---|---|---|
| **P(C \| T) = 0.72** | 72% | Tutorial status → outcome | "If a user got the tutorial, how likely are they to complete?" |
| **P(T \| C) = 0.60** | 60% | Outcome → tutorial status | "If a user completed, how likely is it they had the tutorial?" |

These probabilities have **opposite directions of conditioning** and serve completely different purposes:

- **P(C | T)** is **forward-looking** — it measures the effect of an intervention (tutorial) on an outcome (completion). It is useful for evaluating whether the tutorial works.

- **P(T | C)** is **backward-looking** — it describes the profile of successful users. Given that someone completed onboarding, it tells us how likely they were to have used the tutorial. It is useful for understanding who your completers are.

They are related through Bayes' theorem but are numerically different (0.72 ≠ 0.60) and answer fundamentally distinct questions.

---

## Part 8 — Interpretation in Words

### P(C | T) = 0.72
> "Among users who received the tutorial, **72% successfully completed the onboarding process**."

This is a statement about the **effectiveness of the tutorial**: it tells us the completion rate within the tutorial group, making it the right metric for evaluating whether offering the tutorial is beneficial.

### P(T | C) = 0.60
> "Among users who completed onboarding, **60% had received the tutorial**."

This is a statement about the **composition of the completers**: it tells us that the majority of people who finished onboarding had access to the tutorial. However, this cannot on its own tell us whether the tutorial caused their success — it only describes what the successful group looks like.

### Summary of all key results

| Quantity | Value | Interpretation |
|---|---|---|
| P(T) | 0.50 | Half of all users received a tutorial |
| P(C) | 0.60 | 60% of all users completed onboarding |
| P(T ∩ C) | 0.36 | 36% received tutorial AND completed |
| P(T ∪ C) | 0.74 | 74% received tutorial OR completed (or both) |
| P(C \| T) | **0.72** | Tutorial users: 72% completion rate |
| P(C \| Tᶜ) | **0.48** | Non-tutorial users: 48% completion rate |
| P(T \| C) | **0.60** | 60% of completers had the tutorial |
| P(T \| Cᶜ) | **0.35** | 35% of non-completers had the tutorial |
| Independent? | **No** | P(T)·P(C) = 0.30 ≠ P(T∩C) = 0.36 |