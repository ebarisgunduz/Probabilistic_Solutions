# Problem 2 — Four Regions of a Sample Space

## Data Table

| Ticket Type     | Solved (S) | Not Solved (Sᶜ) | Total |
|-----------------|------------|-----------------|-------|
| Technical (T)   | 90         | 60              | 150   |
| Non-technical (Tᶜ) | 160     | 40              | 200   |
| **Total**       | **250**    | **100**         | **350** |

**Definitions:**
- T = the ticket is technical
- S = the ticket was solved during the first contact

---

## Part 1 — Four Disjoint Regions

Each probability = (cell count) / 350:

| Region       | Count | Probability           |
|--------------|-------|-----------------------|
| P(T ∩ S)     | 90    | 90/350 = **≈ 0.2571** |
| P(T ∩ Sᶜ)   | 60    | 60/350 = **≈ 0.1714** |
| P(Tᶜ ∩ S)   | 160   | 160/350 = **≈ 0.4571** |
| P(Tᶜ ∩ Sᶜ) | 40    | 40/350 = **≈ 0.1143** |

---

## Part 2 — Verification (Sum = 1)

$$\frac{90 + 60 + 160 + 40}{350} = \frac{350}{350} = \mathbf{1.00} \checkmark$$

All four disjoint regions cover the entire sample space, so their probabilities must and do sum to 1.

---

## Part 3 — Union Probabilities

### P(T ∪ S)

$$P(T \cup S) = P(T) + P(S) - P(T \cap S)$$

$$= \frac{150}{350} + \frac{250}{350} - \frac{90}{350} = \frac{310}{350} = \frac{31}{35} \approx \mathbf{0.8857}$$

### P(Tᶜ ∪ S)

$$P(T^c \cup S) = P(T^c) + P(S) - P(T^c \cap S)$$

$$= \frac{200}{350} + \frac{250}{350} - \frac{160}{350} = \frac{290}{350} = \frac{29}{35} \approx \mathbf{0.8286}$$

---

## Part 4 — Conditional Probabilities

### P(S | T)

$$P(S \mid T) = \frac{P(T \cap S)}{P(T)} = \frac{90/350}{150/350} = \frac{90}{150} = \mathbf{0.60}$$

### P(S | Tᶜ)

$$P(S \mid T^c) = \frac{P(T^c \cap S)}{P(T^c)} = \frac{160/350}{200/350} = \frac{160}{200} = \mathbf{0.80}$$

---

## Part 5 — Does Being Technical Change the Probability of Being Solved?

**Yes.** Compare the three probabilities:

| Probability | Value |
|---|---|
| P(S) — overall first-contact resolution rate | 250/350 ≈ **0.7143** |
| P(S \| T) — given ticket is technical | **0.60** |
| P(S \| Tᶜ) — given ticket is non-technical | **0.80** |

Being a technical ticket **lowers** the probability of first-contact resolution from ~71.4% to **60%**, while being non-technical **raises** it to **80%**.

Since P(S | T) ≠ P(S), the events T and S are **not independent** — knowing a ticket is technical gives us meaningful information about the likelihood it will be resolved on first contact.

> **Conclusion:** Technical tickets are harder to resolve immediately; they are 20 percentage points less likely to be solved on first contact than non-technical tickets.