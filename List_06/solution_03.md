# Problem 3 — Conditional Probabilities Are Not Symmetric

## Data Table

| User Behavior         | Passed Quiz (Q) | Did Not Pass (Qᶜ) | Total |
|-----------------------|-----------------|-------------------|-------|
| Watched Lecture (W)   | 72              | 18                | 90    |
| Did Not Watch (Wᶜ)    | 28              | 32                | 60    |
| **Total**             | **100**         | **50**            | **150** |

**Definitions:**
- W = the user watched the lecture
- Q = the user passed the quiz

---

## Part 1 — P(Q | W) and P(W | Q)

### P(Q | W) — Probability of passing the quiz, given the user watched the lecture

$$P(Q \mid W) = \frac{P(W \cap Q)}{P(W)} = \frac{72/150}{90/150} = \frac{72}{90} = \mathbf{0.80}$$

80% of users who watched the lecture passed the quiz.

### P(W | Q) — Probability of having watched the lecture, given the user passed the quiz

$$P(W \mid Q) = \frac{P(W \cap Q)}{P(Q)} = \frac{72/150}{100/150} = \frac{72}{100} = \mathbf{0.72}$$

72% of users who passed the quiz had watched the lecture.

---

## Part 2 — P(Q | Wᶜ) and P(W | Qᶜ)

### P(Q | Wᶜ) — Probability of passing, given the user did NOT watch the lecture

$$P(Q \mid W^c) = \frac{P(W^c \cap Q)}{P(W^c)} = \frac{28/150}{60/150} = \frac{28}{60} = \frac{7}{15} \approx \mathbf{0.4667}$$

Only ~46.7% of users who skipped the lecture passed the quiz.

### P(W | Qᶜ) — Probability of having watched, given the user did NOT pass the quiz

$$P(W \mid Q^c) = \frac{P(W \cap Q^c)}{P(Q^c)} = \frac{18/150}{50/150} = \frac{18}{50} = \mathbf{0.36}$$

36% of users who failed the quiz had actually watched the lecture.

---

## Part 3 — Why P(Q | W) and P(W | Q) Answer Different Questions

Although both probabilities involve the same two events W and Q, they **condition on opposite events** and therefore address fundamentally different questions:

| Probability | Question it answers | Perspective |
|---|---|---|
| **P(Q \| W) = 0.80** | "If a user watches the lecture, how likely are they to pass?" | Forward-looking: **effect of watching** |
| **P(W \| Q) = 0.72** | "If a user passed the quiz, how likely is it they watched first?" | Backward-looking: **profile of passers** |

The asymmetry is clear from the numbers: P(Q | W) = 0.80 ≠ P(W | Q) = 0.72. Conditional probability is **not commutative** — swapping the condition changes the question entirely and produces a different answer.

---

## Part 4 — Which Probability Is More Useful for Assessing Whether Watching Helps?

**P(Q | W) = 0.80** is the more useful probability here.

To evaluate whether watching the lecture **causes** (or is associated with) better quiz performance, we need to compare outcomes **within each group**:

| Group | Pass Rate |
|---|---|
| Watched lecture: P(Q \| W) | **80.0%** |
| Did not watch: P(Q \| Wᶜ) | **46.7%** |
| Overall: P(Q) | 66.7% |

The 33-percentage-point gap between watchers and non-watchers directly answers the question: **watching the lecture is strongly associated with passing the quiz.**

P(W | Q) cannot answer this — it only tells us what proportion of passers watched, not whether watching improved their odds.

---

## Part 5 — Which Probability Is More Useful for Describing Users Who Passed the Quiz?

**P(W | Q) = 0.72** is the more useful probability here.

When the goal is to **profile or characterize quiz-passers** — for example, to understand their behavior — we condition on Q (they passed) and ask what they looked like:

- **72%** of quiz-passers had watched the lecture beforehand.
- **28%** of quiz-passers had not watched the lecture.

This is useful for understanding the composition of successful users, not for evaluating the lecture's effectiveness. For instance, a platform designer might use this to estimate how many successful users engaged with the lecture content.