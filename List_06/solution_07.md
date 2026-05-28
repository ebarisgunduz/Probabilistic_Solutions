# Problem 7 — Conditional Probability with Three Categories

## Data Table

| Activity Level  | Renewed (R) | Did Not Renew (Rᶜ) | Total |
|-----------------|-------------|---------------------|-------|
| High (H)        | 80          | 20                  | 100   |
| Medium (M)      | 90          | 60                  | 150   |
| Low (L)         | 30          | 120                 | 150   |
| **Total**       | **200**     | **200**             | **400** |

**Definitions:**
- H = high activity, M = medium activity, L = low activity
- R = the customer renewed the subscription

---

## Part 1 — Why H, M, and L Form a Partition

A collection of events forms a **partition** of the sample space if the events are:

1. **Mutually exclusive** — no customer can belong to more than one activity level simultaneously. A customer is classified as exactly one of: high, medium, or low activity.

2. **Exhaustive** — every customer belongs to at least one group. Together they cover all 400 customers: 100 + 150 + 150 = 400.

Since H, M, and L satisfy both conditions, they partition the sample space. Every customer falls into exactly one category with no overlaps and no gaps.

---

## Part 2 — Prior Probabilities (Marginal)

$$P(H) = \frac{100}{400} = \mathbf{0.25}$$

$$P(M) = \frac{150}{400} = \mathbf{0.375}$$

$$P(L) = \frac{150}{400} = \mathbf{0.375}$$

> ✅ Check: 0.25 + 0.375 + 0.375 = **1.00** ✓

---

## Part 3 — Conditional Renewal Rates

### P(R | H) — Renewal rate for high-activity customers

$$P(R \mid H) = \frac{80}{100} = \mathbf{0.80}$$

### P(R | M) — Renewal rate for medium-activity customers

$$P(R \mid M) = \frac{90}{150} = \mathbf{0.60}$$

### P(R | L) — Renewal rate for low-activity customers

$$P(R \mid L) = \frac{30}{150} = \mathbf{0.20}$$

| Activity Level | Renewal Rate |
|---|---|
| High | **80%** |
| Medium | **60%** |
| Low | **20%** |

A clear trend: renewal rate drops sharply as activity level decreases.

---

## Part 4 — Law of Total Probability: P(R)

Since H, M, and L partition the sample space:

$$P(R) = P(R \mid H)\,P(H) + P(R \mid M)\,P(M) + P(R \mid L)\,P(L)$$

$$= (0.80)(0.25) + (0.60)(0.375) + (0.20)(0.375)$$

$$= 0.200 + 0.225 + 0.075$$

$$= \mathbf{0.50}$$

> ✅ Verification: 200/400 = 0.50 ✓

Each term shows how much each activity group contributes to the overall renewal rate:

| Group | Contribution |
|---|---|
| High: 0.80 × 0.25 | 0.200 |
| Medium: 0.60 × 0.375 | 0.225 |
| Low: 0.20 × 0.375 | 0.075 |
| **Total P(R)** | **0.500** |

---

## Part 5 — Posterior Probabilities via Bayes' Theorem

Given that a customer **renewed**, what is the probability they belong to each activity group?

$$P(H \mid R) = \frac{P(R \mid H)\,P(H)}{P(R)} = \frac{0.80 \times 0.25}{0.50} = \frac{0.200}{0.50} = \mathbf{0.40}$$

$$P(M \mid R) = \frac{P(R \mid M)\,P(M)}{P(R)} = \frac{0.60 \times 0.375}{0.50} = \frac{0.225}{0.50} = \mathbf{0.45}$$

$$P(L \mid R) = \frac{P(R \mid L)\,P(L)}{P(R)} = \frac{0.20 \times 0.375}{0.50} = \frac{0.075}{0.50} = \mathbf{0.15}$$

> ✅ Check: 0.40 + 0.45 + 0.15 = **1.00** ✓

### Comparison: Prior vs. Posterior

| Activity | Prior P(·) | Posterior P(· \| R) | Shift |
|---|---|---|---|
| High | 0.250 | **0.400** | ↑ +15pp |
| Medium | 0.375 | **0.450** | ↑ +7.5pp |
| Low | 0.375 | **0.150** | ↓ −22.5pp |

After conditioning on renewal, the composition shifts dramatically away from low-activity customers and toward high-activity customers.

---

## Part 6 — Difference Between P(R | H) and P(H | R)

| Probability | Value | Question answered | Direction |
|---|---|---|---|
| **P(R \| H) = 0.80** | 80% | "Given a customer has high activity, how likely are they to renew?" | Forward: **predicting renewal from activity** |
| **P(H \| R) = 0.40** | 40% | "Given a customer renewed, how likely are they to be a high-activity user?" | Backward: **profiling renewers** |

**In plain language:**

- **P(R | H) = 0.80** answers a **predictive** question: if you know a customer's activity level, you can forecast their renewal likelihood. It is useful for churn risk models — high-activity customers have an 80% renewal rate.

- **P(H | R) = 0.40** answers a **diagnostic** question: looking back at the pool of customers who did renew, 40% of them turn out to be high-activity. It describes the makeup of the renewing segment — useful for understanding who your retained customers are.

The two probabilities condition on opposite events and serve opposite analytical purposes, even though they involve the same pair of events H and R.