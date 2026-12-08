# MCQ Yearly Counts and Lecture Patterns

**M4/M5 source audit, 8 December 2026:** direct requested methods now determine the M4/M5 lists. Generic PMF/CDF notation, using a joint table for moments, and likelihood inputs do not add practice to those lectures. D090 E1(2) was added to M5; D049 E2(b) stays M5 because its dependent joint table does not meet the independent-maximum assumption. All **192 MCQ IDs and 337 written-subpart IDs (100 parent occurrences)** are retained. The corrected lists include source tasks, tables, MCQ alternatives and relocation records; [the complete 529-entry audit](<M4_M5_Question_Coverage_Audit.csv>) records every catalogue ID. M1–M3’s earlier written corrections remain intact.

**Opening PDFs:** links open the paper or slides in your system PDF reader. Page references remain beside each link; select that page in the reader. Automatic page jumps are disabled here to work around the Markdown preview’s PDF-link problem.

Prepared 6 December 2026. Scope: the **60 PDFs in `quizes`**, using the reviewed **192-question MCQ catalogue** and the expanded lecture mapping. This report analyses MCQ patterns; the current portal assessment rules are included for context. It adds question-position analysis to the existing guides; it does not change their catalogue or sources.

## 0. Current-year portal rules and what they establish

**Source:** the assessment-and-grading text you supplied from the course portal on 6 December 2026, described by you as this year's rules. The excerpt itself does not name an academic year. It is recorded here as supplied; no portal URL or independent verification is claimed.

**The stated written exam has 8 MCQs and 4 exercises over two hours.** This confirms the overall eight-question format. The historical four-question probability and four-question statistics blocks fit that total, but **the portal excerpt does not guarantee a 4+4 subject split, fixed question positions, or one MCQ from each named lecture**. The distributions below remain historical observations.

| Item | Rule in the supplied portal text |
| --- | --- |
| Written duration | 2 hours overall. The 8 MCQs have a maximum of 20 minutes. |
| MCQ marking | 1 point per correct answer; 0 for an incorrect or unanswered question. Maximum 8 points. |
| MCQ materials | No textbooks, student notes or formula sheets. A non-programmable electronic calculator is allowed. |
| Exercises | 4 exercises, worth up to 24 points in total. The excerpt does not state that each exercise has equal weight. |
| Exercise materials | One prepared formula sheet: one sheet, double-sided. A non-programmable electronic calculator is allowed. |
| Written total | MCQ points plus exercise points, with 32 available points. Totals of 31 or 32 receive 30 e lode. |
| Passing conditions | Both at least 4 MCQ points and at least 18 total points are required. |
| Optional oral | Available on request after passing the written exam under both conditions above; the written mark can increase or decrease by no more than 6 points. |
| Scope and emphasis | Both written and oral cover all course subjects. The stated aim stresses applying the methods and understanding software tools, with less emphasis on mathematical proofs. The oral also checks concepts, results, examples and simple exercises. |

### Passing-score combinations

The exercise requirement below is calculated from the stated total threshold, not a separately stated exercise-section cutoff.

| Correct MCQs / MCQ points | Minimum exercise points to reach 18 | Written pass possible? |
| --- | --- | --- |
| 0–3 | No exercise score can compensate for the MCQ minimum | No |
| 4 | 14 | Yes, if both thresholds are met |
| 5 | 13 | Yes, if both thresholds are met |
| 6 | 12 | Yes, if both thresholds are met |
| 7 | 11 | Yes, if both thresholds are met |
| 8 | 10 | Yes, if both thresholds are met |

For example, **3 MCQ points + 24 exercise points = 27 total still fails the MCQ condition**. Conversely, 4 MCQ points + 14 exercise points meets both stated passing thresholds.

### How this changes preparation

- **Practise eight questions together within 20 minutes.** That is an average budget of 2.5 minutes per MCQ, not a separate time limit for each question. Old four-question blocks can be paired for practice; such a practice pair is not necessarily one historical exam sitting.
- **Prepare MCQ definitions and short calculations without a formula sheet.** Use the lecture patterns to prioritize revision while covering the full syllabus; the portal states no lecture quota or excluded topics.
- **Attempt every MCQ within the time limit.** Under the stated marking, an incorrect answer has the same score as leaving it blank, so guessing carries no points penalty.
- **Reserve substantial practice for the four exercises.** They supply up to 24 of the 32 available points. If the full 20 minutes is used for quizzes, 100 minutes remain within the two-hour total; the excerpt does not separately guarantee a fixed 100-minute exercise allocation.
- **Prepare the double-sided formula sheet for the exercise section.** It cannot be used for MCQs. The existing lecture/exercise guides provide the topic references for deciding what to include.

The portal information changes how the historical patterns should be used, not the archive counts: **192 stored MCQ occurrences are spread across years and versions; the current stated exam has eight MCQs overall.**

## 1. What pattern is supported?

**Yes: there are clear period-specific patterns in the probability quizzes, but no permanent rule that one question must come from each lecture.** The most useful findings are:

- **Eight MCQs overall under the supplied current portal rules; four per complete historical subject block:** all 43 complete archived forms have four numbered questions. Probability and statistics are analysed separately. Where both blocks exist for one version of a sitting, they total eight MCQs. The portal does not explicitly require four from each subject or fix lecture/topic quotas.
- **Probability, 2022–2023:** Question 2 is counting/sampling in **7 of 8 session groups**; Question 4 is expectation/variance/covariance in **all 8**. Those correspond mainly to **M2** and **M8**, with distribution formulas from M9/M10 as needed.
- **Probability, the four papers grouped under 2024:** all four put an event-probability question first, a joint-table question second, and a variance/standard-deviation question third. Normal probability is fourth in three of the four. The January file has a conflicting old printed date, so this is a pattern in the 2024 storage group, not four independently verified 2024 sittings.
- **Probability, 2025–2026:** the three available forms all use joint distributions and LLN/CLT, but in changing positions. D126 Q2 directly tests M5 conditioning; Q3 uses that table to request covariance (M8). D120 Q1 and Q3 both directly use M8 moment methods.
- **Statistics:** confidence intervals/pivots are the most common main task in Question 3 (**8/21 session groups**), and testing/p-values in Question 4 (**8/21**). Those are useful tendencies, not a reliable four-slot template.

The broadest lecture connections are **M8: 82 MCQs**, **M10: 62**, **D: 39**, **HT: 38**, and **PE: 32**. These overlap: a normal-mean confidence interval can need normal theory, variance, sampling distributions and inference in the same question. They must not be added as separate MCQs.

## 2. How many MCQs are available for each year?

These are **MCQ occurrences in your supplied files**, not the total number the university administered during a year. A/B variants count separately here; answer companions and a duplicate solved/unsolved copy do not. Calendar buckets follow the expanded guide: January in academic folder `2023-2024` is grouped under **2024**. Uncertain headers remain flagged in section 8.

| Calendar bucket | MCQs | Probability content | Statistics content | Normalized session units | Complete 4-MCQ forms | Items with unverified position |
| --- | --- | --- | --- | --- | --- | --- |
| 2020 | 16 | 12 | 4 | 3 | 2 | 8 |
| 2021 | 24 | 12 | 12 | 3 | 3 | 12 |
| 2022 | 36 | 20 | 16 | 4 | 9 | 0 |
| 2023 | 48 | 24 | 24 | 4 | 12 | 0 |
| 2024 | 32 | 16 | 16 | 4 | 8 | 0 |
| 2025 | 24 | 8 | 16 | 5 | 6 | 0 |
| 2026 | 12 | 4 | 8 | 3 | 3 | 0 |
| **Total** | **192** | **96** | **96** | **26** | **43** | **20** |

**Read 2023 correctly:** 48 stored MCQs do not mean one 48-question examination. The collection has 12 four-question forms spread over four session groups, including parallel versions. Likewise, lower totals in 2025/2026 can reflect fewer supplied papers; they do not prove fewer questions were set.

**Duplicate-year sensitivity:** [D087](<quizes/2023-2024/01 - January/Quiz Mastrantonio -  Solution.pdf>) and [D108](<quizes/2024-2025/01 January/quiz.pdf>) contain the same four questions, with no printed date. The main table preserves their source-year placement. If D108 is treated purely as a duplicate stored copy, the collection has **188 occurrences**, and the 2025 bucket becomes **20** rather than 24. This does not resolve which year actually used that paper.

**Date sensitivity:** [D064](<quizes/2022-2023/01 Exam January 24th/Prob - quiz B.pdf>) is in January 2023 but prints 17 June 2022. Moving its four questions by the printed year would change 2022/2023 to **40/44** instead of 36/48. [D086](<quizes/2023-2024/01 - January/Quiz Fontana -  Solution.pdf>) is in January 2024 but prints 4 September 2023; moving it by that header would change 2023/2024 to **52/28** instead of 48/32. These are separate sensitivity examples, not cumulative corrections. The source evidence does not settle those dates. D098 version B is different: its explicitly attached old 2022 version is already allocated to 2022.

### What the counting units mean

| Unit | Rule used in this report |
| --- | --- |
| Occurrence | One catalogue question. Variants remain separate; exact reuse across sources is visible rather than globally deleted. |
| Complete form | One coherent set of printed positions 1–4. There are 19 probability-content forms and 24 statistics-content forms. |
| Session unit | A normalized folder/date group. Parallel A/B forms count once for a positional pattern. There are 16 probability groups with complete forms and 21 statistics groups with complete forms; these overlap across subjects. |
| 26 versus 27 sessions | This report follows the expanded combined guide: the probability file 250121_quiz_B.pdf is grouped with the January 2024–2025 statistics folder. The older quiz guide kept that filename date separately and therefore reported 27 groups. Their joint administration is not proven. Keeping them separate gives 27 archive groups; the probability-only and statistics-only positional results are unchanged. |
| Unverified position | 16 one-question portal exports all display Question 1; four D032 screenshots all display Domanda 1. Their 20 questions count in year/topic totals, but not in Question 1–4 patterns. |
| Subject | Probability/statistics describe the question content. D014 prints Part 1 despite statistics content; D120 is filed as probability but prints Part 2–B / Mastrantonio. These labels do not establish authorship or official exam-part totals. |
| Lecture connection | A concept needed by the MCQ is taught in this deck; this does not establish that a question was copied from a slide. Prerequisite/recap links can overlap. |
| Main task family | One descriptive family per MCQ is used only for slot comparisons. It simplifies multi-concept questions; all original topic codes and lecture connections remain in the detailed guides. Counting/sampling includes finite urn/hypergeometric problems. |

## 3. Which lectures contribute most often?

The following reproduces the reviewed lecture connections for all 192 MCQs, including the 20 whose printed positions cannot be recovered. “Years” means represented calendar buckets, with the date limitations above. A session is counted once per lecture, however many questions or versions use it. M8 appearing in all 26 normalized groups reflects its wide use as a foundation, not a dedicated M8 question in every form.

| Lecture | Connected MCQs | Of 192 (overlapping) | Probability / statistics | Session units | Years represented |
| --- | --- | --- | --- | --- | --- |
| [M8](<../Bibbona/empty slides/MMCS8.pdf>) — Expectation, variance, covariance and MGFs | 82 | 42.7% | 42 / 40 | 26 | 7: 2020, 2021, 2022, 2023, 2024, 2025, 2026 |
| [M10](<../Bibbona/empty slides/MMCS10.pdf>) — Continuous probability families | 62 | 32.3% | 28 / 34 | 23 | 7: 2020, 2021, 2022, 2023, 2024, 2025, 2026 |
| [D](<../Mastrantonio/slides/Distributions.pdf>) — Distributions: Gaussian vectors, chi-square, t and F | 39 | 20.3% | 15 / 24 | 23 | 7: 2020, 2021, 2022, 2023, 2024, 2025, 2026 |
| [HT](<../Mastrantonio/slides/hypothesis testing.pdf>) — Hypothesis tests, p-values and confidence intervals | 38 | 19.8% | 0 / 38 | 21 | 7: 2020, 2021, 2022, 2023, 2024, 2025, 2026 |
| [PE](<../Mastrantonio/slides/Point Estimate.pdf>) — Point estimation, bias, MSE and Fisher information | 32 | 16.7% | 0 / 32 | 18 | 7: 2020, 2021, 2022, 2023, 2024, 2025, 2026 |
| [M9](<../Bibbona/empty slides/MMCS9.pdf>) — Discrete probability families | 29 | 15.1% | 19 / 10 | 15 | 7: 2020, 2021, 2022, 2023, 2024, 2025, 2026 |
| [M3](<../Bibbona/empty slides/MMCS3.pdf>) — Conditional probability, Bayes and independence | 25 | 13.0% | 25 / 0 | 17 | 6: 2020, 2021, 2022, 2023, 2024, 2025 |
| [M2](<../Bibbona/empty slides/MMCS2.pdf>) — Counting equally likely outcomes | 20 | 10.4% | 20 / 0 | 14 | 4: 2020, 2021, 2022, 2023 |
| [M11](<../Bibbona/empty slides/MMCS11.pdf>) — Quantiles, convergence, LLN and CLT | 20 | 10.4% | 3 / 17 | 15 | 6: 2021, 2022, 2023, 2024, 2025, 2026 |
| [M1](<../Bibbona/empty slides/MMCS1.pdf>) — Probability and its axioms | 17 | 8.9% | 16 / 1 | 15 | 5: 2020, 2021, 2022, 2023, 2024 |
| [SS](<../Mastrantonio/slides/Sample statistics.pdf>) — Sample statistics, sampling laws and delta method | 15 | 7.8% | 0 / 15 | 11 | 6: 2020, 2021, 2022, 2023, 2025, 2026 |
| [M5](<../Bibbona/empty slides/MMCS5.pdf>) — Joint and conditional distributions | 8 | 4.2% | 8 / 0 | 8 | 4: 2021, 2024, 2025, 2026 |
| [M6](<../Bibbona/empty slides/MMCS6.pdf>) — Transformations of random variables | 5 | 2.6% | 2 / 3 | 5 | 4: 2021, 2024, 2025, 2026 |
| [M4](<../Bibbona/empty slides/MMCS4.pdf>) — Random variables and distribution functions | 2 | 1.0% | 2 / 0 | 1 | 1: 2023 |
| [M7](<../Bibbona/empty slides/MMCS7.pdf>) — Minima, maxima and order statistics | 2 | 1.0% | 0 / 2 | 1 | 1: 2023 |
| [MC](<../Mastrantonio/slides/monte carlo short.pdf>) — Monte Carlo methods | 1 | 0.5% | 0 / 1 | 1 | 1: 2025 |
| [October9](<../Mastrantonio/classes/october 9.pdf>) — October 9 computational class: simulation and integration | 1 | 0.5% | 0 / 1 | 1 | 1: 2025 |

**How to use this:** M8 and M10 support both blocks. For the probability block, add M1/M3 for events, M2 for the older counting slot, M5 for the later joint-table slot, M9 for discrete laws and M11 for recent limit questions. For the statistics block, PE and HT carry the main inference methods, supported by SS, D, M8, M10 and M11. October9 is a class supplement, not another core lecture deck.


### Lecture connections by calendar year

| Lecture | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 | Total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [M1](<../Bibbona/empty slides/MMCS1.pdf>) | 3 | 3 | 4 | 3 | 4 | 0 | 0 | 17 |
| [M2](<../Bibbona/empty slides/MMCS2.pdf>) | 4 | 3 | 5 | 8 | 0 | 0 | 0 | 20 |
| [M3](<../Bibbona/empty slides/MMCS3.pdf>) | 5 | 5 | 5 | 6 | 3 | 1 | 0 | 25 |
| [M4](<../Bibbona/empty slides/MMCS4.pdf>) | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 2 |
| [M5](<../Bibbona/empty slides/MMCS5.pdf>) | 0 | 1 | 0 | 0 | 4 | 2 | 1 | 8 |
| [M6](<../Bibbona/empty slides/MMCS6.pdf>) | 0 | 1 | 0 | 0 | 2 | 1 | 1 | 5 |
| [M7](<../Bibbona/empty slides/MMCS7.pdf>) | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 2 |
| [M8](<../Bibbona/empty slides/MMCS8.pdf>) | 7 | 12 | 13 | 18 | 14 | 13 | 5 | 82 |
| [M9](<../Bibbona/empty slides/MMCS9.pdf>) | 6 | 2 | 8 | 8 | 2 | 2 | 1 | 29 |
| [M10](<../Bibbona/empty slides/MMCS10.pdf>) | 4 | 11 | 9 | 14 | 10 | 10 | 4 | 62 |
| [M11](<../Bibbona/empty slides/MMCS11.pdf>) | 0 | 1 | 4 | 7 | 3 | 4 | 1 | 20 |
| [D](<../Mastrantonio/slides/Distributions.pdf>) | 3 | 7 | 6 | 8 | 6 | 5 | 4 | 39 |
| [SS](<../Mastrantonio/slides/Sample statistics.pdf>) | 1 | 3 | 3 | 5 | 0 | 1 | 2 | 15 |
| [PE](<../Mastrantonio/slides/Point Estimate.pdf>) | 2 | 3 | 5 | 10 | 5 | 5 | 2 | 32 |
| [HT](<../Mastrantonio/slides/hypothesis testing.pdf>) | 2 | 5 | 8 | 9 | 4 | 6 | 4 | 38 |
| [MC](<../Mastrantonio/slides/monte carlo short.pdf>) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 |
| [October9](<../Mastrantonio/classes/october 9.pdf>) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 |

Do not sum a year column in this lecture table: one source MCQ may appear in several rows. The disjoint year totals are in section 2. A zero means no mapped occurrence in these papers, not proof that the topic cannot be examined.

## 4. Probability quizzes: the slot pattern changes by period

### 4.1 The 2022–2023 pattern

Evidence: **11 complete forms across 8 session groups**. This includes the older attached D098 version B in February 2022. Parallel versions explain why 11 forms provide only eight session-level observations.

| Slot | Common main task | Study lectures | Forms matching | Sessions matching | Exceptions / limits |
| --- | --- | --- | --- | --- | --- |
| 1 | Events / conditioning | [M1 · p.7](<../Bibbona/empty slides/MMCS1.pdf>); [M3 · p.2](<../Bibbona/empty slides/MMCS3.pdf>) | 9/11 | 6/8 | Common event/independence/conditioning task. D043 Q1.1 is finite-urn sampling; D053 Q1.1 is geometric waiting time. |
| 2 | Counting / sampling | [M2 · p.2](<../Bibbona/empty slides/MMCS2.pdf>) | 10/11 | 7/8 | D043 Q1.2 instead asks for an intersection from a conditional probability. |
| 3 | Normal probability | [M10 · p.10](<../Bibbona/empty slides/MMCS10.pdf>); [M8 · p.14](<../Bibbona/empty slides/MMCS8.pdf>) | 8/11 | 6/8 | D043 Q1.3 is hypergeometric; both D070 versions Q1.3 ask about the CDF integral definition. |
| 4 | Expectation / variance / covariance | [M8 · p.4](<../Bibbona/empty slides/MMCS8.pdf>); [M9 · p.3](<../Bibbona/empty slides/MMCS9.pdf>) / [M10 · p.3](<../Bibbona/empty slides/MMCS10.pdf>) | 11/11 | 8/8 | No exception in this group. The distribution and exact variance/covariance operation change. |

The complete sequence **events → counting → normal probability → moments/variance** occurs in **7/11 forms across 5/8 session groups**: February 2022 (D048 and attached D098-B), September 2022 (D056), January 2023 (D063/D064), June 2023 (D073) and September 2023 (D078). This is reuse of an exam structure, not an assertion that all four questions are exact repeats.

A concrete example is [D073 Q1.1 · p.1](<quizes/2022-2023/03 Exam June 15/20230615 quiz sol and text.pdf>) (independent events), [D073 Q1.2 · p.1](<quizes/2022-2023/03 Exam June 15/20230615 quiz sol and text.pdf>) (security-code counting), [D073 Q1.3 · p.1](<quizes/2022-2023/03 Exam June 15/20230615 quiz sol and text.pdf>) (normal difference probability), and [D073 Q1.4 · p.1](<quizes/2022-2023/03 Exam June 15/20230615 quiz sol and text.pdf>) (variance of a transformed uniform variable). M8 is needed by more than one of those questions, so even this template does not allocate four exclusive lectures.

### 4.2 The four probability forms grouped under 2024

Evidence: D086, D092, D098-A and D104: **4 forms / 4 folder-based session units**. D086 has the old printed September 2023 header; treat the year grouping as qualified.

| Slot | Common main task | Study lectures | Forms matching | Sessions matching | Detail |
| --- | --- | --- | --- | --- | --- |
| 1 | Events / conditioning | [M1 · p.7](<../Bibbona/empty slides/MMCS1.pdf>); [M3 · p.2](<../Bibbona/empty slides/MMCS3.pdf>) | 4/4 | 4/4 | 4/4: disjoint events, event inclusion or conditional overlap. |
| 2 | Joint / marginal / conditional table | [M5 · p.3](<../Bibbona/empty slides/MMCS5.pdf>) | 4/4 | 4/4 | 4/4: read a joint PMF and recover a marginal/conditional quantity. |
| 3 | Expectation / variance / covariance | [M8 · p.14](<../Bibbona/empty slides/MMCS8.pdf>); [M10 · p.3](<../Bibbona/empty slides/MMCS10.pdf>) | 4/4 | 4/4 | 4/4: SD of a normal difference or SD/variance under a uniform law. |
| 4 | Normal probability | [M10 · p.10](<../Bibbona/empty slides/MMCS10.pdf>); [M8 · p.14](<../Bibbona/empty slides/MMCS8.pdf>) | 3/4 | 3/4 | 3/4: D104 Q1.4 instead asks for covariance of Poisson variables, using M8/M9. |

**This is a clear four-slot pattern within one annual archive group:** the first three slots match in all four forms, and the complete four-slot sequence matches in three. Compared with 2022–2023, the counting slot is replaced by joint distributions; normal probability usually moves from Question 3 to Question 4. Examples: [D092 Q1.2 · p.1](<quizes/2023-2024/02- February/Quiz - Fontana.pdf>) for the joint table, [D086 Q1.3 · p.1](<quizes/2023-2024/01 - January/Quiz Fontana -  Solution.pdf>) for a difference SD, and [D104 Q1.4 · p.1](<quizes/2023-2024/04 - september/Quiz Fontana.pdf>) for the fourth-slot exception.

### 4.3 The three probability forms from 2025–2026

| Year | Source | Question 1 | Question 2 | Question 3 | Question 4 |
| --- | --- | --- | --- | --- | --- |
| 2025 | [D120](<quizes/2025/probability/250121_quiz_B.pdf>) | Moments / variance / covariance | Convergence / LLN / CLT | Moments / variance / covariance | Joint table |
| 2025 | [D123](<quizes/2025/probability/250901_quiz.pdf>) | Moments / variance / covariance | Events / conditioning | Joint table | Convergence / LLN / CLT |
| 2026 | [D126](<quizes/2026/probability/260915_quiz.pdf>) | Normal probability | Joint table | Moments / variance / covariance | Convergence / LLN / CLT |

All three use **M5** (joint distributions) and **M11** (LLN/CLT), but neither has a permanent position. D120 tests a scaled lifetime sum in Q2; D123 tests the CLT in Q4; D126 tests an LLN limit in Q4. D126 Q2 is conditional probability from a table and Q3 is covariance from that same table: Q2 is direct M5 practice, while Q3 belongs to M8; reading a joint-table input does not make the covariance task an M5 question. D120 Q1 and Q3 likewise both need expectation/moment methods from M8.

This is a small sample of three forms. It supports including joint distributions and limits in preparation; it does not establish a future fixed slot or that counting has been permanently removed from the syllabus. The old 2020 form also differs: it puts counting in Question 1 and event algebra in Question 2.

## 5. Statistics quizzes: recurring topics, weaker ordering

There are **24 complete statistics-content forms across 21 session units**. The first/second D030 forms, January 2023 A/B and February 2023 A/B each collapse to one session for the table below. Their main task families agree at each position. The undated D108 copy remains a qualified separate storage-session unit.

| Slot | Most common main task | Session frequency | Form frequency | Other common main tasks (session counts) |
| --- | --- | --- | --- | --- |
| 1 | Convergence / LLN / CLT | 7/21 (33.3%) | 7/24 | Estimator properties: 2; Likelihood / MLE: 2; Confidence intervals / pivots: 2 |
| 2 | Likelihood / MLE | 5/21 (23.8%) | 6/24 | Estimator properties: 3; Testing / p-values: 3; Convergence / LLN / CLT: 2 |
| 3 | Confidence intervals / pivots | 8/21 (38.1%) | 10/24 | Estimator properties: 3; Fisher / Cramer–Rao: 2; Testing / p-values: 2 |
| 4 | Testing / p-values | 8/21 (38.1%) | 9/24 | Expectation / variance / covariance: 3; Confidence intervals / pivots: 2; Goodness of fit: 2 |

Even the most common family takes only **24–38%** of a statistics slot. There is no evidence for a universal sequence such as “one convergence question, one MLE question, one confidence interval and one test” in that order. D052 has testing in both Q3 and Q4; D116 includes regression and a multivariate-Gaussian question.

**If the undated D108 copy is excluded**, the statistics denominator becomes 20 session units / 23 forms. The leading slot counts become convergence Q1 **6/20**, MLE Q2 **5/20**, CI/pivot Q3 **8/20**, testing Q4 **8/20**. The conclusion about flexible ordering remains the same.

| Local pattern | Evidence | Lecture connection | Limit |
| --- | --- | --- | --- |
| Convergence in Question 1 in the 2024 group | D087, D093 and D099: 3/4 forms. [D105 Q1 · p.1](<quizes/2023-2024/04 - september/Quiz Mastrantonio.pdf>) instead asks about expectation of a scaled sample mean. | [M11 · p.10](<../Bibbona/empty slides/MMCS11.pdf>); [M8 · p.4](<../Bibbona/empty slides/MMCS8.pdf>) | A strong local tendency, not a rule across all years. |
| Test inversion in Question 2 | [D110 Q2 · p.1](<quizes/2024-2025/02 february/stat/quiz_2.pdf>) and [D112 Q2 · p.1](<quizes/2024-2025/03/Stat/Quiz.pdf>); also [D105 Q3 · p.1](<quizes/2023-2024/04 - september/Quiz Mastrantonio.pdf>) in Question 3 in September 2024. | [HT · p.61](<../Mastrantonio/slides/hypothesis testing.pdf>) | Three session groups use the same method; its slot changes. |
| MLE definition in Question 3 | [D110 Q3 · p.1](<quizes/2024-2025/02 february/stat/quiz_2.pdf>) and [D112 Q3 · p.1](<quizes/2024-2025/03/Stat/Quiz.pdf>) are exact repeat X07. | [PE · p.14](<../Mastrantonio/slides/Point Estimate.pdf>) | Two selected 2025 folders; not every statistics form has MLE. |
| Student-t interval critical value in Question 3 | [D114 Q3 · p.1](<quizes/2024-2025/04/new_quiz.pdf>) (n=16, 95%) and [D118 Q3 · p.1](<quizes/2025-2026/statistics/January/new_quiz v2.pdf>) (n=25, 99%); reused structure V18. | [SS · p.11](<../Mastrantonio/slides/Sample statistics.pdf>); [HT · p.56](<../Mastrantonio/slides/hypothesis testing.pdf>) | A later [D116 Q1 · p.1](<quizes/2025-2026/statistics/FEb/new_quiz.pdf>) asks for the Studentized sampling law in Question 1. |
| Two inference questions can use the same lecture | [D052 Q3 · p.1](<quizes/2022/20220617/part 2 ver A.pdf>) compares significance levels; [D052 Q4 · p.1](<quizes/2022/20220617/part 2 ver A.pdf>) asks for a one-sided t-test. | [HT · p.9](<../Mastrantonio/slides/hypothesis testing.pdf>); [HT · p.52](<../Mastrantonio/slides/hypothesis testing.pdf>) | Direct counterexample to one question per lecture. |

## 6. Main tasks across all 192 MCQs

This table assigns each MCQ one main task so its totals are disjoint, unlike lecture connections. It is an analysis grouping rather than a replacement for the original T/E/S topic codes. For example, D069 Q2 combines endpoint MLE and consistency but is grouped under MLE; D126 Q3 uses a joint table but its requested covariance places it under moment methods. Such choices affect category counts, not source counts or lecture links.

| Main task family | MCQs | Probability content | Statistics content | Session units | Represented years |
| --- | --- | --- | --- | --- | --- |
| Expectation / variance / covariance | 31 | 26 | 5 | 21 | 2020, 2021, 2022, 2023, 2024, 2025, 2026 |
| Events / conditioning | 21 | 21 | 0 | 16 | 2020, 2021, 2022, 2023, 2024, 2025 |
| Counting / sampling | 19 | 19 | 0 | 14 | 2020, 2021, 2022, 2023 |
| Confidence intervals / pivots | 16 | 0 | 16 | 14 | 2020, 2021, 2022, 2023, 2024, 2025, 2026 |
| Testing / p-values | 16 | 0 | 16 | 13 | 2021, 2022, 2023, 2024, 2025, 2026 |
| Normal probability | 15 | 15 | 0 | 13 | 2020, 2021, 2022, 2023, 2024, 2026 |
| Convergence / LLN / CLT | 15 | 3 | 12 | 12 | 2021, 2022, 2023, 2024, 2025, 2026 |
| Estimator properties | 12 | 0 | 12 | 9 | 2021, 2022, 2023, 2024, 2025, 2026 |
| Likelihood / MLE | 11 | 0 | 11 | 9 | 2020, 2021, 2022, 2023, 2024, 2025 |
| Joint / marginal / conditional table | 8 | 8 | 0 | 8 | 2021, 2024, 2025, 2026 |
| Fisher / Cramer–Rao | 4 | 0 | 4 | 3 | 2020, 2022, 2023 |
| Goodness of fit | 4 | 0 | 4 | 3 | 2021, 2023 |
| Normal sampling law | 4 | 0 | 4 | 4 | 2024, 2025, 2026 |
| Bayesian inference | 3 | 0 | 3 | 3 | 2022, 2023 |
| Method of moments | 3 | 0 | 3 | 2 | 2023, 2024 |
| Discrete family | 2 | 2 | 0 | 2 | 2020, 2022 |
| Multivariate Gaussian | 2 | 0 | 2 | 2 | 2020, 2026 |
| Raw-moment bound | 2 | 0 | 2 | 1 | 2021 |
| CDF / density definition | 2 | 2 | 0 | 1 | 2023 |
| Monte Carlo integration | 1 | 0 | 1 | 1 | 2025 |
| Regression | 1 | 0 | 1 | 1 | 2026 |
| **Total occurrences** | **192** | **96** | **96** | Not additive | 2020–2026 |

The most frequent single main-task family is expectation/variance/covariance (**31/192**), followed by events/conditioning (**21/192**) and counting/sampling (**19/192**). None accounts for a majority of all MCQs. M8’s larger connection count (82) includes its use inside normal probabilities, inference and limit questions.

## 7. Study pages suggested by the observed patterns

This is a priority order based on the supplied archive, not a forecast of the next exam. Learn the method as well as the slot: the same topic demonstrably moves to another question number.

| Preparation area | Physical lecture pages | Why it matters |
| --- | --- | --- |
| Probability: expectation, variance and covariance | [M8 pp.4–12,14–22,24–37](<../Bibbona/empty slides/MMCS8.pdf>) | Highest overall connection count; universal fourth-slot family in the 2022–2023 group and third-slot family in the 2024 group. |
| Probability: family formulas and normal standardization | [M9 pp.3–24](<../Bibbona/empty slides/MMCS9.pdf>); [M10 pp.3–21](<../Bibbona/empty slides/MMCS10.pdf>) | Discrete-family moments, uniform/exponential formulas and normal probability support several question types. |
| Probability: events and independence | [M1 pp.7–9,12–15](<../Bibbona/empty slides/MMCS1.pdf>); [M3 pp.2–21](<../Bibbona/empty slides/MMCS3.pdf>) | Frequent early slot in the older papers and all four 2024-group first questions. |
| Probability: joint tables | [M5 pp.3–14](<../Bibbona/empty slides/MMCS5.pdf>) | All four 2024-group Q2s; present in each of the three 2025–2026 probability forms. |
| Probability: convergence, LLN and CLT | [M11 pp.10–30,31–37](<../Bibbona/empty slides/MMCS11.pdf>) | Recent probability questions as well as statistics convergence and consistency. |
| Probability: counting and sampling | [M2 pp.2–11](<../Bibbona/empty slides/MMCS2.pdf>); [M9 p.24](<../Bibbona/empty slides/MMCS9.pdf>) | Strong historical Q2 pattern through 2023; finite sampling and hypergeometric questions. |
| Statistics: estimation | [PE pp.5–13,14–31,32–40,41–52](<../Mastrantonio/slides/Point Estimate.pdf>) | Method of moments, MLE, bias/MSE, Fisher information and Cramér–Rao. |
| Statistics: tests and intervals | [HT pp.9–31,42–43,52–67](<../Mastrantonio/slides/hypothesis testing.pdf>); [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf>) | Testing, p-values, interval inversion, Student-t and variance pivots; recurrent Q3/Q4 families. |
| Statistics: distribution theory | [D pp.3–4,5–26,27–35](<../Mastrantonio/slides/Distributions.pdf>); [M11 pp.10–37](<../Bibbona/empty slides/MMCS11.pdf>) | Normal sampling, Gaussian transforms, chi-square/t/F, convergence and limits. |
| Statistics: occasional Monte Carlo | [MC pp.6–7,13–15](<../Mastrantonio/slides/monte carlo short.pdf>); [October9 pp.4,6–7](<../Mastrantonio/classes/october 9.pdf>) | [D110 Q4 · p.1](<quizes/2024-2025/02 february/stat/quiz_2.pdf>) is one observed integration question, not a recurring annual slot. |

**Keep the lecture gaps in view:** the existing quiz guide individually lists **10 missing/partial-lecture MCQs**: Bayesian inference (3), regression (1), GOF testing (4), and raw-second-moment bounds (2). All have identifiable topics. Bayes event rules in M3 do not replace Bayesian prior/posterior theory; chi-square variance intervals do not replace a full GOF lecture. See [the quiz guide’s lecture-gap section](<Quiz_Topics_and_Repeated_Questions.md#5-unmatched-mcqs-and-current-lecture-gaps>); supporting exercise references and the exact missing/partial distinctions are retained there. These questions remain in all counts above.

## 8. Dates, duplicates and strength of the conclusions

| Source / issue | Treatment and consequence |
| --- | --- |
| [D043](<quizes/2022/20220131/20220131 quiz sol version a.pdf>) | January date originally printed 26 January is handwritten-corrected to 31 January 2022, consistent with the folder. |
| [D064](<quizes/2022-2023/01 Exam January 24th/Prob - quiz B.pdf>) | January 2023 folder versus 17 June 2022 printed header. Retain the folder bucket, flag uncertainty; it does not supply independent evidence of a newly administered 2023 repeat. |
| [D070](<quizes/2022-2023/02 Exam February 10/20230210_A_B quiz probability.pdf>) | Folder says 10 February 2023; both printed versions say 6 February. Count one February folder session; do not claim a verified day. |
| [D086](<quizes/2023-2024/01 - January/Quiz Fontana -  Solution.pdf>) | January 2023–2024 folder versus 4 September 2023 header. Distinct question content, but its actual sitting date is unresolved. The 2024-group template depends on archive placement. |
| [D098](<quizes/2023-2024/03 - June/Quiz - Fontana.pdf>) | Version A p.1 is dated 28 June 2024; version B p.3 is dated 21 February 2022. B belongs to the old 2022 group; pp.2/4 are blank. It is not a new June 2024 occurrence. |
| [D087](<quizes/2023-2024/01 - January/Quiz Mastrantonio -  Solution.pdf>) / [D108](<quizes/2024-2025/01 January/quiz.pdf>) | Same complete four-question paper: exact groups X01–X04. No printed dates; two storage years do not establish two independent administrations. |
| [D120](<quizes/2025/probability/250121_quiz_B.pdf>) | Filename implies 21 January 2025; no full date printed. Body tests probability but header says Part 2–B / Mastrantonio. Classified by content and normalized to the January archive unit, without asserting joint administration. |
| [D126](<quizes/2026/probability/260915_quiz.pdf>) | Filename implies 15 September 2026; no full date printed. Keep that represented year, not a verified exam day. |
| [D030](<quizes/2021/20210223/sol Exam SMDS 2  - part II.pdf>) | Two printed forms alternate each number 1–4. a/b mean first and second forms reconstructed from the file, not source-printed version labels. |
| [D073](<quizes/2022-2023/03 Exam June 15/20230615 quiz sol and text.pdf>) | Solved and unsolved copies on pp.1/2 counted as four MCQs once. |
| [D046](<quizes/2022/20220131/Sol. Part 2 version A.pdf>) / [D054](<quizes/2022/20220617/sol part 2 ver A.pdf>) / [D057](<quizes/2022/20220912/solutions part 2.pdf>) | Solution/answer companions add no MCQ stems. They support D045/D052/D058 respectively. |
| Archive completeness | No conclusion assumes all sittings or all versions were supplied. Annual totals and observed fractions describe only this collection. |
| Repeat versus topic pattern | A repeated topic or four-slot layout is not an exact repeated question. Exact/reused-structure evidence remains in the quiz guide’s X/V groups. |

## 9. Evidence: every complete form and its four positions

Each cell links the original PDF and names its main task, descriptive question title, mapped decks and physical PDF page. There are **43 rows × 4 MCQs = 172 position-verified occurrences**. Full wording and answer alternatives remain in the PDFs; the existing lecture index contains readable stem restatements. Source variants such as A/B are retained rather than counted as extra sittings.

### Probability-content forms

| Year / archive session | Form | Position 1 | Position 2 | Position 3 | Position 4 |
| --- | --- | --- | --- | --- | --- |
| **2020**; 2020-02-03 | [D001](<quizes/2020/20200203/01 Quiz part I.pdf>) (main) | [D001 Q1.1 · p.1](<quizes/2020/20200203/01 Quiz part I.pdf>): **Counting / sampling** — Assign four exercises to ten different students. (M2; p.1) | [D001 Q1.2 · p.1](<quizes/2020/20200203/01 Quiz part I.pdf>): **Events / conditioning** — Union of mutually exclusive events. (M1, M3; p.1) | [D001 Q1.3 · p.1](<quizes/2020/20200203/01 Quiz part I.pdf>): **Moments / variance / covariance** — Variance after an affine transformation. (M8; p.1) | [D001 Q1.4 · p.1](<quizes/2020/20200203/01 Quiz part I.pdf>): **Normal probability** — Tail of a linear combination of two standard normals. (M8, M10, D; p.1) |
| **2022**; 2022-01-31 | [D043](<quizes/2022/20220131/20220131 quiz sol version a.pdf>) (main) | [D043 Q1.1 · p.1](<quizes/2022/20220131/20220131 quiz sol version a.pdf>): **Counting / sampling** — Both independently selected pens are red. (M2, M3; p.1) | [D043 Q1.2 · p.1](<quizes/2022/20220131/20220131 quiz sol version a.pdf>): **Events / conditioning** — Intersection from a conditional probability. (M3; p.1) | [D043 Q1.3 · p.1](<quizes/2022/20220131/20220131 quiz sol version a.pdf>): **Counting / sampling** — Identify the false hypergeometric statement. (M9; p.1) | [D043 Q1.4 · p.1](<quizes/2022/20220131/20220131 quiz sol version a.pdf>): **Moments / variance / covariance** — Variance of an affine Poisson transformation. (M8, M9; p.1) |
| **2022**; 2022-02-21 | [D048](<quizes/2022/20220221/20220221 quiz version A solutions.pdf>) (main) | [D048 Q1.1 · p.1](<quizes/2022/20220221/20220221 quiz version A solutions.pdf>): **Events / conditioning** — Different faces on one die are disjoint. (M1, M3; p.1) | [D048 Q1.2 · p.1](<quizes/2022/20220221/20220221 quiz version A solutions.pdf>): **Counting / sampling** — Assign seven cats to seven people. (M2; p.1) | [D048 Q1.3 · p.1](<quizes/2022/20220221/20220221 quiz version A solutions.pdf>): **Normal probability** — Absolute difference of iid normal variables. (M8, M10, D; p.1) | [D048 Q1.4 · p.1](<quizes/2022/20220221/20220221 quiz version A solutions.pdf>): **Moments / variance / covariance** — Poisson correlation converted to covariance. (M8, M9; p.1) |
| **2022**; 2022-02-21 | [D098](<quizes/2023-2024/03 - June/Quiz - Fontana.pdf>) (B) | [D098 QB1.1 · p.3](<quizes/2023-2024/03 - June/Quiz - Fontana.pdf>): **Events / conditioning** — Disjoint faces five and three on one die. (M1, M3; p.3) | [D098 QB1.2 · p.3](<quizes/2023-2024/03 - June/Quiz - Fontana.pdf>): **Counting / sampling** — Assign nine dogs to nine people. (M2; p.3) | [D098 QB1.3 · p.3](<quizes/2023-2024/03 - June/Quiz - Fontana.pdf>): **Normal probability** — Absolute difference of iid normals below two sigma. (M8, M10, D; p.3) | [D098 QB1.4 · p.3](<quizes/2023-2024/03 - June/Quiz - Fontana.pdf>): **Moments / variance / covariance** — Exponential correlation converted to covariance. (M8, M10; p.3) |
| **2022**; 2022-06-17 | [D053](<quizes/2022/20220617/sol part 1 - quiz A ex A.pdf>) (main) | [D053 Q1.1 · p.1](<quizes/2022/20220617/sol part 1 - quiz A ex A.pdf>): **Discrete family** — First occurrence of face one on the second roll. (M9; p.1) | [D053 Q1.2 · p.1](<quizes/2022/20220617/sol part 1 - quiz A ex A.pdf>): **Counting / sampling** — Assign three different diets to seven cats. (M2; p.1) | [D053 Q1.3 · p.1](<quizes/2022/20220617/sol part 1 - quiz A ex A.pdf>): **Normal probability** — Centered absolute deviation of a normal sum. (M8, M10, D; p.1) | [D053 Q1.4 · p.1](<quizes/2022/20220617/sol part 1 - quiz A ex A.pdf>): **Moments / variance / covariance** — Variance of two correlated Poisson counts. (M8, M9; p.1) |
| **2022**; 2022-09-12 | [D056](<quizes/2022/20220912/solutions part 1.pdf>) (main) | [D056 Q1.1 · p.1](<quizes/2022/20220912/solutions part 1.pdf>): **Events / conditioning** — False independence statement for one die. (M1, M3; p.1) | [D056 Q1.2 · p.1](<quizes/2022/20220912/solutions part 1.pdf>): **Counting / sampling** — Four-position vectors with category restrictions. (M2; p.1) | [D056 Q1.3 · p.1](<quizes/2022/20220912/solutions part 1.pdf>): **Normal probability** — Centered absolute deviation of a normal sum. (M8, M10, D; p.1) | [D056 Q1.4 · p.1](<quizes/2022/20220912/solutions part 1.pdf>): **Moments / variance / covariance** — Variance of a correlated exponential sum. (M8, M10; p.1) |
| **2023**; 2022-2023/01 Exam January 24th | [D063](<quizes/2022-2023/01 Exam January 24th/Prob - quiz A.pdf>) (main) | [D063 Q1.1 · p.1](<quizes/2022-2023/01 Exam January 24th/Prob - quiz A.pdf>): **Events / conditioning** — Independent events from two die rolls. (M1, M3; p.1) | [D063 Q1.2 · p.1](<quizes/2022-2023/01 Exam January 24th/Prob - quiz A.pdf>): **Counting / sampling** — Choose two cats and four giraffes. (M2; p.1) | [D063 Q1.3 · p.1](<quizes/2022-2023/01 Exam January 24th/Prob - quiz A.pdf>): **Normal probability** — Centered absolute deviation of a normal difference. (M8, M10, D; p.1) | [D063 Q1.4 · p.1](<quizes/2022-2023/01 Exam January 24th/Prob - quiz A.pdf>): **Moments / variance / covariance** — Variance of two Bernoulli variables' linear combination. (M8, M9; p.1) |
| **2023**; 2022-2023/01 Exam January 24th | [D064](<quizes/2022-2023/01 Exam January 24th/Prob - quiz B.pdf>) (main) | [D064 Q1.1 · p.1](<quizes/2022-2023/01 Exam January 24th/Prob - quiz B.pdf>): **Events / conditioning** — Independent outcomes of red and green dice. (M1, M3; p.1) | [D064 Q1.2 · p.1](<quizes/2022-2023/01 Exam January 24th/Prob - quiz B.pdf>): **Counting / sampling** — Choose two circles and four squares. (M2; p.1) | [D064 Q1.3 · p.1](<quizes/2022-2023/01 Exam January 24th/Prob - quiz B.pdf>): **Normal probability** — Centered normal-difference threshold changed to ten. (M8, M10, D; p.1) | [D064 Q1.4 · p.1](<quizes/2022-2023/01 Exam January 24th/Prob - quiz B.pdf>): **Moments / variance / covariance** — Bernoulli linear-combination variance with mean 0.4. (M8, M9; p.1) |
| **2023**; 2022-2023/02 Exam February 10 | [D070](<quizes/2022-2023/02 Exam February 10/20230210_A_B quiz probability.pdf>) (A) | [D070 QA1.1 · p.1](<quizes/2022-2023/02 Exam February 10/20230210_A_B quiz probability.pdf>): **Events / conditioning** — Die face and total sum seven. (M2, M3; p.1) | [D070 QA1.2 · p.1](<quizes/2022-2023/02 Exam February 10/20230210_A_B quiz probability.pdf>): **Counting / sampling** — Committee of three men and two women. (M2; p.1) | [D070 QA1.3 · p.1](<quizes/2022-2023/02 Exam February 10/20230210_A_B quiz probability.pdf>): **CDF / density definition** — CDF as integral of a continuous density. (M4; p.1) | [D070 QA1.4 · p.1](<quizes/2022-2023/02 Exam February 10/20230210_A_B quiz probability.pdf>): **Moments / variance / covariance** — Variance of independent binomial combination. (M8, M9; p.1) |
| **2023**; 2022-2023/02 Exam February 10 | [D070](<quizes/2022-2023/02 Exam February 10/20230210_A_B quiz probability.pdf>) (B) | [D070 QB1.1 · p.2](<quizes/2022-2023/02 Exam February 10/20230210_A_B quiz probability.pdf>): **Events / conditioning** — Colored-die face and total seven. (M2, M3; p.2) | [D070 QB1.2 · p.2](<quizes/2022-2023/02 Exam February 10/20230210_A_B quiz probability.pdf>): **Counting / sampling** — Committee with swapped category sizes. (M2; p.2) | [D070 QB1.3 · p.2](<quizes/2022-2023/02 Exam February 10/20230210_A_B quiz probability.pdf>): **CDF / density definition** — CDF density-integral definition, second version. (M4; p.2) | [D070 QB1.4 · p.2](<quizes/2022-2023/02 Exam February 10/20230210_A_B quiz probability.pdf>): **Moments / variance / covariance** — Binomial linear-combination variance with p values swapped. (M8, M9; p.2) |
| **2023**; 2022-2023/03 Exam June 15 | [D073](<quizes/2022-2023/03 Exam June 15/20230615 quiz sol and text.pdf>) (main) | [D073 Q1.1 · p.1](<quizes/2022-2023/03 Exam June 15/20230615 quiz sol and text.pdf>): **Events / conditioning** — True statement for independent events. (M3; p.1–2) | [D073 Q1.2 · p.1](<quizes/2022-2023/03 Exam June 15/20230615 quiz sol and text.pdf>): **Counting / sampling** — Security code allowing repeated letters/digits. (M2; p.1–2) | [D073 Q1.3 · p.1](<quizes/2022-2023/03 Exam June 15/20230615 quiz sol and text.pdf>): **Normal probability** — Absolute difference of normals with SDs three and four. (M8, M10, D; p.1–2) | [D073 Q1.4 · p.1](<quizes/2022-2023/03 Exam June 15/20230615 quiz sol and text.pdf>): **Moments / variance / covariance** — Affine variance of a uniform on (2.3,14.3). (M8, M10; p.1–2) |
| **2023**; 2022-2023/04 Exam September 04 | [D078](<quizes/2022-2023/04 Exam September 04/20230904 quiz solution .pdf>) (main) | [D078 Q1.1 · p.1](<quizes/2022-2023/04 Exam September 04/20230904 quiz solution .pdf>): **Events / conditioning** — Definition of disjoint events. (M1, M3; p.1) | [D078 Q1.2 · p.1](<quizes/2022-2023/04 Exam September 04/20230904 quiz solution .pdf>): **Counting / sampling** — Security code forbidding repetition. (M2; p.1) | [D078 Q1.3 · p.1](<quizes/2022-2023/04 Exam September 04/20230904 quiz solution .pdf>): **Normal probability** — Normal absolute difference with variances 144 and 25. (M8, M10, D; p.1) | [D078 Q1.4 · p.1](<quizes/2022-2023/04 Exam September 04/20230904 quiz solution .pdf>): **Moments / variance / covariance** — Affine variance of a uniform on (1.7,13.7). (M8, M10; p.1) |
| **2024**; 2023-2024/01 - January | [D086](<quizes/2023-2024/01 - January/Quiz Fontana -  Solution.pdf>) (main) | [D086 Q1.1 · p.1](<quizes/2023-2024/01 - January/Quiz Fontana -  Solution.pdf>): **Events / conditioning** — Disjoint events with changed distractors. (M1, M3; p.1) | [D086 Q1.2 · p.1](<quizes/2023-2024/01 - January/Quiz Fontana -  Solution.pdf>): **Joint table** — Conditional distribution from a 2×2 table. (M5; p.1) | [D086 Q1.3 · p.1](<quizes/2023-2024/01 - January/Quiz Fontana -  Solution.pdf>): **Moments / variance / covariance** — SD of a difference of independent normals. (M8; p.1) | [D086 Q1.4 · p.1](<quizes/2023-2024/01 - January/Quiz Fontana -  Solution.pdf>): **Normal probability** — Normal upper tail above thirteen. (M10, D; p.1) |
| **2024**; 2023-2024/02- February | [D092](<quizes/2023-2024/02- February/Quiz - Fontana.pdf>) (main) | [D092 Q1.1 · p.1](<quizes/2023-2024/02- February/Quiz - Fontana.pdf>): **Events / conditioning** — Nested-event union. (M1; p.1) | [D092 Q1.2 · p.1](<quizes/2023-2024/02- February/Quiz - Fontana.pdf>): **Joint table** — Marginal distribution from the familiar joint table. (M5; p.1) | [D092 Q1.3 · p.1](<quizes/2023-2024/02- February/Quiz - Fontana.pdf>): **Moments / variance / covariance** — SD of X1−2X2. (M8; p.1) | [D092 Q1.4 · p.1](<quizes/2023-2024/02- February/Quiz - Fontana.pdf>): **Normal probability** — Normal lower tail with SD nine. (M10, D; p.1) |
| **2024**; 2023-2024/03 - June | [D098](<quizes/2023-2024/03 - June/Quiz - Fontana.pdf>) (A) | [D098 QA1.1 · p.1](<quizes/2023-2024/03 - June/Quiz - Fontana.pdf>): **Events / conditioning** — Event union from conditional overlap. (M1, M3; p.1) | [D098 QA1.2 · p.1](<quizes/2023-2024/03 - June/Quiz - Fontana.pdf>): **Joint table** — Conditional Y given X=10, changed answer options. (M5; p.1) | [D098 QA1.3 · p.1](<quizes/2023-2024/03 - June/Quiz - Fontana.pdf>): **Moments / variance / covariance** — SD of 3U1−4U2. (M8, M10; p.1) | [D098 QA1.4 · p.1](<quizes/2023-2024/03 - June/Quiz - Fontana.pdf>): **Normal probability** — Normal lower tail below twelve. (M10, D; p.1) |
| **2024**; 2023-2024/04 - september | [D104](<quizes/2023-2024/04 - september/Quiz Fontana.pdf>) (main) | [D104 Q1.1 · p.1](<quizes/2023-2024/04 - september/Quiz Fontana.pdf>): **Events / conditioning** — A valid probability bound for disjoint events. (M1, M3; p.1) | [D104 Q1.2 · p.1](<quizes/2023-2024/04 - september/Quiz Fontana.pdf>): **Joint table** — Read one joint-table entry. (M5; p.1) | [D104 Q1.3 · p.1](<quizes/2023-2024/04 - september/Quiz Fontana.pdf>): **Moments / variance / covariance** — Uniform-combination SD with intervals of length thirty-six. (M8, M10; p.1) | [D104 Q1.4 · p.1](<quizes/2023-2024/04 - september/Quiz Fontana.pdf>): **Moments / variance / covariance** — Poisson correlation-to-covariance question repeated. (M8, M9; p.1) |
| **2025**; 2025-09-01 | [D123](<quizes/2025/probability/250901_quiz.pdf>) (main) | [D123 Q1 · p.1](<quizes/2025/probability/250901_quiz.pdf>): **Moments / variance / covariance** — Product expectation from covariance and geometric means. (M8, M9; p.1) | [D123 Q2 · p.1](<quizes/2025/probability/250901_quiz.pdf>): **Events / conditioning** — Conditional survival for a uniform duration. (M3, M10; p.1) | [D123 Q3 · p.1](<quizes/2025/probability/250901_quiz.pdf>): **Joint table** — Truth statements for changed joint-table probabilities. (M5, M8; p.1) | [D123 Q4 · p.1](<quizes/2025/probability/250901_quiz.pdf>): **Convergence / LLN / CLT** — CLT for centered server-job durations. (M8, M11; p.1) |
| **2025**; 2024-2025/01 January | [D120](<quizes/2025/probability/250121_quiz_B.pdf>) (main) | [D120 Q1 · p.1](<quizes/2025/probability/250121_quiz_B.pdf>): **Moments / variance / covariance** — Expected monthly count of rare daily network failures. (M8, M9; p.1) | [D120 Q2 · p.1](<quizes/2025/probability/250121_quiz_B.pdf>): **Convergence / LLN / CLT** — Exponential lifetime sum divided by n squared. (M8, M10, M11; p.1) | [D120 Q3 · p.1](<quizes/2025/probability/250121_quiz_B.pdf>): **Moments / variance / covariance** — Second moment of X+2Y for independent exponentials. (M8, M10; p.1) | [D120 Q4 · p.1](<quizes/2025/probability/250121_quiz_B.pdf>): **Joint table** — Truth statements about a two-by-two joint distribution. (M5, M8; p.1) |
| **2026**; 2026-09-15 | [D126](<quizes/2026/probability/260915_quiz.pdf>) (main) | [D126 Q1 · p.1](<quizes/2026/probability/260915_quiz.pdf>): **Normal probability** — Normal probability under a cubic transformation. (M6, M10, D; p.1) | [D126 Q2 · p.1](<quizes/2026/probability/260915_quiz.pdf>): **Joint table** — Conditional probability in a sparse three-by-three table. (M5; p.1) | [D126 Q3 · p.1](<quizes/2026/probability/260915_quiz.pdf>): **Moments / variance / covariance** — Covariance in the same sparse joint table. (M8; p.1) | [D126 Q4 · p.1](<quizes/2026/probability/260915_quiz.pdf>): **Convergence / LLN / CLT** — LLN for a Bernoulli sum divided by n minus two. (M8, M9, M11; p.1) |

### Statistics-content forms

| Year / archive session | Form | Position 1 | Position 2 | Position 3 | Position 4 |
| --- | --- | --- | --- | --- | --- |
| **2020**; 2020-07-01 | [D014](<quizes/2020/20200701/smds010720_questionario.pdf>) (main) | [D014 Q1 · p.1](<quizes/2020/20200701/smds010720_questionario.pdf>): **Multivariate Gaussian** — Joint law of sum/difference of independent standard normals. (M8, M10, D; p.1) | [D014 Q2 · p.1](<quizes/2020/20200701/smds010720_questionario.pdf>): **Likelihood / MLE** — Estimate a temperature-screening exceedance probability. (M9, PE; p.1) | [D014 Q3 · p.2](<quizes/2020/20200701/smds010720_questionario.pdf>): **Fisher / Cramér–Rao** — What a Cramér–Rao bound depends on. (PE, HT; p.2) | [D014 Q4 · p.2](<quizes/2020/20200701/smds010720_questionario.pdf>): **CI / pivot** — Approximate confidence interval for mean temperature. (M8, M10, D, SS, HT; p.2) |
| **2021**; 2021-02-23 | [D030](<quizes/2021/20210223/sol Exam SMDS 2  - part II.pdf>) (a) | [D030 Q1a · p.1](<quizes/2021/20210223/sol Exam SMDS 2  - part II.pdf>): **Raw-moment bound** — Second-moment tail bound for an exponential sum. (M8, M10; p.1) | [D030 Q2a · p.1](<quizes/2021/20210223/sol Exam SMDS 2  - part II.pdf>): **Estimator properties** — Compare two weighted mean estimators. (M8, PE; p.1) | [D030 Q3a · p.2](<quizes/2021/20210223/sol Exam SMDS 2  - part II.pdf>): **CI / pivot** — Normal-mean interval with unknown variance. (M8, M10, D, SS, HT; p.2) | [D030 Q4a · p.2](<quizes/2021/20210223/sol Exam SMDS 2  - part II.pdf>): **Testing / p-values** — Type II error for a normal-mean threshold test. (M8, M10, D, HT; p.2) |
| **2021**; 2021-02-23 | [D030](<quizes/2021/20210223/sol Exam SMDS 2  - part II.pdf>) (b) | [D030 Q1b · p.1](<quizes/2021/20210223/sol Exam SMDS 2  - part II.pdf>): **Raw-moment bound** — Second-moment tail bound for a Poisson sum. (M8, M9; p.1) | [D030 Q2b · p.1](<quizes/2021/20210223/sol Exam SMDS 2  - part II.pdf>): **Estimator properties** — Compare another pair of weighted mean estimators. (M8, PE; p.1) | [D030 Q3b · p.2](<quizes/2021/20210223/sol Exam SMDS 2  - part II.pdf>): **CI / pivot** — Normal-mean interval with changed sample size/variance. (M8, M10, D, SS, HT; p.2) | [D030 Q4b · p.2](<quizes/2021/20210223/sol Exam SMDS 2  - part II.pdf>): **Testing / p-values** — Type II error with changed normal sampling variance. (M8, M10, D, HT; p.2) |
| **2021**; 2021-09-15 | [D040](<quizes/2021/20210915/part2 - quizzes and exercises - sols.pdf>) (main) | [D040 Q1 · p.1](<quizes/2021/20210915/part2 - quizzes and exercises - sols.pdf>): **Convergence / LLN / CLT** — Consequences of convergence in distribution. (M11; p.1) | [D040 Q2 · p.1](<quizes/2021/20210915/part2 - quizzes and exercises - sols.pdf>): **Likelihood / MLE** — Exponential likelihood from two observations. (M10, PE; p.1) | [D040 Q3 · p.1](<quizes/2021/20210915/part2 - quizzes and exercises - sols.pdf>): **CI / pivot** — Confidence interval for normal variance. (D, SS, HT; p.1) | [D040 Q4 · p.1](<quizes/2021/20210915/part2 - quizzes and exercises - sols.pdf>): **Goodness of fit** — Kolmogorov–Smirnov goodness-of-fit rule. (S13 partial-theory gap; p.1) |
| **2022**; 2022-01-31 | [D045](<quizes/2022/20220131/20220131part 2.pdf>) (main) | [D045 Q1 · p.1](<quizes/2022/20220131/20220131part 2.pdf>): **Convergence / LLN / CLT** — Definition of convergence in distribution. (M11; p.1) | [D045 Q2 · p.1](<quizes/2022/20220131/20220131part 2.pdf>): **Convergence / LLN / CLT** — LLN for a Poisson sample sum. (M9, M11; p.1) | [D045 Q3 · p.1](<quizes/2022/20220131/20220131part 2.pdf>): **CI / pivot** — Confidence interval for variance from six normal observations. (M8, D, SS, HT; p.1) | [D045 Q4 · p.1](<quizes/2022/20220131/20220131part 2.pdf>): **Testing / p-values** — Enlarge a rejection region. (M1, HT; p.1) |
| **2022**; 2022-02-21 | [D050](<quizes/2022/20220221/exam21_02_22versionA.pdf>) (main) | [D050 Q1 · p.1](<quizes/2022/20220221/exam21_02_22versionA.pdf>): **Estimator properties** — Properties of a Poisson sample mean. (M9, M11, PE; p.1) | [D050 Q2 · p.1](<quizes/2022/20220221/exam21_02_22versionA.pdf>): **Estimator properties** — MSE of two linear mean estimators. (M8, PE; p.1) | [D050 Q3 · p.1](<quizes/2022/20220221/exam21_02_22versionA.pdf>): **Bayesian inference** — Identify a false Bayesian-inference assertion. (lecture gap; p.1) | [D050 Q4 · p.1](<quizes/2022/20220221/exam21_02_22versionA.pdf>): **CI / pivot** — Confidence interval for a Bernoulli proportion. (M8, M9, HT; p.1) |
| **2022**; 2022-06-17 | [D052](<quizes/2022/20220617/part 2 ver A.pdf>) (main) | [D052 Q1 · p.1](<quizes/2022/20220617/part 2 ver A.pdf>): **Likelihood / MLE** — Likelihood for a two-class discrete distribution. (PE; p.1) | [D052 Q2 · p.1](<quizes/2022/20220617/part 2 ver A.pdf>): **Fisher / Cramér–Rao** — Cramér–Rao theorem assumptions. (PE, HT; p.1) | [D052 Q3 · p.1](<quizes/2022/20220617/part 2 ver A.pdf>): **Testing / p-values** — Reject at 2% versus 5% significance. (HT; p.1) | [D052 Q4 · p.1](<quizes/2022/20220617/part 2 ver A.pdf>): **Testing / p-values** — Left-tailed t test for an unknown-variance normal mean. (M10, D, SS, HT; p.1) |
| **2022**; 2022-09-12 | [D058](<quizes/2022/20220912/text exam part 2.pdf>) (main) | [D058 Q1 · p.1](<quizes/2022/20220912/text exam part 2.pdf>): **Convergence / LLN / CLT** — CLT normalization for exponential sums. (M8, M10, M11; p.1) | [D058 Q2 · p.1](<quizes/2022/20220912/text exam part 2.pdf>): **Likelihood / MLE** — Exponential likelihood from three observations. (M10, PE; p.1) | [D058 Q3 · p.1](<quizes/2022/20220912/text exam part 2.pdf>): **CI / pivot** — When Student t is used for a mean interval. (SS, HT; p.1) | [D058 Q4 · p.1](<quizes/2022/20220912/text exam part 2.pdf>): **Testing / p-values** — Definition of a type I error. (HT; p.1) |
| **2023**; 2022-2023/01 Exam January 24th | [D065](<quizes/2022-2023/01 Exam January 24th/Statistics - version A.pdf>) (main) | [D065 Q1 · p.1](<quizes/2022-2023/01 Exam January 24th/Statistics - version A.pdf>): **Likelihood / MLE** — Exponential log-likelihood, sample sum thirty. (M10, PE; p.1) | [D065 Q2 · p.1](<quizes/2022-2023/01 Exam January 24th/Statistics - version A.pdf>): **Estimator properties** — Efficiency and consistency of weighted means. (M8, M11, PE; p.1) | [D065 Q3 · p.1](<quizes/2022-2023/01 Exam January 24th/Statistics - version A.pdf>): **Fisher / Cramér–Rao** — Bernoulli Cramér–Rao bound stated for MSE. (M9, PE, HT; p.1) | [D065 Q4 · p.1](<quizes/2022-2023/01 Exam January 24th/Statistics - version A.pdf>): **Goodness of fit** — Chi-square goodness-of-fit decision from p=0.07. (HT; p.1) |
| **2023**; 2022-2023/01 Exam January 24th | [D066](<quizes/2022-2023/01 Exam January 24th/Statistics - version B.pdf>) (main) | [D066 Q1 · p.1](<quizes/2022-2023/01 Exam January 24th/Statistics - version B.pdf>): **Likelihood / MLE** — Exponential log-likelihood, sample sum twenty. (M10, PE; p.1) | [D066 Q2 · p.1](<quizes/2022-2023/01 Exam January 24th/Statistics - version B.pdf>): **Estimator properties** — Bias and consistency of changed weighted estimators. (M8, M11, PE; p.1) | [D066 Q3 · p.1](<quizes/2022-2023/01 Exam January 24th/Statistics - version B.pdf>): **Fisher / Cramér–Rao** — Bernoulli Cramér–Rao bound stated for variance. (M9, PE, HT; p.1) | [D066 Q4 · p.1](<quizes/2022-2023/01 Exam January 24th/Statistics - version B.pdf>): **Goodness of fit** — Chi-square goodness-of-fit decision from p=0.03. (HT; p.1) |
| **2023**; 2022-2023/02 Exam February 10 | [D069](<quizes/2022-2023/02 Exam February 10/20230210_A quiz and ex statistics.pdf>) (main) | [D069 Q1 · p.1](<quizes/2022-2023/02 Exam February 10/20230210_A quiz and ex statistics.pdf>): **Method of moments** — Moment estimator for a two-point ±1 distribution. (M8, PE; p.1) | [D069 Q2 · p.1](<quizes/2022-2023/02 Exam February 10/20230210_A quiz and ex statistics.pdf>): **Likelihood / MLE** — Uniform upper-endpoint MLE and consistency. (M7, M10, M11, SS, PE; p.1) | [D069 Q3 · p.1](<quizes/2022-2023/02 Exam February 10/20230210_A quiz and ex statistics.pdf>): **CI / pivot** — Known-variance normal mean interval for cans. (M8, M10, D, SS, HT; p.1) | [D069 Q4 · p.1](<quizes/2022-2023/02 Exam February 10/20230210_A quiz and ex statistics.pdf>): **Convergence / LLN / CLT** — Two independent sequences with a common distributional limit. (M11; p.1) |
| **2023**; 2022-2023/02 Exam February 10 | [D072](<quizes/2022-2023/02 Exam February 10/20230210_B quiz and ex statistics.pdf>) (main) | [D072 Q1 · p.1](<quizes/2022-2023/02 Exam February 10/20230210_B quiz and ex statistics.pdf>): **Method of moments** — Moment estimator with the two-point masses swapped. (M8, PE; p.1) | [D072 Q2 · p.1](<quizes/2022-2023/02 Exam February 10/20230210_B quiz and ex statistics.pdf>): **Likelihood / MLE** — Uniform upper-endpoint MLE and bias. (M7, M10, SS, PE; p.1) | [D072 Q3 · p.1](<quizes/2022-2023/02 Exam February 10/20230210_B quiz and ex statistics.pdf>): **CI / pivot** — Known-variance can-fill interval centered at 52.5. (M8, M10, D, SS, HT; p.1) | [D072 Q4 · p.1](<quizes/2022-2023/02 Exam February 10/20230210_B quiz and ex statistics.pdf>): **Convergence / LLN / CLT** — Common distributional-limit sequence question, reordered choices. (M11; p.1) |
| **2023**; 2022-2023/03 Exam June 15 | [D075](<quizes/2022-2023/03 Exam June 15/Exam SMDS 3A-2023 final.pdf>) (main) | [D075 Q1 · p.1](<quizes/2022-2023/03 Exam June 15/Exam SMDS 3A-2023 final.pdf>): **CI / pivot** — Which normal-mean confidence interval is narrowest?. (M8, M10, D, SS, HT; p.1) | [D075 Q2 · p.1](<quizes/2022-2023/03 Exam June 15/Exam SMDS 3A-2023 final.pdf>): **Convergence / LLN / CLT** — Definition of a consistent estimator. (M11; p.1) | [D075 Q3 · p.1](<quizes/2022-2023/03 Exam June 15/Exam SMDS 3A-2023 final.pdf>): **Goodness of fit** — What a chi-square test can test. (lecture gap; p.1) | [D075 Q4 · p.1](<quizes/2022-2023/03 Exam June 15/Exam SMDS 3A-2023 final.pdf>): **Bayesian inference** — Conjugate prior for Bernoulli inference. (M9; p.1) |
| **2023**; 2022-2023/04 Exam September 04 | [D081](<quizes/2022-2023/04 Exam September 04/Exam SMDS SS quiz - solutions.pdf>) (main) | [D081 Q1 · p.1](<quizes/2022-2023/04 Exam September 04/Exam SMDS SS quiz - solutions.pdf>): **Bayesian inference** — Beta posterior after ten coin tosses. (M9; p.1) | [D081 Q2 · p.1](<quizes/2022-2023/04 Exam September 04/Exam SMDS SS quiz - solutions.pdf>): **Testing / p-values** — Type II error for a normal-mean acceptance region. (M8, M10, D, HT; p.1) | [D081 Q3 · p.1](<quizes/2022-2023/04 Exam September 04/Exam SMDS SS quiz - solutions.pdf>): **Testing / p-values** — Significance-level implications after not rejecting. (HT; p.1) | [D081 Q4 · p.1](<quizes/2022-2023/04 Exam September 04/Exam SMDS SS quiz - solutions.pdf>): **Convergence / LLN / CLT** — Consistency as convergence in probability. (M11; p.1) |
| **2024**; 2023-2024/01 - January | [D087](<quizes/2023-2024/01 - January/Quiz Mastrantonio -  Solution.pdf>) (main) | [D087 Q1 · p.1](<quizes/2023-2024/01 - January/Quiz Mastrantonio -  Solution.pdf>): **Convergence / LLN / CLT** — Probability convergence implies distribution convergence. (M11; p.1) | [D087 Q2 · p.1](<quizes/2023-2024/01 - January/Quiz Mastrantonio -  Solution.pdf>): **Testing / p-values** — Two-sided normal-test p-value. (M10, D, HT; p.1) | [D087 Q3 · p.1](<quizes/2023-2024/01 - January/Quiz Mastrantonio -  Solution.pdf>): **Estimator properties** — Definition of mean squared error. (PE; p.1) | [D087 Q4 · p.1](<quizes/2023-2024/01 - January/Quiz Mastrantonio -  Solution.pdf>): **Moments / variance / covariance** — Affine variance for X/3+5. (M6, M8, M10; p.1) |
| **2024**; 2023-2024/02- February | [D093](<quizes/2023-2024/02- February/Quiz - Mastrantonio.pdf>) (main) | [D093 Q1 · p.1](<quizes/2023-2024/02- February/Quiz - Mastrantonio.pdf>): **Convergence / LLN / CLT** — Mean approaches c and variance approaches zero. (M8, M11; p.1) | [D093 Q2 · p.1](<quizes/2023-2024/02- February/Quiz - Mastrantonio.pdf>): **Likelihood / MLE** — MLE is an argmax, not the maximum likelihood value. (PE; p.1) | [D093 Q3 · p.1](<quizes/2023-2024/02- February/Quiz - Mastrantonio.pdf>): **Normal sampling law** — Distribution of a normal sample mean with mean 2η. (M8, M10, D; p.1) | [D093 Q4 · p.1](<quizes/2023-2024/02- February/Quiz - Mastrantonio.pdf>): **Testing / p-values** — Likelihood-ratio expression for a simple hypothesis pair. (PE, HT; p.1) |
| **2024**; 2023-2024/03 - June | [D099](<quizes/2023-2024/03 - June/Quiz Mastrantonio.pdf>) (main) | [D099 Q1 · p.1](<quizes/2023-2024/03 - June/Quiz Mastrantonio.pdf>): **Convergence / LLN / CLT** — Mean approaches c and variance approaches zero. (M8, M11; p.1) | [D099 Q2 · p.1](<quizes/2023-2024/03 - June/Quiz Mastrantonio.pdf>): **Moments / variance / covariance** — Variance after multiplying a normal variable by three. (M8; p.1) | [D099 Q3 · p.1](<quizes/2023-2024/03 - June/Quiz Mastrantonio.pdf>): **Estimator properties** — Definition of an unbiased estimator. (M8, PE; p.1) | [D099 Q4 · p.1](<quizes/2023-2024/03 - June/Quiz Mastrantonio.pdf>): **Testing / p-values** — Two-sided normal-test p-value, repeated. (M10, D, HT; p.1) |
| **2024**; 2023-2024/04 - september | [D105](<quizes/2023-2024/04 - september/Quiz Mastrantonio.pdf>) (main) | [D105 Q1 · p.1](<quizes/2023-2024/04 - september/Quiz Mastrantonio.pdf>): **Moments / variance / covariance** — Expected scaled sample mean under mean 2μ. (M8; p.1) | [D105 Q2 · p.1](<quizes/2023-2024/04 - september/Quiz Mastrantonio.pdf>): **Method of moments** — Moment estimator of a Bernoulli probability. (M8, M9, PE; p.1) | [D105 Q3 · p.1](<quizes/2023-2024/04 - september/Quiz Mastrantonio.pdf>): **CI / pivot** — Invert a ratio-based acceptance interval. (HT; p.1) | [D105 Q4 · p.1](<quizes/2023-2024/04 - september/Quiz Mastrantonio.pdf>): **Moments / variance / covariance** — X/3+5 affine-variance question repeated. (M6, M8, M10; p.1) |
| **2025**; 2024-2025/01 January | [D108](<quizes/2024-2025/01 January/quiz.pdf>) (main) | [D108 Q1 · p.1](<quizes/2024-2025/01 January/quiz.pdf>): **Convergence / LLN / CLT** — Probability convergence implies distribution convergence. (M11; p.1) | [D108 Q2 · p.1](<quizes/2024-2025/01 January/quiz.pdf>): **Testing / p-values** — Two-sided normal-test p-value repeated. (M10, D, HT; p.1) | [D108 Q3 · p.1](<quizes/2024-2025/01 January/quiz.pdf>): **Estimator properties** — MSE definition repeated. (PE; p.1) | [D108 Q4 · p.1](<quizes/2024-2025/01 January/quiz.pdf>): **Moments / variance / covariance** — X/3+5 affine-variance question repeated. (M6, M8, M10; p.1) |
| **2025**; 2024-2025/02 february | [D110](<quizes/2024-2025/02 february/stat/quiz_2.pdf>) (main) | [D110 Q1 · p.1](<quizes/2024-2025/02 february/stat/quiz_2.pdf>): **Testing / p-values** — Two-sided p-value with changed distractors. (M10, D, HT; p.1) | [D110 Q2 · p.1](<quizes/2024-2025/02 february/stat/quiz_2.pdf>): **CI / pivot** — Invert a product-based acceptance interval. (HT; p.1) | [D110 Q3 · p.1](<quizes/2024-2025/02 february/stat/quiz_2.pdf>): **Likelihood / MLE** — Generic maximum likelihood estimator. (PE; p.1) | [D110 Q4 · p.1](<quizes/2024-2025/02 february/stat/quiz_2.pdf>): **Monte Carlo integration** — Approximate an expectation integral by samples. (M8, M11, MC, October9; p.1) |
| **2025**; 2024-2025/03 | [D112](<quizes/2024-2025/03/Stat/Quiz.pdf>) (main) | [D112 Q1 · p.1](<quizes/2024-2025/03/Stat/Quiz.pdf>): **Normal sampling law** — Normal sample-mean distribution repeated. (M8, M10, D; p.1) | [D112 Q2 · p.1](<quizes/2024-2025/03/Stat/Quiz.pdf>): **CI / pivot** — Product acceptance interval with endpoints two and three. (HT; p.1) | [D112 Q3 · p.1](<quizes/2024-2025/03/Stat/Quiz.pdf>): **Likelihood / MLE** — MLE argmax question repeated. (PE; p.1) | [D112 Q4 · p.1](<quizes/2024-2025/03/Stat/Quiz.pdf>): **Estimator properties** — Unbiased-estimator definition repeated. (M8, PE; p.1) |
| **2025**; 2024-2025/04 | [D114](<quizes/2024-2025/04/new_quiz.pdf>) (main) | [D114 Q1 · p.1](<quizes/2024-2025/04/new_quiz.pdf>): **Testing / p-values** — Right-sided normal-test p-value. (M10, D, HT; p.1) | [D114 Q2 · p.1](<quizes/2024-2025/04/new_quiz.pdf>): **Normal sampling law** — Normal sample mean with population mean 3β. (M8, M10, D; p.1) | [D114 Q3 · p.1](<quizes/2024-2025/04/new_quiz.pdf>): **CI / pivot** — Student-t critical value for n=16, 95% mean interval. (SS, HT; p.1) | [D114 Q4 · p.1](<quizes/2024-2025/04/new_quiz.pdf>): **Estimator properties** — Bias of a sample mean for a uniform upper endpoint. (M8, M10, PE; p.1) |
| **2026**; 2025-2026/statistics/FEb | [D116](<quizes/2025-2026/statistics/FEb/new_quiz.pdf>) (main) | [D116 Q1 · p.1](<quizes/2025-2026/statistics/FEb/new_quiz.pdf>): **CI / pivot** — Sampling law of a Studentized normal sample mean. (SS, HT; p.1) | [D116 Q2 · p.1](<quizes/2025-2026/statistics/FEb/new_quiz.pdf>): **Regression** — Simple-regression slope estimator. (PE; p.1) | [D116 Q3 · p.1](<quizes/2025-2026/statistics/FEb/new_quiz.pdf>): **Multivariate Gaussian** — Affine transform of a multivariate normal. (M8, D; p.1) | [D116 Q4 · p.1](<quizes/2025-2026/statistics/FEb/new_quiz.pdf>): **Testing / p-values** — Type I error definition repeated in new wording. (HT; p.1) |
| **2026**; 2025-2026/statistics/January | [D118](<quizes/2025-2026/statistics/January/new_quiz v2.pdf>) (main) | [D118 Q1 · p.1](<quizes/2025-2026/statistics/January/new_quiz v2.pdf>): **Estimator properties** — Bias of an exponential sample mean estimating 1/λ. (M8, M10, PE; p.1) | [D118 Q2 · p.1](<quizes/2025-2026/statistics/January/new_quiz v2.pdf>): **Normal sampling law** — Normal sample mean with population mean 2β. (M8, M10, D; p.1) | [D118 Q3 · p.1](<quizes/2025-2026/statistics/January/new_quiz v2.pdf>): **CI / pivot** — Student-t critical value for n=25, 99% mean interval. (SS, HT; p.1) | [D118 Q4 · p.1](<quizes/2025-2026/statistics/January/new_quiz v2.pdf>): **Testing / p-values** — Left-sided normal-test p-value. (M10, D, HT; p.1) |

## 10. The 20 questions excluded only from slot analysis

These still contribute to all year counts, lecture totals and main-task totals. Sixteen separate exports each print Question 1; filenames do not prove their original slot. D032 contains four one-question screenshots, each labelled Domanda 1: the guide’s Q1–Q4 are page-order identifiers, not verified positions in one examination.

| Year | Session | Source item | Question name | Main task | Lectures |
| --- | --- | --- | --- | --- | --- |
| 2020 | 2020-07-01 | [D007 Q1 · p.1](<quizes/2020/20200701/portale quiz 01 01.pdf>); p.1 | At least two Labradors in a three-dog sample | Counting / sampling | M2, M9 |
| 2020 | 2020-07-01 | [D008 Q1 · p.1](<quizes/2020/20200701/portale quiz 01 02.pdf>); p.1 | Identify the false binomial statement | Discrete family | M8, M9 |
| 2020 | 2020-07-01 | [D009 Q1 · p.1](<quizes/2020/20200701/portale quiz 01 03.pdf>); p.1 | Alice wins a sequential coin-drawing game | Counting / sampling | M1, M2, M3 |
| 2020 | 2020-07-01 | [D010 Q1 · p.1](<quizes/2020/20200701/portale quiz 01 04.pdf>); p.1 | Variance of an independent exponential difference | Expectation / variance / covariance | M8, M10 |
| 2020 | 2020-09-16 | [D016 Q1 · p.1](<quizes/2020/20200916/portale Anteprima domanda_ quiz 01 01.pdf>); p.1 | Variance of an independent binomial difference | Expectation / variance / covariance | M8, M9 |
| 2020 | 2020-09-16 | [D017 Q1 · p.1](<quizes/2020/20200916/portale Anteprima domanda_ quiz 01 02.pdf>); p.1 | Four gold coins from two urns | Counting / sampling | M2, M3, M9 |
| 2020 | 2020-09-16 | [D018 Q1 · p.1](<quizes/2020/20200916/portale Anteprima domanda_ quiz 01 03.pdf>); p.1 | Union of independent events | Events / conditioning | M1, M3 |
| 2020 | 2020-09-16 | [D019 Q1 · p.1](<quizes/2020/20200916/portale Anteprima domanda_ quiz 01 04.pdf>); p.1 | At least two Labradors with replacement | Events / conditioning | M3, M9 |
| 2021 | 2021-02-23 | [D025 Q1 · p.1](<quizes/2021/20210223/quiz01.pdf>); p.1 | Union of independent events with unequal probabilities | Events / conditioning | M1, M3 |
| 2021 | 2021-02-23 | [D026 Q1 · p.1](<quizes/2021/20210223/quiz02.pdf>); p.1 | One white draw and one black draw from separate urns | Counting / sampling | M2, M3 |
| 2021 | 2021-02-23 | [D027 Q1 · p.1](<quizes/2021/20210223/quiz03.pdf>); p.1 | Tail of an independent normal sum | Normal probability | M8, M10, D |
| 2021 | 2021-02-23 | [D028 Q1 · p.1](<quizes/2021/20210223/quiz04.pdf>); p.1 | Variance of twice a uniform difference | Expectation / variance / covariance | M8, M10 |
| 2021 | 2021-06-30 | [D032 Q1 · p.1](<quizes/2021/20210630/20210630 sol quiz1234.pdf>); p.1 | Two chocolates have different types | Counting / sampling | M1, M2, M3 |
| 2021 | 2021-06-30 | [D032 Q2 · p.2](<quizes/2021/20210630/20210630 sol quiz1234.pdf>); p.2 | Variance of twice one binomial minus another | Expectation / variance / covariance | M8, M9 |
| 2021 | 2021-06-30 | [D032 Q3 · p.3](<quizes/2021/20210630/20210630 sol quiz1234.pdf>); p.3 | Joint density of independent uniforms | Joint / marginal / conditional table | M5, M10 |
| 2021 | 2021-06-30 | [D032 Q4 · p.4](<quizes/2021/20210630/20210630 sol quiz1234.pdf>); p.4 | Normal tail after an affine transformation | Normal probability | M6, M10, D |
| 2021 | 2021-09-15 | [D034 Q1 · p.1](<quizes/2021/20210915/Anteprima domanda_ Q11 sols.pdf>); p.1 | Variance of two independent uniforms on different intervals | Expectation / variance / covariance | M8, M10 |
| 2021 | 2021-09-15 | [D035 Q1 · p.1](<quizes/2021/20210915/Anteprima domanda_ Q12 sols.pdf>); p.1 | Condition on an independent event | Events / conditioning | M3 |
| 2021 | 2021-09-15 | [D036 Q1 · p.1](<quizes/2021/20210915/Anteprima domanda_ Q13 sols.pdf>); p.1 | Recover a conditional probability on a complement | Events / conditioning | M3 |
| 2021 | 2021-09-15 | [D037 Q1 · p.1](<quizes/2021/20210915/Anteprima domanda_ Q14 sols.pdf>); p.1 | Two selected dogs have different breeds | Counting / sampling | M1, M2 |

## 11. Sources and verification

This analysis uses [Quiz Topics and Repeated Questions](<Quiz_Topics_and_Repeated_Questions.md>), [Lectures → MCQs and Written Exercises](<Lecture_Exam_Topics_and_Year_Frequency.md>), and [the expanded slides/exercises topic map](<Stats_Slides_and_Exercises_Topic_Map.md>). It preserves their document IDs and lecture meanings. **D087** means exam document 087; **D** alone means the Distributions lecture deck; **M1–M11** are Bibbona MMCS decks; **PE/HT/SS/MC** name Mastrantonio decks. **X** means an exact-repeat group and **V** a reused-structure group in the quiz guide.

Checks performed for this report: recovered all **192** question records from the existing question catalogue; reconciled them to the expanded guide’s year/session assignments and **398 overlapping lecture connections**; confirmed **43 complete four-slot forms + 20 unpositioned items**; checked that same-session versions agree in their main family at each position before deduplicating slot counts; reconciled all **60 PDFs / 57 question-bearing files / 3 companions**; checked linked file existence and physical PDF page bounds. Pattern-sensitive readable sources were re-extracted to check headers, numbering and the newer probability structures. Prior scan/formula reviews are inherited from the detailed guides; this report does not claim a new visual review of every scanned page.

Original source PDFs are unchanged. Related guide mappings and frequency tables now include the corrections described above. No PDF export is part of this Markdown-only pattern report.

