# M1 — Written questions and worked answers

This file follows the current M1 section of the [lecture–exam index](<../../past exams/Lecture_Exam_Topics_and_Year_Frequency.md>) and the [M1 written-question source check](<../../past exams/M1_Written_Questions_Source_Check.md>).

The index assigns part (a) of the smartphone exercise directly to M1. For complete exam practice, this file includes **all four original subparts (a)–(d), with worked answers**. Parts (b)–(d) also use conditional probability and independence from M3.

Lecture: [M1 — Probability and Its Axioms](<../../Bibbona/empty slides/MMCS1.pdf>), especially physical page 13.

## 1. Smartphone preferences — 30 June 2021, E1(a)–(d)

**Source:** D031 E1(a)–(d), version A, [original paper p.1](<../../past exams/exercises/2021/20210630/20210630 sol e11 e12.PDF#page=1>).

### Complete shared question data

Consider randomly selecting a single individual and having that person test three different smartphones. Define

\[
A_i=\{\text{the selected person likes smartphone }i\},\qquad i=1,2,3.
\]

Suppose that

\[
P(A_1)=0.55,\qquad P(A_2)=0.65,\qquad P(A_3)=0.70,
\]

\[
P(A_1\cup A_2)=0.80,\qquad P(A_2\cap A_3)=0.40,
\]

and

\[
P(A_1\cup A_2\cup A_3)=0.88.
\]

**Question (a).** What is the probability that the individual likes both smartphone 1 and smartphone 2?

**Question (b).** Determine and interpret \(P(A_2\mid A_3)\).

**Question (c).** Are \(A_2\) and \(A_3\) independent events?

**Question (d).** If you learn that the individual did not like smartphone 1, what now is the probability that he/she liked at least one of the other two smartphones?

**Reading the answers:** the complete printed data contain an inconsistency, explained below. The calculations show the answer to each subpart using its relevant supplied values; they do not establish a probability model satisfying all the data together.

### Part (a) — Worked answer: likes both phones 1 and 2

**Step 1: Translate the wording.**

“Both smartphone 1 and smartphone 2” means the intersection:

\[
P(A_1\cap A_2).
\]

**Step 2: Choose the M1 rule.**

For any two events,

\[
P(A_1\cup A_2)=P(A_1)+P(A_2)-P(A_1\cap A_2).
\]

The overlap is subtracted because adding the individual probabilities counts it twice.

**Step 3: Rearrange to find the intersection.**

\[
P(A_1\cap A_2)=P(A_1)+P(A_2)-P(A_1\cup A_2).
\]

**Step 4: Substitute the relevant values.**

\[
P(A_1\cap A_2)=0.55+0.65-0.80=\boxed{0.40}.
\]

**Interpretation:** 40% of individuals like both smartphones 1 and 2, using the supplied two-phone probabilities.

#### Answer to write in the exam

By the two-event union formula,

\[
\boxed{P(A_1\cap A_2)=P(A_1)+P(A_2)-P(A_1\cup A_2)
=0.55+0.65-0.80=0.40.}
\]

#### Common mistakes

- **Multiplying 0.55 by 0.65:** this assumes independence, which is not given.
- **Adding 0.55 and 0.65:** this counts the overlap twice and gives 1.20, which cannot be a probability.
- **Using 0.80 as the answer:** 0.80 is the probability of liking at least one of the two phones, including both.

### Part (b) — Worked answer: conditional probability

**Question.** Determine and interpret \(P(A_2\mid A_3)\).

**Step 1: Translate the notation.**

\(P(A_2\mid A_3)\) means the probability that the individual likes smartphone 2, **given that they like smartphone 3**. The condition restricts attention to people who like smartphone 3.

**Step 2: Apply the conditional probability formula.**

\[
P(A_2\mid A_3)=\frac{P(A_2\cap A_3)}{P(A_3)},\qquad P(A_3)>0.
\]

**Step 3: Substitute the relevant values.**

\[
P(A_2\mid A_3)=\frac{0.40}{0.70}=\boxed{\frac47\approx0.5714}.
\]

**Interpretation:** among individuals who like smartphone 3, approximately **57.14% also like smartphone 2**.

#### Answer to write in the exam

\[
\boxed{P(A_2\mid A_3)=\frac{P(A_2\cap A_3)}{P(A_3)}
=\frac{0.40}{0.70}=\frac47\approx0.5714.}
\]

This is the proportion of individuals who like smartphone 2 among those who like smartphone 3.

**Common mistake:** dividing by \(P(A_2)\) instead of \(P(A_3)\). The event after the conditioning bar determines the denominator.

### Part (c) — Worked answer: independence

**Question.** Are \(A_2\) and \(A_3\) independent events?

**Step 1: Write the independence condition.**

Two events are independent if and only if

\[
P(A_2\cap A_3)=P(A_2)P(A_3).
\]

**Step 2: Compare the two sides.**

The supplied intersection probability is

\[
P(A_2\cap A_3)=0.40.
\]

The product of the supplied marginal probabilities is

\[
P(A_2)P(A_3)=0.65(0.70)=0.455.
\]

Since \(0.40\ne0.455\),

\[
\boxed{A_2\text{ and }A_3\text{ are not independent.}}
\]

**Another way to check:** part (b) gives \(P(A_2\mid A_3)\approx0.5714\), whereas \(P(A_2)=0.65\). Knowing that the individual likes phone 3 changes the probability that they like phone 2.

#### Answer to write in the exam

No. Since \(P(A_2\cap A_3)=0.40\ne0.65\times0.70=0.455\), the events are not independent.

**Common mistake:** assuming that liking two different smartphones must be independent. Independence must be established from the probabilities.

### Part (d) — Worked answer: at least one other phone, given no phone 1

**Question.** If the individual did not like smartphone 1, what is the probability that they liked at least one of smartphones 2 and 3?

**Step 1: Translate the wording.**

- “Did not like smartphone 1” is \(A_1^c\).
- “Liked at least one of smartphones 2 and 3” is \(A_2\cup A_3\), including the possibility of liking both.

The requested probability is therefore

\[
P(A_2\cup A_3\mid A_1^c).
\]

**Step 2: Apply conditional probability.**

\[
P(A_2\cup A_3\mid A_1^c)
=\frac{P((A_2\cup A_3)\cap A_1^c)}{P(A_1^c)}.
\]

**Step 3: Find the denominator.**

\[
P(A_1^c)=1-P(A_1)=1-0.55=0.45.
\]

**Step 4: Find the numerator.**

The event “likes at least one of all three phones” splits into two disjoint pieces:

1. Likes phone 1, whether or not they like the others.
2. Does not like phone 1, but likes phone 2 or phone 3.

Consequently,

\[
P((A_2\cup A_3)\cap A_1^c)
=P(A_1\cup A_2\cup A_3)-P(A_1)
=0.88-0.55=0.33.
\]

**Step 5: Divide.**

\[
P(A_2\cup A_3\mid A_1^c)=\frac{0.33}{0.45}
=\boxed{\frac{11}{15}\approx0.7333}.
\]

**Interpretation:** among individuals who do not like smartphone 1, approximately **73.33% like at least one of smartphones 2 and 3**, using the supplied values relevant to this subpart.

#### Answer to write in the exam

\[
\boxed{P(A_2\cup A_3\mid A_1^c)
=\frac{P(A_1\cup A_2\cup A_3)-P(A_1)}{1-P(A_1)}
=\frac{0.88-0.55}{1-0.55}
=\frac{11}{15}\approx0.7333.}
\]

**Common mistake:** stopping at 0.33. That is the probability of both not liking phone 1 and liking at least one other phone. Conditioning requires dividing by 0.45.

### Source consistency note

The complete printed data are reproduced above, but they contain an inconsistency involving smartphone 3:

\[
P(A_2\cup A_3)=0.65+0.70-0.40=0.95.
\]

Because \(A_2\cup A_3\subseteq A_1\cup A_2\cup A_3\), this cannot exceed the stated three-phone union probability of 0.88. Therefore, no probability model satisfies all the printed values simultaneously.

Each answer above follows from the values needed for that individual subpart. Those subsets of values are compatible on their own, but the complete printed set is not. The original values have been preserved rather than guessing which one contains a typo.

## Quick answer key

| Part | Requested quantity | Answer using the relevant printed values |
| --- | --- | --- |
| (a) | \(P(A_1\cap A_2)\) | \(0.40\) |
| (b) | \(P(A_2\mid A_3)\) | \(4/7\approx0.5714\); 57.14% of phone-3 likers also like phone 2 |
| (c) | Independence of \(A_2,A_3\) | No: \(0.40\ne0.455\) |
| (d) | \(P(A_2\cup A_3\mid A_1^c)\) | \(11/15\approx0.7333\) |

## Practice the complete exercise again

Cover the worked answers and solve all four original subparts:

1. **(a)** Find the probability of liking both smartphones 1 and 2. Write the union formula before rearranging it.
2. **(b)** Find and interpret \(P(A_2\mid A_3)\). Identify the group you are conditioning on.
3. **(c)** Decide whether \(A_2\) and \(A_3\) are independent. Compare the intersection with the product of the marginals.
4. **(d)** Find the probability of liking at least one of phones 2 and 3, given that phone 1 is not liked. Write the conditional probability before inserting numbers.

Check your answers against the solutions above. Continue practising with [all 17 M1 MCQs and answers](<01_MCQ_Questions_and_Answers.md>).
