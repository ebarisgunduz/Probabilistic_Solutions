# Problem 9 — Law of Total Probability Without a Full Table

## Given Information

| Channel | Share of orders | Cancellation rate |
|---|---|---|
| Website (W) | P(W) = 0.50 | P(C \| W) = 0.04 |
| Mobile App (A) | P(A) = 0.35 | P(C \| A) = 0.06 |
| Phone (H) | P(H) = 0.15 | P(C \| H) = 0.10 |

**Definitions:**
- W = order via website, A = order via mobile app, H = order via phone
- C = the order is cancelled

---

## Part 1 — Why W, A, and H Form a Partition

W, A, and H form a partition of the sample space because:

1. **Mutually exclusive:** Every order arrives through exactly one channel — an order cannot simultaneously come through the website and the app. No two events overlap.

2. **Exhaustive:** Together they cover all possible orders:

$$P(W) + P(A) + P(H) = 0.50 + 0.35 + 0.15 = 1.00$$

Every order must come from one of these three channels, and no other channel exists. Both conditions are satisfied, so {W, A, H} is a valid partition.

---

## Part 2 — Law of Total Probability: P(C)

Since W, A, H partition the sample space:

$$P(C) = P(C \mid W)\,P(W) + P(C \mid A)\,P(A) + P(C \mid H)\,P(H)$$

$$= (0.04)(0.50) + (0.06)(0.35) + (0.10)(0.15)$$

$$= 0.020 + 0.021 + 0.015$$

$$= \mathbf{0.056}$$

**5.6% of all orders are cancelled.**

### Contribution of each channel to total cancellations:

| Channel | Cancellation rate | Volume share | Contribution to P(C) | Share of all cancellations |
|---|---|---|---|---|
| Website | 4% | 50% | 0.020 | **35.7%** |
| Mobile App | 6% | 35% | 0.021 | **37.5%** |
| Phone | 10% | 15% | 0.015 | **26.8%** |
| **Total** | | **100%** | **0.056** | **100%** |

---

## Part 3 — Posterior Probabilities via Bayes' Formula

Given that an order **was cancelled**, what is the probability it came from each channel?

### P(W | C)

$$P(W \mid C) = \frac{P(C \mid W)\,P(W)}{P(C)} = \frac{0.020}{0.056} = \frac{5}{14} \approx \mathbf{0.3571}$$

### P(A | C)

$$P(A \mid C) = \frac{P(C \mid A)\,P(A)}{P(C)} = \frac{0.021}{0.056} = \frac{3}{8} = \mathbf{0.375}$$

### P(H | C)

$$P(H \mid C) = \frac{P(C \mid H)\,P(H)}{P(C)} = \frac{0.015}{0.056} = \frac{15}{56} \approx \mathbf{0.2679}$$

> ✅ Check: 0.3571 + 0.375 + 0.2679 = **1.000** ✓

### Prior vs. Posterior comparison:

| Channel | Prior P(·) | Posterior P(· \| C) | Shift |
|---|---|---|---|
| Website | 0.500 | **0.357** | ↓ −14.3pp |
| Mobile App | 0.350 | **0.375** | ↑ +2.5pp |
| Phone | 0.150 | **0.268** | ↑ +11.8pp |

---

## Part 4 — Which Channel Is Most Likely Among Cancelled Orders?

**The mobile app (A)** is the most likely channel for a cancelled order:

$$P(A \mid C) = 0.375 > P(W \mid C) = 0.357 > P(H \mid C) = 0.268$$

Among all cancelled orders, 37.5% originated from the mobile app.

---

## Part 5 — Is This the Channel with the Highest Cancellation Rate?

**No.** The phone channel has the highest cancellation *rate* at **P(C | H) = 10%**, yet phone orders are the *least* likely source of a cancelled order at only P(H | C) ≈ 26.8%.

This distinction comes down to **volume vs. rate**:

| Channel | Cancellation rate | Order volume | Cancelled orders (out of 1000) |
|---|---|---|---|
| Website | 4% | 500 | **20** |
| Mobile App | 6% | 350 | **21** |
| Phone | 10% | 150 | **15** |

Even though phone orders cancel at the highest rate, the phone channel handles so few orders (only 15% of total) that it produces fewer absolute cancellations (15) than the website (20) or mobile app (21).

The mobile app wins because it combines a **moderately elevated cancellation rate** (6%) with a **large enough order volume** (35%) to produce the highest absolute number of cancellations.

> **Key lesson:** The probability of observing a cancelled order from a given channel (P(channel | C)) depends on both the cancellation rate P(C | channel) **and** the base rate P(channel). High rate × low volume can be outweighed by moderate rate × high volume.