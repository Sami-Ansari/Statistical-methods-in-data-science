# M4 exam questions — source-checked lecture practice

**Opening PDFs:** links open in your system PDF reader. Page numbers remain visible; choose the printed physical page manually.

Updated 8 December 2026. **MCQs:** **2 MCQs**; 1 session; **1 year**: 2023. **Written questions:** **9 exercises / 13 subparts**; 7 sessions; **4 years**: 2020, 2023, 2024, 2025. These are source occurrences; versions in one session do not add sessions.

Only directly requested generic univariate PDF/PMF/CDF/support methods are listed as this lecture’s practice. Shared data is checked against the paper and restated; requested tasks and all retained MCQ alternatives are transcribed with normalized typography. No worked solutions are added.

D identifies a source PDF; Q identifies its quiz question; E identifies its original written exercise and the parentheses its labelled subpart. Every other part remains in the full catalogue. The [529-entry audit](<M4_M5_Question_Coverage_Audit.csv>) accounts for every MCQ and written subpart.

## MCQs directly testing M4

### 2023 — D070 QA1.3: CDF as integral of a continuous density

**Year/session:** **2023**; Exams 2022-2023/02 Exam February 10. **Source:** [D070 QA1.3 p.1](<quizes/2022-2023/02%20Exam%20February%2010/20230210_A_B%20quiz%20probability.pdf>).

**Paper question (transcribed; notation normalized):** Let X be a random variable with probability density function fX(x), fX(x)>0, x∈ℝ. The cumulative distribution function of X, FX(t), is defined as:

| Original option / order | Printed alternative |
| --- | --- |
| A | ∫ from −t to t of fX(x) dx |
| B | ∫ from −∞ to +∞ of fX(x) dx |
| C | ∫ from −∞ to t of fX(x) dx |
| D | ∫ from −∞ to x of fX(t) dt |

**Lecture:** [M4 pp.11–12](<../Bibbona/empty%20slides/MMCS4.pdf>) — CDF as an integral.

**Source notation/date:** the alternatives mix x and t as evaluation/dummy symbols. Both versions’ printed wording is preserved rather than silently repaired. The underlying day 06 is overwritten to 10 February 2023; same-folder A/B contributes one session.

### 2023 — D070 QB1.3: CDF density-integral definition, second version

**Year/session:** **2023**; Exams 2022-2023/02 Exam February 10. **Source:** [D070 QB1.3 p.2](<quizes/2022-2023/02%20Exam%20February%2010/20230210_A_B%20quiz%20probability.pdf>).

**Paper question (transcribed; notation normalized):** Let X be a random variable with probability density function fX(x), fX(x)>0, x∈ℝ. The cumulative distribution function of X, FX(x), is defined as:

| Original option / order | Printed alternative |
| --- | --- |
| A | ∫ from −t to t of fX(x) dx |
| B | ∫ from −∞ to +∞ of fX(x) dx |
| C | ∫ from −∞ to t of fX(x) dx |
| D | ∫ from −∞ to x of fX(t) dt |

**Lecture:** [M4 pp.11–12](<../Bibbona/empty%20slides/MMCS4.pdf>) — CDF as an integral.

**Source notation/date:** version B prints FX(x), while version A prints FX(t); the same alternatives are retained. The archive comparison treats this as the already-flagged notation inconsistency, not a new task. This is the same normalized session as version A.

## Written questions directly testing M4

### 2020 — D006 E1: Fertilizer weights: density and shifted exponentials

**Year/session:** **2020**; 2020-07-01. **Source:** [D006 E1(a) p.1](<exercises/2020/20200701/Part%20I%20Exercise%20I.pdf>). **Version/form:** Not stated.

**Shared data (checked against the paper):** X₁,…,X₁₀₀ are iid actual net weights of nominal 50-lb fertilizer bags. For part (a), f(x)=k exp(x−48) for 48≤x≤51 and 0 otherwise. Part (b) changes the model to Xi=49+Yi with Yi exponential; those later moment/CLT tasks are not M4 practice.

| Year / original subpart / source page | Source requested task (transcribed; notation normalized) | Method from this lecture / physical slide pages |
| --- | --- | --- |
| 2020 — [D006 E1(a) p.1](<exercises/2020/20200701/Part%20I%20Exercise%20I.pdf>) | Determine k such that f(x) is a legitimate probability density function. | T07 — [M4 pp.11–16](<../Bibbona/empty%20slides/MMCS4.pdf>) |

### 2023 — D079 E2: Reaction time with inverse-square density

**Year/session:** **2023**; Exams 2022-2023/04 Exam September 04. **Source:** [D079 E2(a) p.1](<exercises/2022-2023/04%20Exam%20September%2004/20230904%20solutions.pdf>). **Version/form:** A.

**Shared data (checked against the paper):** Reaction time X (seconds) has density fX(x)=5/(4x²) for 1≤x≤5 and 0 otherwise. Part (b) asks for the expectation and belongs to M8; parts (a) and (c) directly use a generic PDF/CDF.

| Year / original subpart / source page | Source requested task (transcribed; notation normalized) | Method from this lecture / physical slide pages |
| --- | --- | --- |
| 2023 — [D079 E2(a) p.1](<exercises/2022-2023/04%20Exam%20September%2004/20230904%20solutions.pdf>) | Obtain the cumulative distribution function. | T07 — [M4 pp.11–16](<../Bibbona/empty%20slides/MMCS4.pdf>) |
| 2023 — [D079 E2(c) p.1](<exercises/2022-2023/04%20Exam%20September%2004/20230904%20solutions.pdf>) | What is the probability that the reaction time is at most 2 sec? | T07 — [M4 pp.11–16](<../Bibbona/empty%20slides/MMCS4.pdf>) |

### 2024 — D084 E1: Overbooked flights and arrival events

**Year/session:** **2024**; Exams 2023-2024/01 - January. **Source:** [D084 E1(1) p.1](<exercises/2023-2024/01%20-%20January/Exercises%20-%20Fontana.pdf>). **Version/form:** A.

**Shared data (checked against the paper):** A plane has 40 seats and 45 ticketed passengers. Y counts the passengers who show up. Use the supplied PMF below. Only part 1 is M4 practice; the repeated-flight binomial task and arrival-independence question have their own lecture assignments.

| y (as printed) | 35 | 36 | 37 | 38 | 39 | 40 | 41 | 42 | 42 | 44 | 45 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| pY(y) | .05 | .11 | .11 | .15 | .25 | .16 | .06 | .05 | .03 | .02 | .01 |

**Source limitation:** the table prints 42 twice; it has not been silently relabelled. That typo is above the 40-seat threshold, so it does not change the event requested here. Stored in the January 2024 folder; the paper prints 05 February 2024.

| Year / original subpart / source page | Source requested task (transcribed; notation normalized) | Method from this lecture / physical slide pages |
| --- | --- | --- |
| 2024 — [D084 E1(1) p.1](<exercises/2023-2024/01%20-%20January/Exercises%20-%20Fontana.pdf>) | What is the probability that the flight will accommodate all ticketed passengers who show up? | T07 — [M4 pp.4–9](<../Bibbona/empty%20slides/MMCS4.pdf>) |

### 2024 — D084 E2: Age mixture of inverse-square reaction-time models

**Year/session:** **2024**; Exams 2023-2024/01 - January. **Source:** [D084 E2(1) p.2](<exercises/2023-2024/01%20-%20January/Exercises%20-%20Fontana.pdf>). **Version/form:** A.

**Shared data (checked against the paper):** For age 7, fX₁(x)=5/(4x²) on [1,5], zero elsewhere. For age 10, fX₂(x)=k/x² on [1,6], zero elsewhere. Part 1 asks for normalization only. Part 2 later samples from a population with 20% aged 7 and 80% aged 10; its mixture/Bayes tasks are M3 practice.

**Date note:** January 2024 folder; printed 05 February 2024. The folder grouping is retained for frequencies.

| Year / original subpart / source page | Source requested task (transcribed; notation normalized) | Method from this lecture / physical slide pages |
| --- | --- | --- |
| 2024 — [D084 E2(1) p.2](<exercises/2023-2024/01%20-%20January/Exercises%20-%20Fontana.pdf>) | Determine the value of k for fX₂(x) to be a legitimate probability density function. | T07 — [M4 pp.11–16](<../Bibbona/empty%20slides/MMCS4.pdf>) |

### 2024 — D096 E1: First player to ten game wins

**Year/session:** **2024**; Exams 2023-2024/03 - June. **Source:** [D096 E1(2.i) p.1](<exercises/2023-2024/03%20-%20June/Exercises%20-%20Fontana.pdf>). **Version/form:** A.

**Shared data (checked against the paper):** Two friends play independent games until one has won ten games. X is the number of games played. The original no-draw case uses win probabilities p and 1−p and has X∈{10,…,19}. Part 2 adds draws with probabilities p, q and 1−p−q>0. Only its possible-values question is included in M4; the PMF and extended count probability remain under M9/E01.

| Year / original subpart / source page | Source requested task (transcribed; notation normalized) | Method from this lecture / physical slide pages |
| --- | --- | --- |
| 2024 — [D096 E1(2.i) p.1](<exercises/2023-2024/03%20-%20June/Exercises%20-%20Fontana.pdf>) | If a draw is possible, with P(SA)=p, P(SB)=q, and P(draw)=1−p−q>0, what are the possible values of X? | T07 — [M4 pp.2–4](<../Bibbona/empty%20slides/MMCS4.pdf>) |

### 2024 — D102 E1: Symmetric three-point distribution with unknown mass

**Year/session:** **2024**; Exams 2023-2024/04 - september. **Source:** [D102 E1(1) p.1](<exercises/2023-2024/04%20-%20september/Exiercise%20Mastrantonio.pdf>). **Version/form:** Not stated.

**Shared data (checked against the paper):** X takes values −1,0,1 with P(X=−1)=θ/2, P(X=1)=θ/2 and P(X=0)=1−θ. The parent later supplies n=10 observations with n₀=4 and n₁=3. Those data are for the likelihood/moment-estimation tasks; admissibility in part 1 uses only the PMF.

| Year / original subpart / source page | Source requested task (transcribed; notation normalized) | Method from this lecture / physical slide pages |
| --- | --- | --- |
| 2024 — [D102 E1(1) p.1](<exercises/2023-2024/04%20-%20september/Exiercise%20Mastrantonio.pdf>) | Determine which values of θ are admissible. | T07 — [M4 pp.4–9](<../Bibbona/empty%20slides/MMCS4.pdf>) |

### 2025 — D119 E2: Asymmetric three-point PMF, transformation and a limit

**Year/session:** **2025**; Exams 2024-2025/01 January. **Source:** [D119 E2(1) p.1](<exercises/2025/probability/250121_part2_B.pdf>). **Version/form:** B.

**Shared data (checked against the paper):** X takes values −1,0,1 with P(X=−1)=θ/3, P(X=0)=2θ/3 and P(X=1)=1−θ. Part 5 asks for a continuous Z whose CDF matches FX at the three specified points. Variance, the transformed variable exp(X²), and a limit sequence are separate later-method tasks.

| Year / original subpart / source page | Source requested task (transcribed; notation normalized) | Method from this lecture / physical slide pages |
| --- | --- | --- |
| 2025 — [D119 E2(1) p.1](<exercises/2025/probability/250121_part2_B.pdf>) | Determine which values of θ are admissible. | T07 — [M4 pp.4–9](<../Bibbona/empty%20slides/MMCS4.pdf>) |
| 2025 — [D119 E2(5) p.1](<exercises/2025/probability/250121_part2_B.pdf>) | Write down the probability density fZ(z) of a continuous random variable Z such that its probability distribution FZ(z) has the same values as that of X at the three points −1, 0, 1, therefore such that FZ(−1)=FX(−1), FZ(0)=FX(0), FZ(1)=FX(1). Be aware that there are infinite possible solutions. | T07 / G06 — [M4 pp.11–16](<../Bibbona/empty%20slides/MMCS4.pdf>) |

### 2025 — D121 E1: Linear density with lower endpoint one

**Year/session:** **2025**; Exams 2024-2025/02 february. **Source:** [D121 E1(1) p.1](<exercises/2025/probability/250207_part2.pdf>). **Version/form:** Not stated.

**Shared data (checked against the paper):** X has density fX(x)=2x−1 for 1≤x≤A and 0 elsewhere. The lower endpoint is 1 in the question paper. Only normalization and the original-variable CDF are M4 practice; later moments, logarithmic transformations and convergence remain with their methods.

| Year / original subpart / source page | Source requested task (transcribed; notation normalized) | Method from this lecture / physical slide pages |
| --- | --- | --- |
| 2025 — [D121 E1(1) p.1](<exercises/2025/probability/250207_part2.pdf>) | Find A. | T07 — [M4 pp.11–16](<../Bibbona/empty%20slides/MMCS4.pdf>) |
| 2025 — [D121 E1(2) p.1](<exercises/2025/probability/250207_part2.pdf>) | Calculate the distribution function FX(x) of X. | T07 — [M4 pp.11–16](<../Bibbona/empty%20slides/MMCS4.pdf>) |

### 2025 — D122 E1: Worked lower-endpoint-one-half variant of the linear density

**Year/session:** **2025**; Exams 2024-2025/02 february. **Source:** [D122 E1(1) p.1](<exercises/2025/probability/250207_part2_sol.pdf>). **Version/form:** Not stated.

**Shared data (checked against the paper):** The solution sheet explicitly restates a changed-support variant: fX(x)=2x−1 for 1/2≤x≤A and 0 elsewhere. Its lower endpoint is 1/2, unlike D121. The printed tasks are recoverable, so they are retained as a distinct variant in the same folder session; its duplicate Exercise 2 adds no new occurrence.

**Recoverable solution variant:** only the explicitly printed/restated requests are transcribed. The changed support is retained; missing original wording has not been invented.

| Year / original subpart / source page | Source requested task (transcribed; notation normalized) | Method from this lecture / physical slide pages |
| --- | --- | --- |
| 2025 — [D122 E1(1) p.1](<exercises/2025/probability/250207_part2_sol.pdf>) | Find A. | T07 — [M4 pp.11–16](<../Bibbona/empty%20slides/MMCS4.pdf>) |
| 2025 — [D122 E1(2) p.1](<exercises/2025/probability/250207_part2_sol.pdf>) | Calculate the distribution function FX(x) of X. | T07 — [M4 pp.11–16](<../Bibbona/empty%20slides/MMCS4.pdf>) |

## Previously listed written questions moved to their requested methods

Every row remains in the full catalogue. This list records removal from M4, not deletion of a question.

| Year / question / physical page | Requested task, summarized | Retained study destination |
| --- | --- | --- |
| 2020 — [D002 E1(a) · p.1](<exercises/2020/20200203/02%20Exercises%20part%20I.pdf>) | One toast exceeds 35 calories | M10 |
| 2020 — [D003 E2(a) · p.1](<exercises/2020/20200217/02%20Exercises%20part%20I.pdf>) | IT count PMF and positive-probability support | M9 |
| 2020 — [D005 E2(b) · p.1](<exercises/2020/20200701/Part%20I%20Exercise%202.pdf>) | Both dinner prices are at most fifteen | M5 |
| 2021 — [D023 E1(c) · p.1](<exercises/2021/20210223/Exam%20SMDS%202%20-%20Ex1a%20sol.pdf>) | General PMF of top-n teams playing at home | M9 |
| 2021 — [D031 E2(1) · p.1](<pdf_links/D031_2021-06-30.pdf>) | Determine the probability mass function (pmf) of Y. | M2 |
| 2022 — [D056 E2(1) · p.2](<exercises/2022/20220912/solutions%20part%201.pdf>) | PMF of a capped geometric transmission count | M9 |
| 2023 — [D061 E2(2.b.i) · p.1](<exercises/2022-2023/01%20Exam%20January%2024th/Prob%20-%20exercises%20A.pdf>) | Fixed-position PMF for n=4 without replacement | E01 (partial or missing theory) |
| 2023 — [D062 E2(2.b.i) · p.1](<exercises/2022-2023/01%20Exam%20January%2024th/Prob%20-%20exercises%20B.pdf>) | Fixed-position PMF for n=4 without replacement | E01 (partial or missing theory) |
| 2023 — [D079 E1(a) · p.1](<exercises/2022-2023/04%20Exam%20September%2004/20230904%20solutions.pdf>) | Determine the probability mass function (pmf) of X. | M2 |
| 2024 — [D084 E2(2.a) · p.2](<exercises/2023-2024/01%20-%20January/Exercises%20-%20Fontana.pdf>) | What is the probability that the reaction time of the extracted child is less than 4 seconds? | M3 |
| 2025 — [D119 E2(3) · p.1](<exercises/2025/probability/250121_part2_B.pdf>) | Parameter minimizing the variance and its interpretation | M8 |
| 2025 — [D119 E2(4) · p.1](<exercises/2025/probability/250121_part2_B.pdf>) | PMF and CDF of exp(X²) | M6, M10 |
| 2025 — [D121 E1(5) · p.1](<exercises/2025/probability/250207_part2.pdf>) | Log-transformed threshold probability | M6, M10 |
| 2025 — [D121 E2(1) · p.1](<exercises/2025/probability/250207_part2.pdf>) | Choose and justify a daily call-count model | M9 |
| 2025 — [D121 E2(3) · p.1](<exercises/2025/probability/250207_part2.pdf>) | Poisson upper-tail formulas above 35 | M9 |
| 2025 — [D122 E1(5) · p.1](<exercises/2025/probability/250207_part2_sol.pdf>) | Probability after the same logarithmic transformation | M6, M10 |
| 2025 — [D124 E2(1) · p.1](<exercises/2025/probability/25_estiva_part2%20copia.pdf>) | Choose a model for the minute count | M9 |
| 2026 — [D125 E1(3) · p.1](<exercises/2026/probability/260915_part2.pdf>) | PMF and CDF of the difference U | M6, M9, M10 |
| 2026 — [D125 E1(8) · p.1](<exercises/2026/probability/260915_part2.pdf>) | PMF and CDF of the squared-difference transform W | M6, M10 |
| 2026 — [D125 E2(3) · p.1](<exercises/2026/probability/260915_part2.pdf>) | Affordability with a fixed token allocation | M6, M10 |

## Previously listed MCQs moved to their requested methods

| Year / question / physical page | Requested task, summarized | Retained study destination |
| --- | --- | --- |
| 2020 — [D001 Q1.3 p.1](<quizes/2020/20200203/01%20Quiz%20part%20I.pdf>) | X takes values 2.3,3.3,4.3 with probabilities 0.3,0.6,0.1. Calculate Var(−2X+4). | M8 |
| 2020 — [D008 Q1 p.1](<quizes/2020/20200701/portale%20quiz%2001%2002.pdf>) | X has a Binomial(3,1/3) distribution. Which of the proposed statements about its probabilities and expected value is false? | M8, M9 |
| 2021 — [D040 Q4 p.1](<quizes/2021/20210915/part2%20-%20quizzes%20and%20exercises%20-%20sols.pdf>) | A Kolmogorov–Smirnov goodness-of-fit test compares the empirical CDF with a specified null CDF. Which rejection rule is correct for the supremum-distance statistic? | S13 (partial or missing theory) |
| 2022 — [D043 Q1.3 p.1](<quizes/2022/20220131/20220131%20quiz%20sol%20version%20a.pdf>) | X counts successes in a sample of size 3 drawn without replacement from five objects, three of them successes. Which proposed statement about its support or probabilities is false? | M9 |
| 2022 — [D045 Q1 p.1](<quizes/2022/20220131/20220131part%202.pdf>) | Which proposed statement correctly defines convergence in distribution? Compare CDF convergence at continuity points with statements involving probabilities of deviations. | M11 |
| 2024 — [D086 Q1.4 p.1](<quizes/2023-2024/01%20-%20January/Quiz%20Fontana%20-%20%20Solution.pdf>) | X~Normal(10,9), where9 is the variance. Express P(X>13) using the standard normal CDF. | M10, D |
| 2024 — [D092 Q1.4 p.1](<quizes/2023-2024/02-%20February/Quiz%20-%20Fontana.pdf>) | X~Normal(10,9²). Express P(X<13) using the standard normal CDF. | M10, D |
| 2024 — [D098 QA1.4 p.1](<quizes/2023-2024/03%20-%20June/Quiz%20-%20Fontana.pdf>) | X~Normal(20,4²). Express P(X<12) using the standard normal CDF. | M10, D |
| 2025 — [D123 Q2 p.1](<quizes/2025/probability/250901_quiz.pdf>) | A total duration T is Uniform(0,24). Calculate P(T>3 given T>1). | M3, M10 |
