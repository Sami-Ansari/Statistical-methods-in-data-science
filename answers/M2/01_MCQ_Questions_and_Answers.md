# M2 — MCQ questions and worked answers

This file solves **all 20 MCQ occurrences** in the M2 section of the [lecture–exam index](<../../past exams/Lecture_Exam_Topics_and_Year_Frequency.md>). Repeated A/B versions are included separately. Each question includes its choices, source, answer and reasoning. Wording and mathematical typography are normalized; portal choices are labelled A–D in their exported order.

Lecture: [M2 — Counting equally likely outcomes](<../../Bibbona/empty slides/MMCS2.pdf>). Continue with [all five complete written exercises](<02_Written_Questions_and_Answers.md>).

## Concepts to learn first

For a finite sample space of **equally likely elementary outcomes**,

\[
P(E)=\frac{\#E}{\#S}
=\frac{\text{number of favourable outcomes}}{\text{number of possible outcomes}}.
\]

Count using the same convention in the numerator and denominator: ordered outcomes in both, or unordered outcomes in both. Individual labelled balls or animals may be equally likely even when their colour or breed categories are not.

| Situation | Counting rule | How to recognise it |
| --- | --- | --- |
| Successive choices with fixed numbers of available options | \(n_1n_2\cdots n_k\) | Multiply the options at each position |
| Arrange all \(n\) distinct objects | \(n!\) | Every object gets a distinct position |
| Fill \(k\) distinct positions from \(n\) objects without repetition | \(n!/(n-k)!\) | Order or assigned role matters |
| Choose \(k\) objects from \(n\), without repetition | \(\binom nk=n!/[k!(n-k)!]\) | Order does not matter |
| Fill \(k\) positions, each with \(n\) choices, repetition allowed | \(n^k\) | A choice stays available after use |

For sampling without replacement from \(N\) objects containing \(M\) successes, the probability of exactly \(k\) successes in a uniform sample of size \(n\) is

\[
P(X=k)=\frac{\binom Mk\binom{N-M}{n-k}}{\binom Nn},
\qquad \max(0,n-(N-M))\le k\le\min(n,M).
\]

This is the hypergeometric counting formula. It follows by choosing the successful and unsuccessful objects separately.

Some indexed questions also use M1 unions/complements or M3 conditional probability and independence. Those steps are explained below.

## 1. Assign students to exercises — February 2020

**Source:** D001 Q1.1, [paper p.1](<../../past exams/quizes/2020/20200203/01 Quiz part I.pdf#page=1>).

**Question.** There are ten students and four different exercises. The professor selects a different student to solve each exercise, with exactly one student per exercise. In how many ways can the assignments be made?

- **A.** \(10!\)
- **B.** \(\binom{10}{4}\)
- **C.** \(4!\)
- **D.** \(10\cdot9\cdot8\cdot7\)

**Answer: D — 5,040.**

There are ten choices for the first exercise, nine for the second, eight for the third and seven for the fourth:

\[
\boxed{10\cdot9\cdot8\cdot7=\frac{10!}{6!}=5040}.
\]

**Why not B?** \(\binom{10}{4}\) selects a group but does not assign its members to the four different exercises. Equivalently, choose the group and assign its roles: \(\binom{10}{4}4!=5040\).

## 2. At least two Labradors — July 2020

**Source:** D007 Q1, [paper p.1](<../../past exams/quizes/2020/20200701/portale quiz 01 01.pdf#page=1>).

**Question.** Three dogs are randomly chosen without replacement from three Labradors and two collies. What is the probability that at least two Labradors are chosen?

- **A.** \(3/5\)
- **B.** \(6/25\)
- **C.** \(7/10\)
- **D.** \(1/10\)

**Answer: C — \(7/10\).**

There are \(\binom53=10\) equally likely groups. “At least two” means exactly two or exactly three Labradors:

\[
\begin{aligned}
P(X\ge2)
&=\frac{\binom32\binom21+\binom33\binom20}{\binom53}\\
&=\frac{3\cdot2+1\cdot1}{10}=\boxed{\frac7{10}}.
\end{aligned}
\]

**Common mistake:** counting exactly two and forgetting the all-Labrador group.

## 3. Alice and the gold coins — July 2020

**Source:** D009 Q1, [paper p.1](<../../past exams/quizes/2020/20200701/portale quiz 01 03.pdf#page=1>).

**Question.** An urn contains six coins, three gold and three nongold. Alice, Bob and Charles draw successively in that order, repeating turns if necessary. Coins are not replaced. The first player to draw a gold coin wins. What is the probability that Alice wins?

- **A.** \(11/20\)
- **B.** \(1/2\)
- **C.** \(1/3\)
- **D.** \(1/8\)

**Answer: A — \(11/20\).**

Alice can win on draw 1 or draw 4. After three nongold draws, a gold draw is certain; later winning draws are impossible.

\[
P(\text{Alice wins})
=\frac36+\frac36\frac25\frac14
=\frac12+\frac1{20}=\boxed{\frac{11}{20}}.
\]

**Counting explanation:** in a random ordering of all six labelled coins, all \(\binom63=20\) choices of the gold positions are equally likely. Ten contain position 1; one has gold positions \(\{4,5,6\}\). Hence \((10+1)/20\).

**Common mistake:** giving \(1/2\), which omits Alice's second turn.

## 4. Four gold coins from two urns — September 2020

**Source:** D017 Q1, [paper p.1](<../../past exams/quizes/2020/20200916/portale Anteprima domanda_ quiz 01 02.pdf#page=1>).

**Question.** Urn 1 contains five coins, three gold. Urn 2 contains five coins, two gold. Two coins are drawn without replacement from each urn, independently between urns. What is the probability that all four selected coins are gold?

- **A.** \(4/10\)
- **B.** \(3^2 2^2/5^4\)
- **C.** \(3/100\)
- **D.** \(37/100\)

**Answer: C — \(3/100\).**

Count unordered pairs within each urn:

\[
P(\text{two gold from urn 1})=\frac{\binom32}{\binom52}=\frac3{10},
\]

\[
P(\text{two gold from urn 2})=\frac{\binom22}{\binom52}=\frac1{10}.
\]

Multiply for the independent selections from the two urns:

\[
\boxed{P(\text{all four gold})=\frac3{10}\frac1{10}=\frac3{100}}.
\]

**Common mistake:** using unchanged fractions for both draws within an urn. Without replacement, the second draw has different available counts.

## 5. White from the first urn, black from the second — February 2021

**Source:** D026 Q1, [paper p.1](<../../past exams/quizes/2021/20210223/quiz02.pdf#page=1>).

**Question.** An urn contains two white and four black balls. A second urn contains one white and two black balls. One ball is randomly drawn from each urn, independently. What is the probability of drawing a white ball from the first urn and a black ball from the second?

- **A.** 1
- **B.** \(2/9\)
- **C.** \(7/9\)
- **D.** \(1/3\)

**Answer: B — \(2/9\).**

There are \(6\cdot3=18\) equally likely pairs of labelled balls. Exactly \(2\cdot2=4\) pairs satisfy the request:

\[
\boxed{P=\frac{2\cdot2}{6\cdot3}=\frac29}.
\]

Equivalently, multiply \((2/6)(2/3)\). The reverse colour order is not requested.

## 6. Different chocolate types — June 2021

**Source:** D032 Q1, [paper p.1](<../../past exams/quizes/2021/20210630/20210630 sol quiz1234.pdf#page=1>).

**Question.** One box contains two milk and four dark chocolates. Another contains one milk and three dark chocolates. One chocolate is randomly selected from each box, independently. What is the probability that one selected chocolate is milk and the other is dark?

- **A.** \(1/12\)
- **B.** \(1/2\)
- **C.** \(5/12\)
- **D.** \(1/4\)

**Answer: C — \(5/12\).**

There are \(6\cdot4=24\) equally likely labelled pairs. The favourable pairs consist of two disjoint cases:

- Milk from box 1 and dark from box 2: \(2\cdot3=6\) pairs.
- Dark from box 1 and milk from box 2: \(4\cdot1=4\) pairs.

\[
\boxed{P=\frac{6+4}{24}=\frac5{12}}.
\]

**Common mistake:** counting only one of the two colour orders.

## 7. Different dog breeds — September 2021

**Source:** D037 Q1, [paper p.1](<../../past exams/quizes/2021/20210915/Anteprima domanda_ Q14 sols.pdf#page=1>).

**Question.** There are five dogs: two Labradors, two Irish Retrievers and one Field Spaniel. Two dogs are selected randomly without replacement. What is the probability that the dogs have different breeds?

- **A.** \(4/5\)
- **B.** \(2/3\)
- **C.** \(2/5\)
- **D.** \(1/3\)

**Answer: A — \(4/5\).**

There are \(\binom52=10\) equally likely pairs. Same-breed pairs number

\[
\binom22+\binom22+\binom12=1+1+0=2.
\]

Thus,

\[
\boxed{P(\text{different})=1-\frac2{10}=\frac45}.
\]

Alternatively, directly count \(2\cdot2+2\cdot1+2\cdot1=8\) different-breed pairs.

## 8. Two red pens — January 2022

**Source:** D043 Q1.1, [paper p.1](<../../past exams/quizes/2022/20220131/20220131 quiz sol version a.pdf#page=1>).

**Question.** One box contains two red and four black pens. Another contains one red and three black pens. One pen is randomly selected from each box, independently. What is the probability that both selected pens are red?

- **A.** \(1/12\)
- **B.** \(1/2\)
- **C.** \(7/12\)
- **D.** \(3/10\)

**Answer: A — \(1/12\).**

There are \(6\cdot4=24\) equally likely pen pairs and \(2\cdot1=2\) red-red pairs:

\[
\boxed{P=\frac{2\cdot1}{6\cdot4}=\frac1{12}}.
\]

## 9. Assign seven cats — February 2022, version A

**Source:** D048 Q1.2, [paper p.1](<../../past exams/quizes/2022/20220221/20220221 quiz version A solutions.pdf#page=1>).

**Question.** Seven different cats must be assigned to seven different people, exactly one cat per person. How many assignments are possible?

- **A.** \(\binom77\)
- **B.** \(7\cdot7\)
- **C.** \(7^7\)
- **D.** \(7!\)

**Answer: D — 5,040.**

Choose a cat for each person: seven choices for the first person, then six, and so on:

\[
\boxed{7\cdot6\cdot5\cdot4\cdot3\cdot2\cdot1=7!=5040}.
\]

**Common mistake:** \(7^7\) permits assigning the same cat to several people.

## 10. Assign nine dogs — February 2022, version B

**Source:** D098 QB1.2, [paper p.3](<../../past exams/quizes/2023-2024/03 - June/Quiz - Fontana.pdf#page=3>).

**Date note:** this attached version prints 21 February 2022; its containing PDF is stored under June 2024.

**Question.** Nine different dogs must be assigned to nine different people, exactly one dog per person. How many assignments are possible?

- **A.** \(\binom99\)
- **B.** \(9!\)
- **C.** \(9^9\)
- **D.** \(9\cdot9\)

**Answer: B — 362,880.**

This is a permutation of nine distinct dogs into nine distinct positions:

\[
\boxed{9!=362880}.
\]

## 11. Assign three diets to cats — June 2022

**Source:** D053 Q1.2, [paper p.1](<../../past exams/quizes/2022/20220617/sol part 1 - quiz A ex A.pdf#page=1>).

**Question.** There are seven cats. Three different cats are selected to test a special diet: the first receives DIET_A, the second DIET_B and the third DIET_C. How many different selections and assignments are possible?

- **A.** \(7!\)
- **B.** \(7\cdot6\cdot5\)
- **C.** \(7^3\)
- **D.** \(7\cdot5\)

**Answer: B — 210.**

The diets define three different roles. Once a cat is assigned, it cannot be selected again:

\[
\boxed{7\cdot6\cdot5=\frac{7!}{4!}=210}.
\]

**Common mistake:** \(\binom73=35\) selects the cats but leaves out their diet assignments. Multiplying by \(3!\) restores the missing assignments.

## 12. Animal vectors — September 2022

**Source:** D056 Q1.2, [paper p.1](<../../past exams/quizes/2022/20220912/solutions part 1.pdf#page=1>).

**Question.** There are four cats \(C_1,\ldots,C_4\), four dogs \(D_1,\ldots,D_4\), four elephants \(E_1,\ldots,E_4\), and four giraffes \(G_1,\ldots,G_4\). How many four-element vectors \((C_i,D_j,E_k,G_m)\) can be generated, with a cat in the first position, a dog in the second, an elephant in the third and a giraffe in the fourth?

- **A.** \(16!\)
- **B.** \(4\cdot3\cdot2\cdot1\)
- **C.** \(4^4\)
- **D.** \(4!\,4!\)

**Answer: C — 256.**

Each of the four positions has four available choices, from a different animal category:

\[
\boxed{4\cdot4\cdot4\cdot4=4^4=256}.
\]

Choosing a cat does not reduce the number of available dogs. Therefore the factors do not decrease.

## 13. Select cats and giraffes — January 2023, version A

**Source:** D063 Q1.2, [paper p.1](<../../past exams/quizes/2022-2023/01 Exam January 24th/Prob - quiz A.pdf#page=1>).

**Question.** From four different cats and six different giraffes, how many unordered sets of six animals containing two cats and four giraffes can be formed?

- **A.** 90
- **B.** 24
- **C.** 1024
- **D.** 48

**Answer: A — 90.**

Choose the cats and giraffes separately, then multiply:

\[
\boxed{\binom42\binom64=6\cdot15=90}.
\]

**Remember:** this asks for a number of sets, so there is no probability denominator and no ordering factor.

## 14. Select circles and squares — stored under January 2023, version B

**Source:** D064 Q1.2, [paper p.1](<../../past exams/quizes/2022-2023/01 Exam January 24th/Prob - quiz B.pdf#page=1>).

**Date note:** the paper prints 17 June 2022; January 2023 is its index storage grouping.

**Question.** From four different circles and six different squares, how many unordered sets of six elements containing two circles and four squares can be formed?

- **A.** 90
- **B.** 24
- **C.** 1024
- **D.** 48

**Answer: A — 90.**

\[
\boxed{\binom42\binom64=6\cdot15=90}.
\]

The counting structure is identical to question 13; changing the objects does not change the method.

## 15. First roll is 1 and total is 7 — February 2023, version A

**Source:** D070 QA1.1, [paper p.1](<../../past exams/quizes/2022-2023/02 Exam February 10/20230210_A_B quiz probability.pdf#page=1>).

**Source note:** the index restates this as asking for a valid statement. The original paper asks for the **false** statement, which is the question answered here. The folder identifies the February 10 sitting; the printed date reads 06 February 2023 with handwritten correction marks.

**Question.** A fair die is rolled twice independently. Let A mean “the first roll is 1” and B mean “the total of the two rolls is 7.” Which statement is false?

- **A.** A and B are independent.
- **B.** \(P(A\cap B)=1/36\).
- **C.** \(P(B\mid A)=0\).
- **D.** \(P(A\cup B)=11/36\).

**Answer: C is false.**

There are 36 equally likely ordered roll pairs. Six start with 1; six sum to 7. Only \((1,6)\) satisfies both events. Thus,

\[
P(A)=P(B)=\frac16,\qquad P(A\cap B)=\frac1{36}.
\]

Consequently,

\[
\boxed{P(B\mid A)=\frac{1/36}{1/6}=\frac16\ne0}.
\]

Also, \(P(A\cap B)=P(A)P(B)\), so A and B really are independent, and

\[
P(A\cup B)=\frac16+\frac16-\frac1{36}=\frac{11}{36}.
\]

**Remember:** events can depend on overlapping physical information and still be independent. Check the probabilities.

## 16. Committee of three men and two women — February 2023, version A

**Source:** D070 QA1.2, [paper p.1](<../../past exams/quizes/2022-2023/02 Exam February 10/20230210_A_B quiz probability.pdf#page=1>).

**Question.** A committee of five is selected from six men and nine women. How many committees containing three men and two women are possible?

- **A.** 720
- **B.** 12
- **C.** 1024
- **D.** 54

**Answer: A — 720.**

Committee members have no assigned roles, so order is irrelevant:

\[
\boxed{\binom63\binom92=20\cdot36=720}.
\]

The lecture also considers a probability version. If a five-person committee were chosen uniformly from all 15 people, its probability of having this composition would be \(720/\binom{15}{5}\). This MCQ asks only for the count.

## 17. Red die is 3 and total is 7 — February 2023, version B

**Source:** D070 QB1.1, [paper p.2](<../../past exams/quizes/2022-2023/02 Exam February 10/20230210_A_B quiz probability.pdf#page=2>).

**Source note:** as in question 15, the original asks for the **false** statement, despite the index restatement saying “valid.”

**Question.** Two fair dice, one red and one green, are rolled independently. Let A mean “the red die shows 3” and B mean “the total is 7.” Which statement is false?

- **A.** A and B are independent.
- **B.** \(P(A\cap B)=1/36\).
- **C.** \(P(A\cup B)=11/36\).
- **D.** \(P(B\mid A)=0\).

**Answer: D is false.**

Among the 36 ordered outcomes, six have red 3, six total 7, and only \((3,4)\) satisfies both. Therefore,

\[
P(A)=P(B)=\frac16,\qquad P(A\cap B)=\frac1{36},
\]

\[
\boxed{P(B\mid A)=\frac{1/36}{1/6}=\frac16\ne0}.
\]

The intersection equals the product of the marginal probabilities, so A is true. The union is \(1/6+1/6-1/36=11/36\), so C is true as well.

## 18. Committee of two men and three women — February 2023, version B

**Source:** D070 QB1.2, [paper p.2](<../../past exams/quizes/2022-2023/02 Exam February 10/20230210_A_B quiz probability.pdf#page=2>).

**Question.** A committee of five is selected from nine men and six women. How many committees containing two men and three women are possible?

- **A.** 1024
- **B.** 12
- **C.** 720
- **D.** 54

**Answer: C — 720.**

\[
\boxed{\binom92\binom63=36\cdot20=720}.
\]

This is a separate indexed version, with the same numerical count as question 16 but a different correct option letter.

## 19. Security code with repetition — June 2023

**Source:** D073 Q1.2, [paper p.1](<../../past exams/quizes/2022-2023/03 Exam June 15/20230615 quiz sol and text.pdf#page=1>).

**Question.** A security code has the ordered form \((X,Y,A,B,C)\): two letters from a 26-letter alphabet followed by three digits from \(\{0,1,\ldots,9\}\). Letters and digits may be repeated. How many codes are possible?

- **A.** \(\binom{26}{2}\binom{10}{3}\)
- **B.** \(26\cdot25\cdot10\cdot9\cdot8\)
- **C.** \(26!\,10!\)
- **D.** \(26^2\cdot10^3\)

**Answer: D — 676,000.**

Repetition leaves every choice available at every position:

\[
\boxed{26\cdot26\cdot10\cdot10\cdot10=26^2 10^3=676000}.
\]

Zero is allowed in the first digit position: this is a code, not a three-digit integer.

## 20. Security code without repetition — September 2023

**Source:** D078 Q1.2, [paper p.1](<../../past exams/quizes/2022-2023/04 Exam September 04/20230904 quiz solution .pdf#page=1>).

**Question.** A security code has the ordered form \((X,Y,A,B,C)\): two letters from a 26-letter alphabet followed by three digits from \(\{0,1,\ldots,9\}\). Letters cannot repeat, and digits cannot repeat. How many codes are possible?

- **A.** \(\binom{26}{2}\binom{10}{3}\)
- **B.** \(26\cdot25\cdot10\cdot9\cdot8\)
- **C.** \(26!\,10!\)
- **D.** \(26^2\cdot10^3\)

**Answer: B — 468,000.**

There are 26 choices for the first letter and 25 for the second. There are ten, nine and eight choices for the successive digits:

\[
\boxed{26\cdot25\cdot10\cdot9\cdot8=468000}.
\]

**Common mistake:** option A ignores order. To recover the correct count from A, multiply by \(2!3!\), the numbers of arrangements of the chosen letters and digits.

## Complete answer key and coverage check

Every row below corresponds to one MCQ occurrence in the M2 index, in the same order.

| No. | Indexed source question | Correct option | Result |
| --- | --- | --- | --- |
| 1 | D001 Q1.1 | D | 5,040 |
| 2 | D007 Q1 | C | \(7/10\) |
| 3 | D009 Q1 | A | \(11/20\) |
| 4 | D017 Q1 | C | \(3/100\) |
| 5 | D026 Q1 | B | \(2/9\) |
| 6 | D032 Q1 | C | \(5/12\) |
| 7 | D037 Q1 | A | \(4/5\) |
| 8 | D043 Q1.1 | A | \(1/12\) |
| 9 | D048 Q1.2 | D | \(7!=5040\) |
| 10 | D098 QB1.2 | B | \(9!=362880\) |
| 11 | D053 Q1.2 | B | 210 |
| 12 | D056 Q1.2 | C | 256 |
| 13 | D063 Q1.2 | A | 90 |
| 14 | D064 Q1.2 | A | 90 |
| 15 | D070 QA1.1 | C — false | Actually \(P(B\mid A)=1/6\) |
| 16 | D070 QA1.2 | A | 720 |
| 17 | D070 QB1.1 | D — false | Actually \(P(B\mid A)=1/6\) |
| 18 | D070 QB1.2 | C | 720 |
| 19 | D073 Q1.2 | D | 676,000 |
| 20 | D078 Q1.2 | B | 468,000 |

## Practice without looking at the solutions

For each question, first write whether you need a count or a probability, whether order matters, and whether repetition is allowed. Then solve it from the question statement. Use the answer key only after writing your reasoning.

Especially compare questions 1 and 13 (assigned roles versus unordered sets), 9 and 11 (all objects versus some objects), and 19 and 20 (repetition allowed versus forbidden).
