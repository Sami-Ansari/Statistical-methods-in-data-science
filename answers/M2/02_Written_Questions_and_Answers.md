# M2 — Complete written questions and worked answers

This file covers **all five parent exercises** linked from the M2 section of the [lecture–exam index](<../../past exams/Lecture_Exam_Topics_and_Year_Frequency.md>). The index assigns six subparts directly to M2. For complete exam practice, **every subpart of each linked parent exercise is included and solved**, including the later-lecture parts. Both A/B permutation versions are written out separately.

Lecture: [M2 — Counting equally likely outcomes](<../../Bibbona/empty slides/MMCS2.pdf>). Companion: [all 20 M2 MCQs and answers](<01_MCQ_Questions_and_Answers.md>).

The statements below preserve the original mathematical data and requested tasks, with wording, layout and labels normalized for readability. Unrelated exercises elsewhere on the same PDF pages are not part of these five parent exercises.

## Coverage of the index

| Exercise here | Indexed parent | M2-tagged subparts | Complete parent solved here |
| --- | --- | --- | --- |
| 1 | D031 E2 — June 2021 | (1) | (1), (2) |
| 2 | D038 E1 — September 2021 | (a), (b) | (a), (b), (c), including both requests in (b) |
| 3 | D061 E2 — January 2023 storage, version A | (1) | (1), (2.a), (2.b.i), (2.b.ii), (3) |
| 4 | D062 E2 — January 2023, version B | (1) | (1), (2.a), (2.b.i), (2.b.ii), (3) |
| 5 | D079 E1 — September 2023 | (a) | (a), (b) |

## Tools needed for the solutions

For equally likely outcomes,

\[
P(E)=\frac{\text{favourable outcomes}}{\text{all possible outcomes}}.
\]

Use \(n!\) for arrangements of \(n\) distinct objects and \(\binom nk\) for unordered selections of \(k\) objects. Add counts of disjoint cases; multiply counts of compatible successive choices.

A **probability mass function (PMF)** lists \(p_X(x)=P(X=x)\) for the possible values of a discrete random variable. Its probabilities must be nonnegative and sum to 1. The PMF notation is introduced in M4; the probabilities below are obtained by M2 counting.

For later parts asking for moments, use

\[
E[X]=\sum_x xp_X(x),\qquad
E[X^2]=\sum_x x^2p_X(x),
\]

\[
\operatorname{Var}(X)=E[X^2]-(E[X])^2,
\qquad \operatorname{SD}(X)=\sqrt{\operatorname{Var}(X)}.
\]

## Exercise 1 — Number of card suits represented

**Source:** D031 E2, version A, 30 June 2021, [original paper p.1](<../../past exams/pdf_links/D031_2021-06-30.pdf#page=1>).

### Complete question

After shuffling a deck of 12 cards, with four cards in each of three suits, a dealer deals three cards without replacement. Let Y be the number of suits represented in the three-card hand.

**(1)** Determine the probability mass function of Y.

**(2)** Now consider a standard deck of 52 cards, with 13 cards in each of four suits. Let X be the number of suits represented in a **five-card hand**. The supplied PMF and auxiliary calculations are:

| \(x\) | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| \(p_X(x)\) | 0.002 | 0.146 | 0.588 | 0.264 |
| \(xp_X(x)\) | 0.002 | 0.292 | 1.764 | 1.056 |
| \(x^2p_X(x)\) | 0.002 | 0.584 | 5.292 | 4.224 |

Compute the mean \(\mu_X\) and standard deviation \(\sigma_X\).

**Read the change carefully:** part (1) concerns three cards from 12; part (2) changes to five cards from 52. The supplied probabilities in part (2) are rounded; compute its moments from that table as requested.

### Part (1) — PMF of Y

**Step 1: Identify the possible values.**

A three-card hand can contain one, two or three suits:

\[
Y\in\{1,2,3\}.
\]

The total number of equally likely unordered hands is

\[
N=\binom{12}{3}=220.
\]

**Step 2: Count one-suit hands.**

Choose the suit in three ways, then choose three of its four cards:

\[
N_1=3\binom43=12,
\qquad
P(Y=1)=\frac{12}{220}=\boxed{\frac3{55}}.
\]

**Step 3: Count two-suit hands.**

The suit multiplicities must be \((2,1)\). Choose the suit appearing twice in three ways, the other suit in two ways, two cards from the first suit and one from the second:

\[
N_2=3\cdot2\cdot\binom42\binom41=144,
\]

\[
P(Y=2)=\frac{144}{220}=\boxed{\frac{36}{55}}.
\]

There is no double counting: each two-suit hand has exactly one suit occurring twice.

**Step 4: Count three-suit hands.**

Each suit must contribute one card. There are four choices from each suit:

\[
N_3=4\cdot4\cdot4=64,
\qquad
P(Y=3)=\frac{64}{220}=\boxed{\frac{16}{55}}.
\]

**Final PMF:**

| \(y\) | 1 | 2 | 3 |
| --- | --- | --- | --- |
| \(P(Y=y)\) | \(3/55\) | \(36/55\) | \(16/55\) |

For all other values, \(P(Y=y)=0\). Check: \(12+144+64=220\), or equivalently \((3+36+16)/55=1\).

**Common mistake:** choosing two suits and one card from each only produces two cards. A three-card hand with two suits must have one repeated suit.

### Part (2) — Mean and standard deviation of X

This is the later-lecture moments part, included so the exercise is complete.

**Step 1: Sum the first-moment row.**

\[
\mu_X=E[X]=0.002+0.292+1.764+1.056=\boxed{3.114}.
\]

**Step 2: Sum the second-moment row.**

\[
E[X^2]=0.002+0.584+5.292+4.224=10.102.
\]

**Step 3: Find the variance, then take its square root.**

\[
\operatorname{Var}(X)=10.102-(3.114)^2
=10.102-9.696996=0.405004,
\]

\[
\boxed{\sigma_X=\sqrt{0.405004}\approx0.6364}.
\]

**Interpretation:** the mean number of represented suits is 3.114, with standard deviation approximately 0.6364, using the supplied PMF.

**Common mistake:** reporting the variance 0.405004 when the question asks for the standard deviation.

## Exercise 2 — Rumour spreading among friends

**Source:** D038 E1, September 15, 2021, [original paper p.1](<../../past exams/exercises/2021/20210915/part1 es1 set21 sols.pdf#page=1>).

### Complete question

Individual A has five close friends, B, C, D, E and F. A hears a rumour from outside the circle and invites the five friends to a party. A selects one of the five friends uniformly at random and tells the rumour to that person. That person then selects uniformly from the four remaining friends who have not heard it. The process continues by selecting a new recipient from those who have not already heard the rumour, until all five friends have been told.

**(a)** What is the probability that the rumour is repeated in the order B, C, D, E, F?

**(b)** What is the probability that F is the third person at the party to be told the rumour? What is the probability that F is the last person to hear it?

**(c)** Change the rule: at every stage, the current speaker does not know who has already heard the rumour and selects the next recipient uniformly from all five other individuals. What is the probability that F has still not heard the rumour after ten transmissions at the party?

### Part (a) — One specified order

All \(5!=120\) orders of the five friends are equally likely. Exactly one is B, C, D, E, F:

\[
\boxed{P(\text{B,C,D,E,F})=\frac1{5!}=\frac1{120}}.
\]

Equivalently, multiply the conditional probabilities along the required sequence:

\[
\frac15\cdot\frac14\cdot\frac13\cdot\frac12\cdot1=\frac1{120}.
\]

### Part (b) — F third, and F last

“Third” refers to the third recipient among B–F. A already knew the rumour before the party transmissions.

**F is third.** Fix F in position 3. The other four friends may occupy the remaining positions in \(4!=24\) orders:

\[
\boxed{P(\text{F third})=\frac{4!}{5!}=\frac15}.
\]

**F is last.** Fix F in position 5. Again the other four friends have \(4!\) orders:

\[
\boxed{P(\text{F last})=\frac{4!}{5!}=\frac15}.
\]

**Remember:** in a uniform random ordering, a specified person is equally likely to occupy each position. The probability is not \((4/5)^2(1/5)\), because previously informed friends are excluded under the rule for parts (a) and (b).

### Part (c) — Revisits allowed, ten transmissions

As long as F has not heard the rumour, the current speaker is someone other than F. Of the five possible recipients, one is F and four are not F.

Therefore, conditional on avoiding F so far, the chance of avoiding F on the next transmission is always \(4/5\). Multiplying these ten conditional probabilities gives

\[
\boxed{P(\text{F still uninformed after ten transmissions})
=\left(\frac45\right)^{10}\approx0.107374}.
\]

This is approximately **10.74%**. The argument does not require the identities of successive recipients to be independent; it uses the same conditional avoidance probability at each step.

**Common mistake:** continuing to use a permutation model after the rule changes. Part (c) allows people who have already heard the rumour, including A, to receive it again.

## Exercise 3 — Fixed positions in a random permutation, version A

**Source:** D061 E2, [original paper p.1](<../../past exams/exercises/2022-2023/01 Exam January 24th/Prob - exercises A.pdf#page=1>).

**Date note:** stored in the January 24, 2023 folder, but the paper prints September 12, 2022. This file retains the index grouping and identifies the printed-date difference.

### Complete question

An urn contains \(n\) balls numbered \(1,\ldots,n\). All \(n\) balls are randomly extracted without replacement.

**(1)** Determine the probability that the ordered extracted sequence is \((1,\ldots,n)\).

**(2)** Let X count the balls extracted in their correct positions: a ball is in the correct position if its number equals its position in the sequence. For example, for \(n=3\), the sequence \((3,2,1)\) has only ball 2 in the correct position, so \(X=1\).

- **(2.a)** Determine \(P(X=n-1)\).
- **(2.b.i)** For \(n=4\), determine the PMF of X.
- **(2.b.ii)** For \(n=4\), determine \(E[X]\).

**(3)** Now make the \(n\) draws **with replacement**. For \(n=4\), determine the PMF of X, with X still counting draws whose ball number equals the draw position.

### Part (1) — Exact ordered sequence

Without replacement, each of the \(n!\) permutations is equally likely. Exactly one is \((1,\ldots,n)\), hence

\[
\boxed{P(\text{sequence }(1,\ldots,n))=\frac1{n!}}.
\]

Equivalently, \((1/n)(1/(n-1))\cdots(1/1)=1/n!\).

**Common mistake:** using \(1/n^n\), which would apply to this specified sequence under independent draws with replacement.

### Part (2.a) — Exactly n−1 fixed positions

If \(n-1\) balls are in their correct positions, only one unused ball and one unfilled position remain. The remaining ball must also occupy its correct position. Therefore exactly \(n-1\) fixed positions are impossible:

\[
\boxed{P(X=n-1)=0}.
\]

### Part (2.b.i) — PMF without replacement, n=4

There are \(4!=24\) equally likely permutations. Count them by the number of fixed positions.

- **X=4:** only \((1,2,3,4)\), so one permutation.
- **X=3:** impossible by part (2.a), so zero permutations.
- **X=2:** choose the two fixed positions in \(\binom42=6\) ways. The other two balls must swap, giving one arrangement per choice: six permutations.
- **X=1:** choose the fixed position in four ways. The remaining three balls must all avoid their own positions; there are two cyclic arrangements of three objects with no fixed position. Thus \(4\cdot2=8\) permutations.
- **X=0:** the remaining \(24-1-0-6-8=9\) permutations have no fixed positions.

**Final PMF:**

| \(x\) | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Number of permutations | 9 | 8 | 6 | 0 | 1 |
| \(P(X=x)\) | \(9/24\) | \(8/24\) | \(6/24\) | 0 | \(1/24\) |

For all other values the probability is zero. Check: \((9+8+6+0+1)/24=1\).

This is an extended counting task included from the complete exercise. The no-fixed-position arrangements are called **derangements**; the small case above can be counted directly without memorising a general derangement formula.

### Part (2.b.ii) — Expected number of fixed positions

Using the PMF,

\[
\begin{aligned}
E[X]
&=0\frac9{24}+1\frac8{24}+2\frac6{24}+3(0)+4\frac1{24}\\
&=\frac{8+12+4}{24}=\boxed{1}.
\end{aligned}
\]

**Alternative explanation:** let \(I_i\) indicate that ball \(i\) is in position \(i\). Each position matches with probability \(1/4\), and \(X=I_1+\cdots+I_4\). Thus \(E[X]=4(1/4)=1\). Linearity of expectation does not require these indicators to be independent.

### Part (3) — PMF with replacement, n=4

There are four independent draws. On draw \(i\), the probability of drawing ball \(i\) is \(1/4\). Therefore the match indicators are independent Bernoulli variables with success probability \(1/4\), so

\[
X\sim\operatorname{Binomial}\left(4,\frac14\right).
\]

\[
\boxed{P(X=k)=\binom4k\left(\frac14\right)^k
\left(\frac34\right)^{4-k},\qquad k=0,1,2,3,4.}
\]

| \(k\) | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| \(P(X=k)\) | \(81/256\) | \(108/256\) | \(54/256\) | \(12/256\) | \(1/256\) |

For other values the probability is zero. Check: \((81+108+54+12+1)/256=1\).

**Counting derivation:** there are \(4^4\) possible draw sequences. Choose the \(k\) matching positions in \(\binom4k\) ways. Each matching position has one permitted number; each nonmatching position has three. Thus the count is \(\binom4k3^{4-k}\), divided by \(4^4\).

**Remember:** with replacement, \(X=3\) becomes possible. The impossibility proof in part (2.a) applies to permutations without replacement.

## Exercise 4 — Fixed positions in a random permutation, version B

**Source:** D062 E2, January 24, 2023, [original paper p.1](<../../past exams/exercises/2022-2023/01 Exam January 24th/Prob - exercises B.pdf#page=1>).

The source contains editing marks and altered top-level numbering. The five mathematical tasks are normalized to the same labels as version A below. The supplied solution refers to version A; all answers are nevertheless written out here so no indexed version is omitted.

### Complete question

An urn contains \(n\) balls numbered \(1,\ldots,n\). All \(n\) balls are randomly extracted without replacement.

**(1)** Determine the probability that their ordered extracted sequence is \((1,\ldots,n)\).

**(2)** Let X be the number of balls in their correct positions, where the ball number must equal its draw position. For instance, for \(n=3\), the sequence \((3,2,1)\) gives \(X=1\).

- **(2.a)** Determine \(P(X=n-1)\).
- **(2.b.i)** For \(n=4\), determine the PMF of X.
- **(2.b.ii)** For \(n=4\), determine \(E[X]\).

**(3)** Change to \(n\) draws with replacement. For \(n=4\), determine the PMF of the number X of draws whose ball number equals the draw position.

### Part (1) — Exact ordered sequence

The sample space consists of \(n!\) equally likely permutations, only one of which is the requested order:

\[
\boxed{P(\text{sequence }(1,\ldots,n))=\frac1{n!}}.
\]

### Part (2.a) — Exactly n−1 fixed positions

If all but one ball match their positions, the final ball must occupy its own position as well. Exactly \(n-1\) matches cannot occur:

\[
\boxed{P(X=n-1)=0}.
\]

### Part (2.b.i) — PMF without replacement, n=4

There are \(4!=24\) permutations. Count as follows:

- Four matches: one identity permutation.
- Three matches: impossible.
- Two matches: choose two fixed positions in \(\binom42=6\) ways; swap the remaining pair.
- One match: choose its position in four ways, then arrange the other three balls in either of the two cycles avoiding their own positions: eight permutations.
- Zero matches: the remaining \(24-(1+0+6+8)=9\) permutations.

\[
\boxed{
\begin{array}{c|ccccc}
x&0&1&2&3&4\\ \hline
P(X=x)&9/24&8/24&6/24&0&1/24
\end{array}}
\]

Outside these values the PMF is zero. The probabilities sum to 1.

### Part (2.b.ii) — Expected value

\[
E[X]=0\frac9{24}+1\frac8{24}+2\frac6{24}+3(0)+4\frac1{24}
=\frac{24}{24}=\boxed{1}.
\]

### Part (3) — PMF with replacement, n=4

Every draw is independent and has probability \(1/4\) of matching its position. Therefore,

\[
X\sim\operatorname{Binomial}\left(4,\frac14\right),
\]

\[
\boxed{P(X=k)=\binom4k\left(\frac14\right)^k
\left(\frac34\right)^{4-k},\qquad k=0,1,2,3,4.}
\]

| \(k\) | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| \(P(X=k)\) | \(81/256\) | \(108/256\) | \(54/256\) | \(12/256\) | \(1/256\) |

For all other values, the probability is zero. These numerators sum to 256. Equivalently, count \(\binom4k3^{4-k}\) favourable sequences among \(4^4=256\) equally likely sequences.

**Comparison:** both versions have identical urn experiments and answers. They remain separate entries because the index counts them as separate source occurrences.

## Exercise 5 — Number of colours in an urn sample

**Source:** D079 E1, version A, September 4, 2023, [original paper p.1](<../../past exams/exercises/2022-2023/04 Exam September 04/20230904 solutions.pdf#page=1>).

### Complete question

An urn contains 15 balls: five black, five red and five green. Four balls are extracted uniformly at random without replacement. Let X be the number of colours present among the four extracted balls.

**(a)** Determine the PMF of X.

**(b)** Let Y be a separate random variable with PMF

| \(y\) | 0 | 1 | 2 |
| --- | --- | --- | --- |
| \(P(Y=y)\) | 0.2 | 0.3 | 0.5 |

Compute the mean and variance of Y.

### Part (a) — PMF of X

**Step 1: Count the total sample space.**

The unordered four-ball samples are equally likely:

\[
N=\binom{15}{4}=1365.
\]

The possible numbers of represented colours are \(X\in\{1,2,3\}\). There are only three colours, even though four balls are drawn.

**Step 2: Count one-colour samples.**

Choose the colour in three ways, then four of its five balls:

\[
N_1=3\binom54=15,
\qquad
P(X=1)=\frac{15}{1365}=\boxed{\frac1{91}}.
\]

**Step 3: Count exactly two colours.**

Choose the pair of colours in \(\binom32=3\) ways. For a fixed pair there are \(\binom{10}{4}\) four-ball samples, but subtract the two possibilities in which all four balls have just one of the chosen colours:

\[
N_2=\binom32\left[\binom{10}{4}-2\binom54\right]
=3(210-10)=600.
\]

\[
P(X=2)=\frac{600}{1365}=\boxed{\frac{40}{91}}.
\]

**Alternative count:** for a fixed colour pair, the colour multiplicities are \((3,1)\), \((1,3)\) or \((2,2)\). Their combined count is

\[
2\binom53\binom51+\binom52\binom52
=2(10)(5)+10^2=200.
\]

Multiply by the three colour pairs to obtain 600 again.

**Step 4: Count all three colours.**

Four balls with three represented colours must have multiplicities \((2,1,1)\). Choose the repeated colour in three ways, two balls from it, and one ball from each remaining colour:

\[
N_3=3\binom52\binom51\binom51=3(10)(5)(5)=750,
\]

\[
P(X=3)=\frac{750}{1365}=\boxed{\frac{50}{91}}.
\]

**Final PMF:**

| \(x\) | 1 | 2 | 3 |
| --- | --- | --- | --- |
| \(P(X=x)\) | \(1/91\) | \(40/91\) | \(50/91\) |

For all other values the probability is zero. Check: \(15+600+750=1365\), and \((1+40+50)/91=1\).

**Common mistake:** using \(\binom32\binom{10}{4}\) for exactly two colours without subtracting the one-colour samples. The selected colour pair must have both colours represented.

### Part (b) — Mean and variance of Y

Y is defined by a different, supplied PMF; it is not the colour count X from part (a).

**Step 1: Compute its mean.**

\[
E[Y]=0(0.2)+1(0.3)+2(0.5)=\boxed{1.3}.
\]

**Step 2: Compute its second moment.**

\[
E[Y^2]=0^2(0.2)+1^2(0.3)+2^2(0.5)=0.3+2=2.3.
\]

**Step 3: Subtract the square of the mean.**

\[
\boxed{\operatorname{Var}(Y)=2.3-(1.3)^2=2.3-1.69=0.61}.
\]

## Complete answer summary

| Exercise and part | Final answer |
| --- | --- |
| 1 (1), D031 E2 | \(P(Y=1,2,3)=(3,36,16)/55\), respectively |
| 1 (2), D031 E2 | \(\mu_X=3.114\), \(\operatorname{Var}(X)=0.405004\), \(\sigma_X\approx0.6364\), using the supplied rounded table |
| 2 (a), D038 E1 | \(1/120\) |
| 2 (b), D038 E1 | F third: \(1/5\); F last: \(1/5\) |
| 2 (c), D038 E1 | \((4/5)^{10}\approx0.107374\) |
| 3 (1), D061 E2 | \(1/n!\) |
| 3 (2.a), D061 E2 | 0 |
| 3 (2.b.i), D061 E2 | At \(x=0,1,2,3,4\): \((9,8,6,0,1)/24\) |
| 3 (2.b.ii), D061 E2 | \(E[X]=1\) |
| 3 (3), D061 E2 | \(\operatorname{Binomial}(4,1/4)\): PMF \((81,108,54,12,1)/256\) |
| 4 (1), D062 E2 | \(1/n!\) |
| 4 (2.a), D062 E2 | 0 |
| 4 (2.b.i), D062 E2 | At \(x=0,1,2,3,4\): \((9,8,6,0,1)/24\) |
| 4 (2.b.ii), D062 E2 | \(E[X]=1\) |
| 4 (3), D062 E2 | \(\operatorname{Binomial}(4,1/4)\): PMF \((81,108,54,12,1)/256\) |
| 5 (a), D079 E1 | \(P(X=1,2,3)=(1,40,50)/91\), respectively |
| 5 (b), D079 E1 | \(E[Y]=1.3\), \(\operatorname{Var}(Y)=0.61\) |

## Practise the complete exercises

Hide each solution and work from its full question statement. For every counting part, write the sample space size first, list all possible values of the requested count, and explain how you count each case. Check that each completed PMF sums to 1.

When a part changes the experiment—three cards to five, no revisits to revisits, or without replacement to with replacement—write the new assumptions before choosing a formula.
