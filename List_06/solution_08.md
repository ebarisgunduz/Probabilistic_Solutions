# Problem 8 — Bayes' Formula from a Table

## Data Table

| Transaction Type   | Marked Suspicious (S) | Not Marked (Sᶜ) | Total  |
|--------------------|----------------------|-----------------|--------|
| Fraudulent (F)     | 98                   | 2               | 100    |
| Legitimate (Fᶜ)    | 297                  | 9603            | 9900   |
| **Total**          | **395**              | **9605**        | **10000** |

**Definitions:**
- F = the transaction is fraudulent
- S = the transaction is marked suspicious

---

## Part 1 — Key Probabilities

### P(F) — Base rate of fraud

$$P(F) = \frac{100}{10{,}000} = \mathbf{0.01}$$

Only 1% of all transactions are fraudulent.

### P(S | F) — Sensitivity: probability the system flags a fraudulent transaction

$$P(S \mid F) = \frac{98}{100} = \mathbf{0.98}$$

The system correctly identifies 98% of fraudulent transactions.

### P(S | Fᶜ) — False positive rate: probability the system flags a legitimate transaction

$$P(S \mid F^c) = \frac{297}{9{,}900} = \mathbf{0.03}$$

The system incorrectly flags 3% of legitimate transactions.

---

## Part 2 — Law of Total Probability: P(S)

Since F and Fᶜ partition the sample space:

$$P(S) = P(S \mid F)\,P(F) + P(S \mid F^c)\,P(F^c)$$

$$= (0.98)(0.01) + (0.03)(0.99)$$

$$= 0.0098 + 0.0297 = \mathbf{0.0395}$$

> ✅ Verification: 395/10,000 = 0.0395 ✓

### Breakdown of the 395 flagged transactions:

| Source | Count | Share of flagged |
|---|---|---|
| True positives (fraud correctly flagged) | 98 | 24.8% |
| False positives (legitimate wrongly flagged) | 297 | 75.2% |
| **Total flagged** | **395** | **100%** |

---

## Part 3 — Bayes' Formula: P(F | S)

$$P(F \mid S) = \frac{P(S \mid F)\,P(F)}{P(S)}$$

$$= \frac{(0.98)(0.01)}{0.0395} = \frac{0.0098}{0.0395} \approx \mathbf{0.2481}$$

**Only about 24.8% of flagged transactions are actually fraudulent.**

---

## Part 4 — Are Most Suspicious Transactions Fraudulent or Legitimate?

**Most are legitimate.** Of the 395 flagged transactions:

| | Count | Percentage |
|---|---|---|
| Truly fraudulent | 98 | **24.8%** |
| Actually legitimate | 297 | **75.2%** |

Despite being flagged as suspicious, roughly **3 out of every 4** marked transactions are false alarms — legitimate transactions that the system incorrectly flagged.

---

## Part 5 — Why Does This Happen Even with a Highly Accurate System?

This is the **base rate fallacy** (also called the false positive paradox). The system performs impressively:

- It catches **98%** of all fraud (very high sensitivity)
- It only falsely flags **3%** of legitimate transactions (low false positive rate)

Yet the result is still dominated by false positives, because of the enormous **imbalance in group sizes**:

| Group | Size | Flag rate | Flagged |
|---|---|---|---|
| Fraudulent | 100 | 98% | **98** |
| Legitimate | 9,900 | 3% | **297** |

Even a small false positive rate of 3%, when applied to a large pool of 9,900 legitimate transactions, produces **297 false alarms** — far outnumbering the **98 true detections**. The rarity of fraud means the legitimate pool is ~99× larger, amplifying even a small error rate into a large absolute number of false positives.

---

## Part 6 — The Role of the Base Rate P(F)

The base rate P(F) = 0.01 is the **single most important factor** driving the result.

Bayes' formula makes this explicit:

$$P(F \mid S) = \frac{P(S \mid F) \cdot P(F)}{P(S \mid F) \cdot P(F) + P(S \mid F^c) \cdot P(F^c)}$$

When P(F) is very small, the numerator $P(S \mid F) \cdot P(F)$ stays small, while the denominator is dominated by the false positive term $P(S \mid F^c) \cdot P(F^c)$. This **pulls the posterior P(F | S) sharply toward zero**, regardless of how good the detector is.

**Intuition:** Imagine searching for a needle in a haystack. Even a near-perfect metal detector will produce more false beeps from metallic hay than true detections of the needle, simply because hay vastly outnumbers needles. The base rate is the "needles vs. hay" ratio — and it cannot be ignored.

> **Key lesson:** Classifier performance metrics like sensitivity and specificity are not enough. The base rate P(F) must always be taken into account when interpreting the results of any detection or diagnostic system.