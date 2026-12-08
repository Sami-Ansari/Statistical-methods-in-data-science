# M1 — MCQ questions and worked answers

This file covers all **17 MCQs** listed in the M1 section of the [lecture–exam index](<../../past exams/Lecture_Exam_Topics_and_Year_Frequency.md>). Questions are written out with their choices, followed by worked answers. Wording and typography are normalized for readability.

Lecture: [M1 — Probability and Its Axioms](<../../Bibbona/empty slides/MMCS1.pdf>).

Some indexed questions also require independence, conditional probability, counting, or hypothesis testing. The solutions explain the additional rules when needed. Year labels follow the index; printed-date differences are noted below.

Try each question before reading its answer.

## 1. Mutually exclusive events — February 2020

**Source:** D001 Q1.2, [paper p.1](<../../past exams/quizes/2020/20200203/01 Quiz part I.pdf#page=1>).

**Question.** Let A and B be two mutually exclusive events. Suppose that \(P(A)=0.2\) and \(P(B)=0.4\). What is \(P(A\cup B)\)?

- **A.** 0.4
- **B.** 0.6
- **C.** 0
- **D.** 0.08

**Answer: B — 0.6.**

Mutually exclusive events cannot happen together, so \(P(A\cap B)=0\). Using the union rule,

\[
P(A\cup B)=P(A)+P(B)-P(A\cap B)=0.2+0.4-0=\boxed{0.6}.
\]

**Remember:** for disjoint events, add the probabilities. Multiplying 0.2 by 0.4 would assume independence, which is not given.

## 2. Alice and the gold coins — July 2020

**Source:** D009 Q1, [paper p.1](<../../past exams/quizes/2020/20200701/portale quiz 01 03.pdf#page=1>).

**Question.** An urn contains six coins, three of which are gold. Alice, Bob and Charles successively draw a coin, Alice first, then Bob, then Charles, and so on. The game continues until a player draws a gold coin; that player wins. Coins are not replaced. What is the probability that Alice wins?

- **A.** \(11/20\)
- **B.** \(1/2\)
- **C.** \(1/3\)
- **D.** \(1/8\)

**Answer: A — \(11/20\).**

Alice can win on draw 1 or draw 4. She cannot win on a later draw because there are only three nongold coins.

Her chance of winning on draw 1 is

\[
P(\text{gold on draw 1})=\frac36=\frac12.
\]

She gets another turn if the first three coins are all nongold. After that, every remaining coin is gold:

\[
P(\text{first three nongold})=\frac36\cdot\frac25\cdot\frac14=\frac1{20}.
\]

These two winning cases are disjoint, so

\[
P(\text{Alice wins})=\frac12+\frac1{20}=\boxed{\frac{11}{20}}.
\]

**Remember:** include Alice's second turn. The changing fractions come from sampling without replacement; the draws are not independent.

## 3. Union of independent events — September 2020

**Source:** D018 Q1, [paper p.1](<../../past exams/quizes/2020/20200916/portale Anteprima domanda_ quiz 01 03.pdf#page=1>).

**Question.** Let A and B be independent events with \(P(A)=P(B)=1/3\). What is \(P(A\cup B)\)?

- **A.** \(1/9\)
- **B.** \(2/3\)
- **C.** 0
- **D.** \(5/9\)

**Answer: D — \(5/9\).**

Independence gives

\[
P(A\cap B)=P(A)P(B)=\frac13\cdot\frac13=\frac19.
\]

Therefore,

\[
P(A\cup B)=\frac13+\frac13-\frac19=\boxed{\frac59}.
\]

**Remember:** independent events can overlap. Subtract the intersection when calculating their union.

## 4. Another independent union — February 2021

**Source:** D025 Q1, [paper p.1](<../../past exams/quizes/2021/20210223/quiz01.pdf#page=1>).

**Question.** Let A and B be independent events such that \(P(A)=1/3\) and \(P(B)=1/6\). What is \(P(A\cup B)\)?

- **A.** \(1/2\)
- **B.** \(1/18\)
- **C.** \(1/3\)
- **D.** \(4/9\)

**Answer: D — \(4/9\).**

\[
P(A\cap B)=\frac13\cdot\frac16=\frac1{18}.
\]

\[
P(A\cup B)=\frac13+\frac16-\frac1{18}
=\frac6{18}+\frac3{18}-\frac1{18}
=\boxed{\frac49}.
\]

**Remember:** \(1/18\) answers the intersection question, not the union question.

## 5. Two boxes of chocolates — June 2021

**Source:** D032 Q1, [paper p.1](<../../past exams/quizes/2021/20210630/20210630 sol quiz1234.pdf#page=1>).

**Question.** A box contains two milk and four dark chocolates. Another box contains one milk and three dark chocolates. One chocolate is randomly selected from the first box and another is independently selected from the second. What is the probability that one selected chocolate is milk and the other is dark?

- **A.** \(1/12\)
- **B.** \(1/2\)
- **C.** \(5/12\)
- **D.** \(1/4\)

**Answer: C — \(5/12\).**

Let \(M_i\) and \(D_i\) mean milk and dark from box \(i\). The favourable event is

\[
(M_1\cap D_2)\cup(D_1\cap M_2).
\]

These cases are disjoint. Since the selections from the two boxes are independent,

\[
\begin{aligned}
P(\text{different types})
&=\frac26\cdot\frac34+\frac46\cdot\frac14\\
&=\frac14+\frac16=\boxed{\frac5{12}}.
\end{aligned}
\]

**Remember:** multiply within each independent case, then add the disjoint cases.

## 6. Different dog breeds — September 2021

**Source:** D037 Q1, [paper p.1](<../../past exams/quizes/2021/20210915/Anteprima domanda_ Q14 sols.pdf#page=1>).

**Question.** There are five dogs: two Labradors, two Irish Retrievers and one Field Spaniel. Two dogs are selected randomly without replacement. What is the probability that the selected dogs have different breeds?

- **A.** \(4/5\)
- **B.** \(2/3\)
- **C.** \(2/5\)
- **D.** \(1/3\)

**Answer: A — \(4/5\).**

Use the complement: the dogs have the same breed.

There are \(\binom52=10\) equally likely unordered pairs. Two pairs have the same breed: the two Labradors and the two Irish Retrievers. A same-breed Spaniel pair is impossible.

\[
P(\text{different breeds})=1-P(\text{same breed})
=1-\frac2{10}=\boxed{\frac45}.
\]

**Extra counting rule:** \(\binom nr=n!/[r!(n-r)!]\) counts unordered selections of \(r\) objects from \(n\).

## 7. Enlarging a rejection region — January 2022

**Source:** D045 Q4, [paper p.1](<../../past exams/quizes/2022/20220131/20220131part 2.pdf#page=1>).

**Question.** A hypothesis test has rejection region \(C_1\). The rejection region is increased to \(C_2\), which contains \(C_1\). Which statement is correct?

- **A.** The probability of a type II error increases.
- **B.** The probability of a type I error decreases.
- **C.** The probability of a type I error increases.
- **D.** The probability of a type II error does not change.

**Answer: C — the intended answer; precisely, the type I error probability cannot decrease.**

A type I error means rejecting the null hypothesis when it is true. Since \(C_1\subseteq C_2\), monotonicity gives

\[
\alpha_1=P_{H_0}(C_1)\le P_{H_0}(C_2)=\alpha_2.
\]

A type II error means failing to reject a false null hypothesis. Enlarging the rejection region shrinks its complement, so the type II error probability cannot increase:

\[
\beta_2\le\beta_1.
\]

Strict increase in type I error requires the added region to have positive probability under the null. The question uses “increases” for this nondecreasing relationship.

**M1 connection:** if \(A\subseteq B\), then \(P(A)\le P(B)\).

## 8. One die: faces 1 and 6 — February 2022, version A

**Source:** D048 Q1.1, [paper p.1](<../../past exams/quizes/2022/20220221/20220221 quiz version A solutions.pdf#page=1>).

**Question.** A die is rolled once. Let A mean “the upper face is 1” and B mean “the upper face is 6,” with \(P(A)>0\) and \(P(B)>0\). Which statement is true?

- **A.** A and B are independent.
- **B.** A and B are disjoint.
- **C.** \(P(A\cap B)=1/36\).
- **D.** \(P(A\cap B)=P(A)P(B)\).

**Answer: B — A and B are disjoint.**

One roll cannot show both 1 and 6. Thus,

\[
A\cap B=\varnothing,\qquad P(A\cap B)=0.
\]

Because both probabilities are positive, \(P(A)P(B)>0\). The independence identity therefore fails.

**Remember:** distinct faces on one roll are disjoint. This conclusion does not require the die to be fair.

## 9. One die: faces 5 and 3 — February 2022, version B

**Source:** D098 QB1.1, [paper p.3](<../../past exams/quizes/2023-2024/03 - June/Quiz - Fontana.pdf#page=3>).

**Date note:** this attached version prints 21 February 2022, although it is stored with the June 2024 paper.

**Question.** A die is rolled once. Let E mean “the upper face is 5” and F mean “the upper face is 3,” with \(P(E)>0\) and \(P(F)>0\). Which statement is true?

- **A.** E and F are independent.
- **B.** \(P(E\cap F)=P(E)P(F)\).
- **C.** \(P(E\cap F)=1/36\).
- **D.** E and F are disjoint.

**Answer: D — E and F are disjoint.**

The die cannot show 5 and 3 on the same roll:

\[
E\cap F=\varnothing.
\]

Since both events have positive probability, they are not independent.

## 10. Identify the false statement — September 2022

**Source:** D056 Q1.1, [paper p.1](<../../past exams/quizes/2022/20220912/solutions part 1.pdf#page=1>).

**Question.** A fair die is rolled once. Let A mean “the upper face is 1” and B mean “the upper face is 2.” Which statement is false?

- **A.** A and B are independent.
- **B.** \(P(A\cap B)=0\).
- **C.** \(P(A\mid B)=0\).
- **D.** \(P(A\cup B)=1/3\).

**Answer: A is false.**

The events are disjoint, so

\[
P(A\cap B)=0\ne\frac16\cdot\frac16=\frac1{36}.
\]

The other statements are true:

\[
P(A\mid B)=\frac{P(A\cap B)}{P(B)}=\frac0{1/6}=0,
\]

\[
P(A\cup B)=\frac16+\frac16=\frac13.
\]

**Remember:** read whether the question asks for the true or false statement.

## 11. Two independent rolls — January 2023, version A

**Source:** D063 Q1.1, [paper p.1](<../../past exams/quizes/2022-2023/01 Exam January 24th/Prob - quiz A.pdf#page=1>).

**Question.** A fair die is rolled twice independently. Let A mean “the first roll is 1” and B mean “the second roll is 2.” Which statement is false?

- **A.** A and B are independent.
- **B.** \(P(A\cap B)=1/36\).
- **C.** \(P(B\mid A)=0\).
- **D.** \(P(A\cup B)=11/36\).

**Answer: C is false.**

Knowing the first roll does not change the probability of the second roll:

\[
P(B\mid A)=P(B)=\boxed{\frac16}.
\]

For completeness,

\[
P(A\cap B)=\frac16\cdot\frac16=\frac1{36},
\]

\[
P(A\cup B)=\frac16+\frac16-\frac1{36}=\frac{11}{36}.
\]

**Remember:** unlike different faces on one roll, these events concern two separate rolls and can both happen.

## 12. Red and green dice — stored under January 2023, version B

**Source:** D064 Q1.1, [paper p.1](<../../past exams/quizes/2022-2023/01 Exam January 24th/Prob - quiz B.pdf#page=1>).

**Date note:** the index groups this source under its January 2023 folder; the paper prints 17 June 2022.

**Question.** Two fair dice, one red and one green, are rolled independently. Let A mean “the red die shows 3” and B mean “the green die shows 5.” Which statement is false?

- **A.** A and B are independent.
- **B.** \(P(B\mid A)=0\).
- **C.** \(P(A\cap B)=1/36\).
- **D.** \(P(A\cup B)=11/36\).

**Answer: B is false.**

The green die is independent of the red die:

\[
P(B\mid A)=P(B)=\boxed{\frac16}.
\]

Both events can occur, with probability \(1/36\). Their union has probability \(1/6+1/6-1/36=11/36\).

## 13. Definition of disjointness — September 2023

**Source:** D078 Q1.1, [paper p.1](<../../past exams/quizes/2022-2023/04 Exam September 04/20230904 quiz solution .pdf#page=1>).

**Question.** Let A and B be disjoint events. Which statement is necessarily true?

- **A.** \(A\cap B=\varnothing\).
- **B.** \(P(A\cap B)=P(A)\).
- **C.** \(P(A\mid B)=P(B)\).
- **D.** \(P(A\mid B)=P(A)\).

**Answer: A.**

By definition, disjoint events have no common outcomes:

\[
\boxed{A\cap B=\varnothing}.
\]

Their intersection has probability zero. If \(P(B)>0\), then \(P(A\mid B)=0\). If \(P(B)=0\), that conditional probability is not defined by the usual ratio.

The other options need not hold for arbitrary disjoint events.

## 14. Disjointness with different distractors — stored under January 2024

**Source:** D086 Q1.1, [paper p.1](<../../past exams/quizes/2023-2024/01 - January/Quiz Fontana -  Solution.pdf#page=1>).

**Date note:** January 2024 is the storage grouping. The paper prints 4 September 2023.

**Question.** Let A and B be disjoint events. Which statement is necessarily true?

- **A.** \(A\cap B=\varnothing\).
- **B.** \(P(A\cap B)=P(A)P(B)\).
- **C.** \(P(A\cup B)=P(B)\).
- **D.** \(P(A\cup B)=P(A)\).

**Answer: A.**

Disjointness means \(A\cap B=\varnothing\). For their union,

\[
P(A\cup B)=P(A)+P(B).
\]

The union does not necessarily have the same probability as either individual event. Disjoint events with positive probabilities are not independent.

## 15. One event contained in another — February 2024

**Source:** D092 Q1.1, [paper p.1](<../../past exams/quizes/2023-2024/02- February/Quiz - Fontana.pdf#page=1>).

**Question.** Let A and B be events with \(A\subseteq B\). Which statement is necessarily true?

- **A.** \(A\cap B=\varnothing\).
- **B.** \(P(A\cap B)=P(A)P(B)\).
- **C.** \(P(A\cup B)=P(B)\).
- **D.** \(P(A\cup B)=P(A)\).

**Answer: C.**

Every outcome in A already belongs to B. Taking the union therefore adds nothing to B:

\[
A\cup B=B\quad\Longrightarrow\quad\boxed{P(A\cup B)=P(B)}.
\]

Also,

\[
A\cap B=A,\qquad P(A)\le P(B).
\]

## 16. Union from a conditional probability — June 2024

**Source:** D098 QA1.1, [paper p.1](<../../past exams/quizes/2023-2024/03 - June/Quiz - Fontana.pdf#page=1>).

**Question.** Let A and B be events with \(P(A)=P(B)=0.4\) and \(P(B\mid A)=0.3\). What is \(P(A\cup B)\)?

- **A.** 0.50
- **B.** 0.80
- **C.** 0.71
- **D.** 0.68

**Answer: D — 0.68.**

First find the intersection using conditional probability:

\[
P(A\cap B)=P(B\mid A)P(A)=0.3(0.4)=0.12.
\]

Then use the union rule:

\[
P(A\cup B)=0.4+0.4-0.12=\boxed{0.68}.
\]

**Remember:** the events are not independent: independence would give \(P(B\mid A)=P(B)=0.4\), whereas the question gives 0.3.

## 17. A necessarily valid bound — September 2024

**Source:** D104 Q1.1, [paper p.1](<../../past exams/quizes/2023-2024/04 - september/Quiz Fontana.pdf#page=1>).

**Question.** Let A and B be mutually exclusive events with \(P(A)=2/3\). Which statement is necessarily valid?

- **A.** \(P(B)=4/5\).
- **B.** \(0\le P(B)\le1\).
- **C.** \(P(B)=1/3\).
- **D.** \(P(B)=2/3\).

**Answer: B.**

Every probability lies between 0 and 1, so B is true. The given information actually proves the stronger bound

\[
P(A\cup B)=\frac23+P(B)\le1
\quad\Longrightarrow\quad
\boxed{0\le P(B)\le\frac13}.
\]

Option C is possible, but it is not guaranteed. For example, \(P(B)=1/6\) is also compatible with the assumptions. Options A and D exceed the maximum permitted probability.

**Remember:** choose what must be true. Do not assume \(A\cup B=S\); mutual exclusion alone does not say the events cover the sample space.

## Quick answer key

| Question | Correct choice | Result or statement |
| --- | --- | --- |
| 1 | B | 0.6 |
| 2 | A | \(11/20\) |
| 3 | D | \(5/9\) |
| 4 | D | \(4/9\) |
| 5 | C | \(5/12\) |
| 6 | A | \(4/5\) |
| 7 | C | Type I error cannot decrease; see the precision note above |
| 8 | B | A and B are disjoint |
| 9 | D | E and F are disjoint |
| 10 | A — false | The events are not independent |
| 11 | C — false | Actually \(P(B\mid A)=1/6\) |
| 12 | B — false | Actually \(P(B\mid A)=1/6\) |
| 13 | A | \(A\cap B=\varnothing\) |
| 14 | A | \(A\cap B=\varnothing\) |
| 15 | C | \(P(A\cup B)=P(B)\) |
| 16 | D | 0.68 |
| 17 | B | The stronger bound is \(0\le P(B)\le1/3\) |

## Formula reminder

\[
\begin{aligned}
P(A^c)&=1-P(A),\\
P(A\cup B)&=P(A)+P(B)-P(A\cap B),\\
P(A\cap B)&=0 &&\text{for disjoint events},\\
P(A\cap B)&=P(A)P(B) &&\text{for independent events},\\
P(B\mid A)&=\frac{P(A\cap B)}{P(A)} &&\text{when }P(A)>0.
\end{aligned}
\]

Continue with [M1 written questions and answers](<02_Written_Questions_and_Answers.md>).
