# Problem 6 — Dependence from Data

## Data Table

| Parcel Type          | Delayed (D) | Not Delayed (Dᶜ) | Total |
|----------------------|-------------|------------------|-------|
| Domestic (Iᶜ)        | 24          | 376              | 400   |
| International (I)    | 36          | 164              | 200   |
| **Total**            | **60**      | **540**          | **600** |

**Definitions:**
- I = the parcel is international
- D = the parcel is delayed

---

## Part 1 — Basic Probabilities

$$P(I) = \frac{200}{600} = \frac{1}{3} \approx \mathbf{0.3333}$$

$$P(D) = \frac{60}{600} = \mathbf{0.10}$$

$$P(I \cap D) = \frac{36}{600} = \mathbf{0.06}$$

---

## Part 2 — Conditional Probabilities

### P(D | I) — Probability of delay, given the parcel is international

$$P(D \mid I) = \frac{P(I \cap D)}{P(I)} = \frac{36/600}{200/600} = \frac{36}{200} = \mathbf{0.18}$$

### P(D | Iᶜ) — Probability of delay, given the parcel is domestic

$$P(D \mid I^c) = \frac{P(I^c \cap D)}{P(I^c)} = \frac{24/600}{400/600} = \frac{24}{400} = \mathbf{0.06}$$

---

## Part 3 — Are I and D Independent?

**No — I and D are dependent.**

### Method 1: Check P(I ∩ D) = P(I) · P(D)

$$P(I) \cdot P(D) = \frac{1}{3} \times 0.10 = 0.0\overline{3}$$

$$P(I \cap D) = 0.06$$

$$0.06 \neq 0.0\overline{3} \implies \text{not independent}$$

### Method 2: Check P(D | I) = P(D)

$$P(D \mid I) = 0.18 \neq 0.10 = P(D)$$

Knowing a parcel is international **changes** the probability of delay, confirming dependence.

---

## Part 4 — Does International Shipping Increase the Probability of Delay?

**Yes — substantially.**

| Group | Delay Rate |
|---|---|
| Domestic parcels: P(D \| Iᶜ) | **6%** |
| Overall: P(D) | **10%** |
| International parcels: P(D \| I) | **18%** |

International parcels are **3 times more likely** to be delayed than domestic parcels (18% vs. 6%). This is a strong and practically meaningful association — international shipping is a significant risk factor for delivery delays.

---

## Part 5 — P(I | D)

$$P(I \mid D) = \frac{P(I \cap D)}{P(D)} = \frac{36/600}{60/600} = \frac{36}{60} = \mathbf{0.60}$$

60% of all delayed parcels are international.

---

## Part 6 — Difference Between P(D | I) and P(I | D)

Although both probabilities involve the same two events, they answer **opposite questions**:

| Probability | Value | Question answered | Perspective |
|---|---|---|---|
| **P(D \| I) = 0.18** | 18% | "Given a parcel is international, how likely is it to be delayed?" | **Forward:** risk assessment — effect of shipping type on outcome |
| **P(I \| D) = 0.60** | 60% | "Given a parcel is delayed, how likely is it to be international?" | **Backward:** diagnosis — composition of the delayed group |

**Practical interpretation:**

- **P(D | I) = 0.18** is useful for **risk management**: if you know a parcel is being shipped internationally, you can assign an 18% delay probability. It quantifies the causal-direction question "does being international cause more delays?"

- **P(I | D) = 0.60** is useful for **post-hoc analysis**: if a delay has already occurred, it tells you that 60% of the time the culprit is an international shipment. It helps identify where delays are coming from, not predict them in advance.

These two quantities are related through **Bayes' theorem** but are numerically different and serve different analytical purposes.