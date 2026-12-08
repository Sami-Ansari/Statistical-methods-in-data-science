# Statistics: complete slide topics and exercise-to-concept map

Updated 5 December 2026 after the slide cleanup and addition of Bibbona and Mastrantonio material. This is a detailed study index, not a worked-solutions document.

## How to use this guide

Look up a topic in section 1, use section 2 for **every physical page of every lecture deck**, and find exercise names/methods in sections 4–5. Sections 3 and 6 locate annotations and worked solutions. Every source PDF is accounted for in section 9. **All page numbers are physical PDF pages starting at 1**, including covers, presentation builds and blank pages; they may differ from printed counters.

**Coverage: 55 PDFs / 722 pages**, including **16 lecture decks / 441 pages** indexed individually. The core exercise catalogue has **353 labelled exercise/quiz entries**: 169 retained entries, 88 class-collection items, 43 additional inference items, 20 bias/MSE/CR items, 26 hypothesis-testing items and seven continuous-variable proofs. Counts are catalogue entries, not a claim that all mathematical questions are distinct; solutions, annotated counterparts and embedded lecture tasks are cross-referenced separately. Six class notebooks and one small R script are inventoried too.

**What changed:** continuous families, convergence/LLN/CLT, multivariate Gaussian laws, sampling distributions, the delta method, estimation, Fisher information, tests, confidence intervals, two-sample inference and Monte Carlo are now supported by lectures. The old missing-lecture labels E02–E04 and E06–E08 have therefore changed status; they are retained as crosswalk codes, not assertions that these topics remain missing.

Scope includes all four newly requested folders recursively and the three retained support PDFs in `Slides`, so useful existing exercise/solution links are preserved. The removed older decks are not counted as current material. The separate `quizes` past-exam directory is not added to this exercise catalogue. Earlier quiz-analysis reports used the smaller former material set; their coverage labels need reassessment against this expanded guide.

### Source abbreviations

| Code | Current source | Pages |
| --- | --- | --- |
| M1 | [Bibbona/empty slides/MMCS1.pdf](<../Bibbona/empty slides/MMCS1.pdf>) | 16 |
| M2 | [Bibbona/empty slides/MMCS2.pdf](<../Bibbona/empty slides/MMCS2.pdf>) | 12 |
| M3 | [Bibbona/empty slides/MMCS3.pdf](<../Bibbona/empty slides/MMCS3.pdf>) | 22 |
| M4 | [Bibbona/empty slides/MMCS4.pdf](<../Bibbona/empty slides/MMCS4.pdf>) | 17 |
| M5 | [Bibbona/empty slides/MMCS5.pdf](<../Bibbona/empty slides/MMCS5.pdf>) | 15 |
| M6 | [Bibbona/empty slides/MMCS6.pdf](<../Bibbona/empty slides/MMCS6.pdf>) | 11 |
| M7 | [Bibbona/empty slides/MMCS7.pdf](<../Bibbona/empty slides/MMCS7.pdf>) | 5 |
| M8 | [Bibbona/empty slides/MMCS8.pdf](<../Bibbona/empty slides/MMCS8.pdf>) | 42 |
| M9 | [Bibbona/empty slides/MMCS9.pdf](<../Bibbona/empty slides/MMCS9.pdf>) | 25 |
| M10 | [Bibbona/empty slides/MMCS10.pdf](<../Bibbona/empty slides/MMCS10.pdf>) | 29 |
| M11 | [Bibbona/empty slides/MMCS11.pdf](<../Bibbona/empty slides/MMCS11.pdf>) | 38 |
| D | [Mastrantonio/slides/Distributions.pdf](<../Mastrantonio/slides/Distributions.pdf>) | 36 |
| SS | [Mastrantonio/slides/Sample statistics.pdf](<../Mastrantonio/slides/Sample statistics.pdf>) | 19 |
| PE | [Mastrantonio/slides/Point Estimate.pdf](<../Mastrantonio/slides/Point Estimate.pdf>) | 53 |
| HT | [Mastrantonio/slides/hypothesis testing.pdf](<../Mastrantonio/slides/hypothesis testing.pdf>) | 68 |
| MC | [Mastrantonio/slides/monte carlo short.pdf](<../Mastrantonio/slides/monte carlo short.pdf>) | 33 |
| October9 | [Mastrantonio/classes/october 9.pdf](<../Mastrantonio/classes/october 9.pdf>) | 7 |

`Set1`, `Set2`, `Set3` refer to the clean `Exercises` sheets; `Set4` is the retained plain `Slides/Set4.pdf`. “Class” means Mastrantonio/exercises/exercises 1/Class exercises.pdf. “P/I/H” identify the point-estimation / interval-estimation / hypothesis-testing sections whose numbering restarts in the second collection. Exercise names are descriptive navigation labels; source numbers are unchanged.

## 1. Complete topic index

| ID | Topic | Lecture pages | What the topic covers |
| --- | --- | --- | --- |
| T01 | Sample spaces, events, algebras, σ-algebras | [M1 pp.5–11,14](<../Bibbona/empty slides/MMCS1.pdf#page=5>); Algebra supplement pp.1–3 | Define outcomes/events; use set operations; distinguish finite and countable closure. |
| T02 | Probability axioms, complements, unions, inclusion–exclusion | [M1 pp.12–15](<../Bibbona/empty slides/MMCS1.pdf#page=12>) | Use additivity and complements; avoid double counting. Three-event inclusion–exclusion is developed in Set1 examples. |
| T03 | Equal-likelihood counting, permutations, combinations | [M2 pp.2–11](<../Bibbona/empty slides/MMCS2.pdf#page=2>) | Choose an ordered/unordered sample space; decide whether repetition is allowed; count favorable outcomes. |
| T04 | Joint event probability, conditioning, chain rule | [M3 pp.2–6,21](<../Bibbona/empty slides/MMCS3.pdf#page=2>) | Restrict to the conditioning event; multiply sequential conditional probabilities. |
| T05 | Total probability and Bayes | [M3 pp.7–14,18,20](<../Bibbona/empty slides/MMCS3.pdf#page=7>) | Partition by a hidden source; calculate a mixture; infer a source from an observed result. |
| T06 | Independent events and repeated trials | [M3 pp.15–16,19,21](<../Bibbona/empty slides/MMCS3.pdf#page=15>) | Separate independence from disjointness; check mutual independence; multiply trial probabilities only under the stated assumptions. |
| T07 | Random variables, PMFs, PDFs, CDFs, support, survival | [M4 pp.2–8,10–13,16](<../Bibbona/empty slides/MMCS4.pdf#page=2>) | Normalize distributions; sum/integrate over events; distinguish point masses from continuous density. |
| T08 | Joint, marginal, conditional laws; independent random variables | [M5 pp.3–14](<../Bibbona/empty slides/MMCS5.pdf#page=3>) | Read joint tables; sum out variables; condition by dividing by a marginal; check factorization. |
| T09 | Transformations of random variables | [M6 pp.2,4–10](<../Bibbona/empty slides/MMCS6.pdf#page=2>) | Map support; use preimages/CDFs; handle increasing, decreasing, and multiple-branch transformations. |
| T10 | Minima, maxima, order statistics | [M7 pp.2–4](<../Bibbona/empty slides/MMCS7.pdf#page=2>) | Use products of CDFs for maxima and survival functions for minima; understand order-statistic densities. |
| T11 | Expectation, functions, raw moments, linearity | [M8 pp.3–12,24](<../Bibbona/empty slides/MMCS8.pdf#page=3>) | Compute expectations and moments; use linearity without requiring independence. |
| T12 | Variance, standard deviation, Chebyshev | [M8 pp.13–22,25–26](<../Bibbona/empty slides/MMCS8.pdf#page=13>) | Use the second-moment identity; scale variance correctly; bound deviations; include covariance when needed. |
| T13 | Covariance, correlation and dependence | [M8 pp.26–37](<../Bibbona/empty slides/MMCS8.pdf#page=26>) | Expand covariance; distinguish uncorrelatedness from independence; calculate dependence from joint laws. |
| T14 | Moment generating functions | [M8 pp.38–39](<../Bibbona/empty slides/MMCS8.pdf#page=38>); [M9 pp.4,13–14,17–18,21–23](<../Bibbona/empty slides/MMCS9.pdf#page=4>) | Extract raw moments by derivatives; identify distributions; multiply MGFs for independent sums. |
| T15 | Bernoulli and binomial distributions | [M9 pp.3–14](<../Bibbona/empty slides/MMCS9.pdf#page=3>) | Recognize iid success trials; count successes; use PMF/tails/mean/variance; add same-p binomials. |
| T16 | Geometric waiting time | [M9 pp.5,15–18](<../Bibbona/empty slides/MMCS9.pdf#page=5>) | Model the trial number of the first success; use support starting at 1; compute waiting probabilities and mean. |
| T17 | Poisson counts | [M9 pp.20–23](<../Bibbona/empty slides/MMCS9.pdf#page=20>) | Model unbounded nonnegative counts; use PMF/tails; rescale time exposure; add independent counts. |
| T18 | Hypergeometric sampling | [M9 p.24](<../Bibbona/empty slides/MMCS9.pdf#page=24>); [M2 p.7](<../Bibbona/empty slides/MMCS2.pdf#page=7>) | Count successes in a fixed sample without replacement; distinguish this from independent binomial trials. |
| T19 | Continuous uniform distribution | [M10 pp.3–9](<../Bibbona/empty slides/MMCS10.pdf#page=3>) | PDF/CDF, interval probabilities, affine changes, moments, variance and MGF. |
| T20 | Normal distribution and standardization | [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>); [D pp.3–4](<../Mastrantonio/slides/Distributions.pdf#page=3>) | Use Phi/quantiles, symmetry, normal linear combinations and mean/variance scaling. |
| T21 | Exponential distribution and memorylessness | [M10 pp.18–21](<../Bibbona/empty slides/MMCS10.pdf#page=18>) | Use a rate versus a mean parameter consistently; residual lifetimes, moments and MGF. |
| T22 | Gamma and beta families | [M10 pp.25–28](<../Bibbona/empty slides/MMCS10.pdf#page=25>) | Recognize shape/rate and shape/shape parameters; moments, special cases and exponential sums. |
| T23 | Quantiles and R distribution functions | [M11 pp.2–9](<../Bibbona/empty slides/MMCS11.pdf#page=2>); [MC pp.3–4,19,21–24](<../Mastrantonio/slides/monte carlo short.pdf#page=3>) | Generalized inverse CDF; d/p/q/r prefixes; seed and inverse-transform simulation. |
| T24 | Convergence modes and transformations | [M11 pp.10–30](<../Bibbona/empty slides/MMCS11.pdf#page=10>) | CDF convergence, probability convergence, constant limits, continuous mapping, Slutsky and MGF criteria. |
| T25 | Law of large numbers and central limit theorem | [M11 pp.31–37](<../Bibbona/empty slides/MMCS11.pdf#page=31>); [MC pp.7,27–28](<../Mastrantonio/slides/monte carlo short.pdf#page=7>) | Distinguish sample means and sums; center and scale correctly; state independence, identical-distribution and moment assumptions. |
| T26 | Multivariate Gaussian distributions | [D pp.5–26](<../Mastrantonio/slides/Distributions.pdf#page=5>) | Mean/covariance matrices; affine laws; positive semidefiniteness; singularity; Gaussian independence and conditioning. |
| T27 | Chi-square, Student t, noncentral t and F | [M10 pp.22–24](<../Bibbona/empty slides/MMCS10.pdf#page=22>); [D pp.27–35](<../Mastrantonio/slides/Distributions.pdf#page=27>) | Degrees of freedom, ratio constructions, moments and tail quantiles. |
| T28 | Samples, statistics, empirical CDFs and sample quantiles | [SS pp.2–10](<../Mastrantonio/slides/Sample statistics.pdf#page=2>); [MC pp.16–19](<../Mastrantonio/slides/monte carlo short.pdf#page=16>) | Separate a statistic from its realized value and population law; construct ECDF and empirical quantiles. |
| T29 | Sampling distributions and order statistics | [SS pp.11–17](<../Mastrantonio/slides/Sample statistics.pdf#page=11>) | Normal mean/variance independence, chi-square/t pivots, independent two-sample differences and F ratios; minimum/maximum laws. |
| T30 | Delta method | [SS p.18](<../Mastrantonio/slides/Sample statistics.pdf#page=18>) | Transform an asymptotically normal statistic using a nonzero derivative. |
| T31 | Method of moments | [PE pp.5–13](<../Mastrantonio/slides/Point Estimate.pdf#page=5>) | Match empirical moments to population moments; solve for one/multiple parameters; check parameter-space constraints. |
| T32 | Likelihood, log-likelihood and maximum likelihood | [PE pp.14–31](<../Mastrantonio/slides/Point Estimate.pdf#page=14>) | Fix data and vary parameters; compare likelihoods, maximize with boundary/support checks, use invariance and numerical optimization. |
| T33 | Bias, unbiasedness and consistency | [PE pp.32–37](<../Mastrantonio/slides/Point Estimate.pdf#page=32>); [M11 pp.22–25,28](<../Bibbona/empty slides/MMCS11.pdf#page=22>) | Compute expected estimator minus target; correct bias; use convergence criteria for consistency. Consistency appears through convergence applications rather than a dedicated PE chapter. |
| T34 | MSE and comparing estimators | [PE pp.38–40](<../Mastrantonio/slides/Point Estimate.pdf#page=38>) | Use variance plus squared bias; compare biased and unbiased estimators; optimize weighted estimators. |
| T35 | Fisher information, Cramer–Rao and efficiency | [PE pp.41–52](<../Mastrantonio/slides/Point Estimate.pdf#page=41>); [HT p.3](<../Mastrantonio/slides/hypothesis testing.pdf#page=3>) | Score/second-derivative information, regularity, information matrices, transformed targets and efficient estimators. |
| T36 | Hypotheses, errors, size/level, power and sample size | [HT pp.9–31,47–48](<../Mastrantonio/slides/hypothesis testing.pdf#page=9>) | Choose a null/alternative, derive a rejection rule, compute both errors and calibrate sample size for power. |
| T37 | Likelihood-ratio tests and optimality | [HT pp.32–51](<../Mastrantonio/slides/hypothesis testing.pdf#page=32>) | Use null/full-space likelihood suprema; derive normal and Poisson tests; distinguish UMP claims and their assumptions. |
| T38 | p-values and significance | [HT pp.52–55](<../Mastrantonio/slides/hypothesis testing.pdf#page=52>) | Select the correct tail(s); compare p with alpha; understand validity under the null. |
| T39 | Confidence intervals, coverage and test inversion | [HT pp.56–64](<../Mastrantonio/slides/hypothesis testing.pdf#page=56>); [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [MC pp.29–30](<../Mastrantonio/slides/monte carlo short.pdf#page=29>) | Invert a pivot/test; normal mean and variance intervals; distinguish coverage from a probability distribution on a fixed parameter. |
| T40 | Inference for two samples | [SS pp.13–14](<../Mastrantonio/slides/Sample statistics.pdf#page=13>); [HT pp.65–67](<../Mastrantonio/slides/hypothesis testing.pdf#page=65>) | Known-variance Z, equal-variance pooled t, and variance-ratio F; check pairing versus independence. |
| T41 | Monte Carlo estimation and numerical integration | [MC pp.3–33](<../Mastrantonio/slides/monte carlo short.pdf#page=3>); [October9 pp.1–7](<../Mastrantonio/classes/october 9.pdf#page=1>) | Estimate expectations/probabilities, MC standard errors, ECDFs/quantiles; inverse-transform simulation; verify coverage, level and power by simulation. |

### Earlier E-code crosswalk: revised coverage

| Code | Concept | Current coverage status | Evidence |
| --- | --- | --- | --- |
| E01 | Extended combinatorics | Still an application/extension | M2 foundations; Set1 6,13,46–50 and selected solutions develop repeated objects, circular conventions, multinomial allocation and stars-and-bars. |
| E02 | Uniform models | Now taught in lectures | T19; [M10 pp.3–9](<../Bibbona/empty slides/MMCS10.pdf#page=3>). |
| E03 | Normal models and quantiles | Now taught in lectures | T20/T23; [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>); [M11 pp.2–5](<../Bibbona/empty slides/MMCS11.pdf#page=2>); [D pp.3–4](<../Mastrantonio/slides/Distributions.pdf#page=3>). |
| E04 | Exponential models/memorylessness | Now taught in lectures | T21; [M10 pp.18–21](<../Bibbona/empty slides/MMCS10.pdf#page=18>). |
| E05 | Mixtures/conditional and total expectation | Conditional expectation now has lecture coverage; some extensions are worked in practice | [M8 p.41](<../Bibbona/empty slides/MMCS8.pdf#page=41>); [M3 pp.7–8](<../Bibbona/empty slides/MMCS3.pdf#page=7>); Annotated Set3 pp.5,7–8. Tower/mixture applications remain in the exercise working. |
| E06 | Convergence/LLN/CLT | Now taught in lectures | T24/T25; [M11 pp.10–37](<../Bibbona/empty slides/MMCS11.pdf#page=10>); [SS p.18](<../Mastrantonio/slides/Sample statistics.pdf#page=18>) adds the delta method. |
| E07 | Likelihood, bias, MSE and efficiency | Now taught in lectures | T32–T35; [PE pp.14–52](<../Mastrantonio/slides/Point Estimate.pdf#page=14>). |
| E08 | Sampling inference, intervals, tests and p-values | Now taught in lectures | T27/T29/T36–T40; [SS pp.11–14](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [HT pp.9–67](<../Mastrantonio/slides/hypothesis testing.pdf#page=9>). |
| E09 | Derived count/waiting/sum models | Foundations taught; some models are derived in exercises | [M8 p.40](<../Bibbona/empty slides/MMCS8.pdf#page=40>) now includes a convolution approach. Poisson thinning and more elaborate stopping-time models remain applications rather than separate lectures. |

### Topics still supported mainly by exercises or derived arguments

| ID | Topic | Coverage limit / practice evidence |
| --- | --- | --- |
| G01 | Bayesian estimation, conjugate priors and posteriors | No dedicated Bayesian lecture in these files. Worked treatments occur in Class exercises 13–14,16,27,74,82 and Solutions class exercises pp.7–8,25,28; beta/gamma family formulas are in [M10 pp.25–28](<../Bibbona/empty slides/MMCS10.pdf#page=25>). |
| G02 | Chi-square goodness-of-fit/independence and Kolmogorov–Smirnov tests | No full lecture treatment located. Class exercises 62–68,89–90, their solutions pp.22–23,31–32, the second exercise collection HT15–16, and the K-S table supply practice. Normal-variance chi-square tests in HT are a different procedure. |
| G03 | Markov and monotone-PMF probability bounds | Not a dedicated lecture topic in the supplied decks. Class exercises 5,8–9 and solutions pp.3–4 provide Markov/Chebyshev/bound arguments; [M8 pp.20–22](<../Bibbona/empty slides/MMCS8.pdf#page=20>) teaches Chebyshev. |
| G04 | Prediction intervals and exponential-mean intervals | Derived extensions of the normal/gamma sampling theory; Class exercises 48,50,80 and solutions pp.15–16,27 show specific constructions. |
| G05 | Regression | No dedicated regression lecture found in the expanded folders. Multivariate Gaussian material should not be treated as a full regression course. |

## 2. Every page of the lecture decks

### M1 — [Bibbona/empty slides/MMCS1.pdf](<../Bibbona/empty slides/MMCS1.pdf>) — 16 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Bibbona/empty slides/MMCS1.pdf#page=1>) | Title: Probability and Its Axioms. |
| [2](<../Bibbona/empty slides/MMCS1.pdf#page=2>) | Course overview: probability, introductory statistics, and engineering/data-science applications. |
| [3](<../Bibbona/empty slides/MMCS1.pdf#page=3>) | Textbook: Ross; role of the reference text. |
| [4](<../Bibbona/empty slides/MMCS1.pdf#page=4>) | How to read chapter/section/subsection references in the slides. |
| [5](<../Bibbona/empty slides/MMCS1.pdf#page=5>) | Sample space: outcomes of an experiment; notation S and Ω. |
| [6](<../Bibbona/empty slides/MMCS1.pdf#page=6>) | Sample-space examples: a die, two devices, and a continuous power measurement. |
| [7](<../Bibbona/empty slides/MMCS1.pdf#page=7>) | Events as subsets of the sample space; die/device/power examples. |
| [8](<../Bibbona/empty slides/MMCS1.pdf#page=8>) | Set operations and Venn diagrams; associativity, distributivity, and De Morgan's laws. |
| [9](<../Bibbona/empty slides/MMCS1.pdf#page=9>) | Intersections, unions, complements, and closure of event collections. |
| [10](<../Bibbona/empty slides/MMCS1.pdf#page=10>) | Algebras versus σ-algebras; finite versus countable closure; power set as event space. |
| [11](<../Bibbona/empty slides/MMCS1.pdf#page=11>) | Eight embedded exercises: closure under intersections; power sets; checking candidate algebras; σ-algebra implies algebra; finite versus countable unions. |
| [12](<../Bibbona/empty slides/MMCS1.pdf#page=12>) | Probability axioms: non-negativity, normalization, and countable additivity for disjoint events. |
| [13](<../Bibbona/empty slides/MMCS1.pdf#page=13>) | Complement rule and two-event inclusion–exclusion, with proofs. |
| [14](<../Bibbona/empty slides/MMCS1.pdf#page=14>) | Probability space as the triple (S, A, P). |
| [15](<../Bibbona/empty slides/MMCS1.pdf#page=15>) | Worked smoking example: union, overlap, and complement of two events. |
| [16](<../Bibbona/empty slides/MMCS1.pdf#page=16>) | Closing page; no additional topic. |

### M2 — [Bibbona/empty slides/MMCS2.pdf](<../Bibbona/empty slides/MMCS2.pdf>) — 12 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Bibbona/empty slides/MMCS2.pdf#page=1>) | Title: Sample Spaces Having Equally Likely Outcomes. |
| [2](<../Bibbona/empty slides/MMCS2.pdf#page=2>) | Finite cardinality; equally likely elementary outcomes; probability as favorable/possible outcomes. |
| [3](<../Bibbona/empty slides/MMCS2.pdf#page=3>) | Product/counting principle; canteen meal choices. |
| [4](<../Bibbona/empty slides/MMCS2.pdf#page=4>) | Urn example: ordered draws without replacement and counting favorable color sequences. |
| [5](<../Bibbona/empty slides/MMCS2.pdf#page=5>) | Generalized counting principle; permutations n!; ordered selections n!/(n−k)!. |
| [6](<../Bibbona/empty slides/MMCS2.pdf#page=6>) | Books grouped by subject: arrange blocks, then permute within each block. |
| [7](<../Bibbona/empty slides/MMCS2.pdf#page=7>) | Combinations and binomial coefficients; removing order from ordered selections. |
| [8](<../Bibbona/empty slides/MMCS2.pdf#page=8>) | Committee-selection example: choose three men and two women; question. |
| [9](<../Bibbona/empty slides/MMCS2.pdf#page=9>) | Committee-selection example: worked combination ratio. |
| [10](<../Bibbona/empty slides/MMCS2.pdf#page=10>) | Birthday problem: at least one shared birthday; question. |
| [11](<../Bibbona/empty slides/MMCS2.pdf#page=11>) | Birthday problem: complement of all-distinct birthdays; worked counting formula. |
| [12](<../Bibbona/empty slides/MMCS2.pdf#page=12>) | Closing page; no additional topic. |

### M3 — [Bibbona/empty slides/MMCS3.pdf](<../Bibbona/empty slides/MMCS3.pdf>) — 22 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Bibbona/empty slides/MMCS3.pdf#page=1>) | Title: Conditional Probability. |
| [2](<../Bibbona/empty slides/MMCS3.pdf#page=2>) | Joint probability of events as probability of their intersection. |
| [3](<../Bibbona/empty slides/MMCS3.pdf#page=3>) | Two-urn motivation for conditioning; updated wording of the original example. |
| [4](<../Bibbona/empty slides/MMCS3.pdf#page=4>) | Conditional probability P(E given F); restricted sample space; area interpretation. |
| [5](<../Bibbona/empty slides/MMCS3.pdf#page=5>) | Transistor-quality example: conditional probability; question. |
| [6](<../Bibbona/empty slides/MMCS3.pdf#page=6>) | Transistor-quality example: worked conditional probability. |
| [7](<../Bibbona/empty slides/MMCS3.pdf#page=7>) | Partitions and law of total probability; accident-prone versus other customers. |
| [8](<../Bibbona/empty slides/MMCS3.pdf#page=8>) | Proof of the law of total probability using disjoint event decomposition. |
| [9](<../Bibbona/empty slides/MMCS3.pdf#page=9>) | Insurance example: probability of an accident in a mixed population; question. |
| [10](<../Bibbona/empty slides/MMCS3.pdf#page=10>) | Insurance example: worked weighted sum of conditional probabilities. |
| [11](<../Bibbona/empty slides/MMCS3.pdf#page=11>) | Bayes' theorem and proof by expressing a joint probability in two ways. |
| [12](<../Bibbona/empty slides/MMCS3.pdf#page=12>) | Diagnostic-test example: sensitivity, false positives, prevalence, and posterior probability; question. |
| [13](<../Bibbona/empty slides/MMCS3.pdf#page=13>) | Diagnostic-test example: interpretation and base-rate effect. |
| [14](<../Bibbona/empty slides/MMCS3.pdf#page=14>) | Diagnostic-test example: worked total probability and Bayes calculation. |
| [15](<../Bibbona/empty slides/MMCS3.pdf#page=15>) | Independent events: conditioning does not change probability; product criterion. |
| [16](<../Bibbona/empty slides/MMCS3.pdf#page=16>) | Independence versus disjointness; positive-probability disjoint events cannot be independent. |
| [17](<../Bibbona/empty slides/MMCS3.pdf#page=17>) | Textbook exercise guidance; no new theorem. |
| [18](<../Bibbona/empty slides/MMCS3.pdf#page=18>) | Insurance-risk exercise: three-class mixture; total probability; Bayes after no accident. |
| [19](<../Bibbona/empty slides/MMCS3.pdf#page=19>) | Genetics exercise: independent gene contributions; genotype versus phenotype; unions of outcomes. |
| [20](<../Bibbona/empty slides/MMCS3.pdf#page=20>) | Three-prisoners information puzzle: conditioning depends on the information-selection mechanism. |
| [21](<../Bibbona/empty slides/MMCS3.pdf#page=21>) | Chain rule for intersections of many events; definition of mutual independence. |
| [22](<../Bibbona/empty slides/MMCS3.pdf#page=22>) | Closing page; no additional topic. |

### M4 — [Bibbona/empty slides/MMCS4.pdf](<../Bibbona/empty slides/MMCS4.pdf>) — 17 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Bibbona/empty slides/MMCS4.pdf#page=1>) | Title: Random Variables. |
| [2](<../Bibbona/empty slides/MMCS4.pdf#page=2>) | Intuition: random numerical output and its probability law. |
| [3](<../Bibbona/empty slides/MMCS4.pdf#page=3>) | Random variable as a measurable function of sample-space outcomes. |
| [4](<../Bibbona/empty slides/MMCS4.pdf#page=4>) | Sum of two colored dice: induced probabilities; most likely sum; cumulative event. |
| [5](<../Bibbona/empty slides/MMCS4.pdf#page=5>) | CDF definition F_X(x)=P(X≤x); preimages as events. |
| [6](<../Bibbona/empty slides/MMCS4.pdf#page=6>) | CDF properties: monotonicity and limits at minus/plus infinity. |
| [7](<../Bibbona/empty slides/MMCS4.pdf#page=7>) | Discrete random variables; finite/countable support; PMF; CDF as a sum of masses. |
| [8](<../Bibbona/empty slides/MMCS4.pdf#page=8>) | Discrete tails, survival function, interval probabilities, and point masses. |
| [9](<../Bibbona/empty slides/MMCS4.pdf#page=9>) | Worked discrete PMF/CDF plots for a three-point distribution; piecewise cumulative probabilities. |
| [10](<../Bibbona/empty slides/MMCS4.pdf#page=10>) | Plotting PMF/CDF: sum of dice and points from a soccer computer game. |
| [11](<../Bibbona/empty slides/MMCS4.pdf#page=11>) | Continuous random variables; density; CDF as an integral; density normalization. |
| [12](<../Bibbona/empty slides/MMCS4.pdf#page=12>) | Continuous survival function and interval probabilities as density integrals/CDF differences. |
| [13](<../Bibbona/empty slides/MMCS4.pdf#page=13>) | Point probabilities are zero in the continuous case; PDF versus probability; derivative of CDF. |
| [14](<../Bibbona/empty slides/MMCS4.pdf#page=14>) | Continuous PDF/CDF plotting exercise: quadratic density on [0,2] and its normalization constant. |
| [15](<../Bibbona/empty slides/MMCS4.pdf#page=15>) | Worked normalization and piecewise CDF for the quadratic-density example. |
| [16](<../Bibbona/empty slides/MMCS4.pdf#page=16>) | Density-building exercises: increasing linear density on (0,2); parabolic density on (−1,1). |
| [17](<../Bibbona/empty slides/MMCS4.pdf#page=17>) | Closing page; no additional topic. |

### M5 — [Bibbona/empty slides/MMCS5.pdf](<../Bibbona/empty slides/MMCS5.pdf>) — 15 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Bibbona/empty slides/MMCS5.pdf#page=1>) | Title: Random Vectors. |
| [2](<../Bibbona/empty slides/MMCS5.pdf#page=2>) | Why joint modeling is needed: bankruptcy cascades and dependent network failures. |
| [3](<../Bibbona/empty slides/MMCS5.pdf#page=3>) | Joint CDF of two random variables; basic boundary/normalization properties. |
| [4](<../Bibbona/empty slides/MMCS5.pdf#page=4>) | Marginal CDFs obtained from the joint CDF. |
| [5](<../Bibbona/empty slides/MMCS5.pdf#page=5>) | Joint PMF for discrete random variables; joint CDF by double summation; table representation. |
| [6](<../Bibbona/empty slides/MMCS5.pdf#page=6>) | Battery-selection example: joint probabilities from combinations of new/used/defective batteries. |
| [7](<../Bibbona/empty slides/MMCS5.pdf#page=7>) | Battery-selection example: full joint PMF table. |
| [8](<../Bibbona/empty slides/MMCS5.pdf#page=8>) | Marginal PMFs as row/column sums of a joint table. |
| [9](<../Bibbona/empty slides/MMCS5.pdf#page=9>) | Battery-selection example: table completed with marginal probabilities. |
| [10](<../Bibbona/empty slides/MMCS5.pdf#page=10>) | Event probabilities by summing selected joint-PMF cells. |
| [11](<../Bibbona/empty slides/MMCS5.pdf#page=11>) | Children-in-a-family exercise: construct a joint PMF and find probability of a daughter. |
| [12](<../Bibbona/empty slides/MMCS5.pdf#page=12>) | Joint continuous density; joint CDF and region probabilities by double integration; introductory treatment only. |
| [13](<../Bibbona/empty slides/MMCS5.pdf#page=13>) | Conditional PMF/PDF as joint density divided by the conditioning marginal; battery example. |
| [14](<../Bibbona/empty slides/MMCS5.pdf#page=14>) | Independent random variables: factorization of joint CDF/PMF/PDF; unchanged conditional laws. |
| [15](<../Bibbona/empty slides/MMCS5.pdf#page=15>) | Closing page; no additional topic. |

### M6 — [Bibbona/empty slides/MMCS6.pdf](<../Bibbona/empty slides/MMCS6.pdf>) — 11 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Bibbona/empty slides/MMCS6.pdf#page=1>) | Title: Transforming Random Variables. |
| [2](<../Bibbona/empty slides/MMCS6.pdf#page=2>) | Discrete transformations: worked mapping and revised explanation of preimages. |
| [3](<../Bibbona/empty slides/MMCS6.pdf#page=3>) | General discrete transformation formula: sum original masses over all preimages of each transformed value. |
| [4](<../Bibbona/empty slides/MMCS6.pdf#page=4>) | Embedded exercise: Y=2X² for a three-point discrete distribution; PMF and CDF. |
| [5](<../Bibbona/empty slides/MMCS6.pdf#page=5>) | Increasing continuous transformations: inverse-image CDF method; density change of variables. |
| [6](<../Bibbona/empty slides/MMCS6.pdf#page=6>) | Embedded exercise: square-root transformation of a variable with exponential density. |
| [7](<../Bibbona/empty slides/MMCS6.pdf#page=7>) | Decreasing continuous transformations: survival/CDF conversion and negative derivative sign. |
| [8](<../Bibbona/empty slides/MMCS6.pdf#page=8>) | Embedded exercise: Y=−X²/2 for a linear density on (0,1]. |
| [9](<../Bibbona/empty slides/MMCS6.pdf#page=9>) | General continuous transformations: monotone branches and sum of inverse-derivative terms; brief vector extension mention. |
| [10](<../Bibbona/empty slides/MMCS6.pdf#page=10>) | Embedded exercise: Y=X³+X for density \|x\| on (−1,1]; transformed CDF/PDF. |
| [11](<../Bibbona/empty slides/MMCS6.pdf#page=11>) | Closing page; no additional topic. |

### M7 — [Bibbona/empty slides/MMCS7.pdf](<../Bibbona/empty slides/MMCS7.pdf>) — 5 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Bibbona/empty slides/MMCS7.pdf#page=1>) | Title: Maximum, Minimum, Order Statistics. |
| [2](<../Bibbona/empty slides/MMCS7.pdf#page=2>) | Minimum of independent random variables: multiply survival functions; convert to a CDF. |
| [3](<../Bibbona/empty slides/MMCS7.pdf#page=3>) | Maximum of independent random variables: product of individual CDFs. |
| [4](<../Bibbona/empty slides/MMCS7.pdf#page=4>) | Order statistics for iid variables; density of the i-th smallest; combinatorial factor. |
| [5](<../Bibbona/empty slides/MMCS7.pdf#page=5>) | Closing page; no additional topic. |

### M8 — [Bibbona/empty slides/MMCS8.pdf](<../Bibbona/empty slides/MMCS8.pdf>) — 42 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Bibbona/empty slides/MMCS8.pdf#page=1>) | Title: Expectation, Variance. |
| [2](<../Bibbona/empty slides/MMCS8.pdf#page=2>) | Why distribution summaries are useful: mean, variance, and covariance. |
| [3](<../Bibbona/empty slides/MMCS8.pdf#page=3>) | Weighted averages of random variables; weights summing to one and interpretation. |
| [4](<../Bibbona/empty slides/MMCS8.pdf#page=4>) | Discrete expected value; weighted average; die, dice-sum, and battery examples. |
| [5](<../Bibbona/empty slides/MMCS8.pdf#page=5>) | Expected value of a function of a discrete variable; squared-die exercise. |
| [6](<../Bibbona/empty slides/MMCS8.pdf#page=6>) | Raw moments of a discrete distribution; third moment of a die. |
| [7](<../Bibbona/empty slides/MMCS8.pdf#page=7>) | Continuous expected value; density integral; triangular-density example. |
| [8](<../Bibbona/empty slides/MMCS8.pdf#page=8>) | Raw moments of a continuous distribution; third-moment exercise. |
| [9](<../Bibbona/empty slides/MMCS8.pdf#page=9>) | Interpreting the mean as a center of probability mass. |
| [10](<../Bibbona/empty slides/MMCS8.pdf#page=10>) | Expected value of g(X), discrete and continuous: sum/integral against the original distribution. |
| [11](<../Bibbona/empty slides/MMCS8.pdf#page=11>) | Expected value of g(X,Y) from a joint distribution, discrete and continuous. |
| [12](<../Bibbona/empty slides/MMCS8.pdf#page=12>) | Linearity of expectation and proof; independence is not required. |
| [13](<../Bibbona/empty slides/MMCS8.pdf#page=13>) | Motivation for variance: same mean, very different dispersion. |
| [14](<../Bibbona/empty slides/MMCS8.pdf#page=14>) | Variance definition and identity Var(X)=E(X²)−E(X)². |
| [15](<../Bibbona/empty slides/MMCS8.pdf#page=15>) | Worked variance exercise for degenerate and symmetric two-point variables. |
| [16](<../Bibbona/empty slides/MMCS8.pdf#page=16>) | Worked die variance using the definition and the second-moment identity. |
| [17](<../Bibbona/empty slides/MMCS8.pdf#page=17>) | Worked continuous variance for a triangular density. |
| [18](<../Bibbona/empty slides/MMCS8.pdf#page=18>) | Variance properties: constants; zero variance; scaling by a². |
| [19](<../Bibbona/empty slides/MMCS8.pdf#page=19>) | Standard deviation and its interpretation in the original measurement units. |
| [20](<../Bibbona/empty slides/MMCS8.pdf#page=20>) | Chebyshev's inequality; distribution-free probability bounds around the mean. |
| [21](<../Bibbona/empty slides/MMCS8.pdf#page=21>) | Chebyshev graphical comparison with the standard normal, with revised explanatory text. |
| [22](<../Bibbona/empty slides/MMCS8.pdf#page=22>) | Embedded exercises: verify Chebyshev's inequality for die/continuous examples. |
| [23](<../Bibbona/empty slides/MMCS8.pdf#page=23>) | Higher central moments: asymmetry/skewness and tail weight/kurtosis; explicitly excluded from the exam in this slide. |
| [24](<../Bibbona/empty slides/MMCS8.pdf#page=24>) | Expectation of a product of independent random variables; factorization proof. |
| [25](<../Bibbona/empty slides/MMCS8.pdf#page=25>) | Variance of the sum of independent random variables. |
| [26](<../Bibbona/empty slides/MMCS8.pdf#page=26>) | Variance of a sum in the dependent case; covariance correction term. |
| [27](<../Bibbona/empty slides/MMCS8.pdf#page=27>) | Covariance definition and interpretation of its sign. |
| [28](<../Bibbona/empty slides/MMCS8.pdf#page=28>) | Interpretation of covariance sign through jointly positive or negative deviations. |
| [29](<../Bibbona/empty slides/MMCS8.pdf#page=29>) | Covariance bound and special dependence cases; see correction note below. |
| [30](<../Bibbona/empty slides/MMCS8.pdf#page=30>) | Correlation as standardized covariance; see correction note below for the valid range. |
| [31](<../Bibbona/empty slides/MMCS8.pdf#page=31>) | Zero correlation need not imply independence; deterministic nonlinear dependence may have low correlation. |
| [32](<../Bibbona/empty slides/MMCS8.pdf#page=32>) | Worked counterexample: Y=X² is dependent on symmetric X but has zero covariance. |
| [33](<../Bibbona/empty slides/MMCS8.pdf#page=33>) | Family-size exercise: joint PMF, independence, predicted covariance sign, and covariance calculation. |
| [34](<../Bibbona/empty slides/MMCS8.pdf#page=34>) | Family-size exercise: worked joint PMF and marginals. |
| [35](<../Bibbona/empty slides/MMCS8.pdf#page=35>) | Family-size exercise: independence check and covariance calculation. |
| [36](<../Bibbona/empty slides/MMCS8.pdf#page=36>) | Covariance properties: bilinearity, symmetry, and Cov(X,X)=Var(X). |
| [37](<../Bibbona/empty slides/MMCS8.pdf#page=37>) | Embedded exercise/proof: X+Y and X−Y are uncorrelated when X,Y have the same finite variance. |
| [38](<../Bibbona/empty slides/MMCS8.pdf#page=38>) | Moment generating function: definition, uniqueness, moment derivatives, and products for independent sums. |
| [39](<../Bibbona/empty slides/MMCS8.pdf#page=39>) | Proofs of MGF moment differentiation and independent-sum product rule; brief vector-MGF mention. |
| [40](<../Bibbona/empty slides/MMCS8.pdf#page=40>) | Distribution of X+Y from conditional laws: discrete convolution, including dependent variables. |
| [41](<../Bibbona/empty slides/MMCS8.pdf#page=41>) | Conditional expectation given an event and given another random variable. |
| [42](<../Bibbona/empty slides/MMCS8.pdf#page=42>) | Closing page; no additional topic. |

### M9 — [Bibbona/empty slides/MMCS9.pdf](<../Bibbona/empty slides/MMCS9.pdf>) — 25 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Bibbona/empty slides/MMCS9.pdf#page=1>) | Title: Special Discrete Random Variables. |
| [2](<../Bibbona/empty slides/MMCS9.pdf#page=2>) | Overview of named discrete families; Bernoulli, binomial, Poisson listed. |
| [3](<../Bibbona/empty slides/MMCS9.pdf#page=3>) | Bernoulli PMF, mean, higher moments, variance; CDF/MGF exercise. |
| [4](<../Bibbona/empty slides/MMCS9.pdf#page=4>) | Bernoulli CDF and MGF; see correction note below for the CDF. |
| [5](<../Bibbona/empty slides/MMCS9.pdf#page=5>) | Independent Bernoulli trials; binomial success count; geometric waiting time. |
| [6](<../Bibbona/empty slides/MMCS9.pdf#page=6>) | Deriving the binomial PMF from probabilities of success/failure sequences. |
| [7](<../Bibbona/empty slides/MMCS9.pdf#page=7>) | Counting equal-probability sequences with a fixed number of successes. |
| [8](<../Bibbona/empty slides/MMCS9.pdf#page=8>) | Binomial coefficient in the PMF; CDF as a finite sum. |
| [9](<../Bibbona/empty slides/MMCS9.pdf#page=9>) | Binomial PMF and CDF plots for n=5 and p=1/3. |
| [10](<../Bibbona/empty slides/MMCS9.pdf#page=10>) | Binomial mean and variance from independent Bernoulli indicators. |
| [11](<../Bibbona/empty slides/MMCS9.pdf#page=11>) | Binomial theorem: powers of x+y and combinatorial coefficients. |
| [12](<../Bibbona/empty slides/MMCS9.pdf#page=12>) | Pascal recurrence and induction proof idea; proof explicitly not required for the exam. |
| [13](<../Bibbona/empty slides/MMCS9.pdf#page=13>) | Binomial MGF. |
| [14](<../Bibbona/empty slides/MMCS9.pdf#page=14>) | Sums of independent binomials with the same success probability; interpretation and MGF proof. |
| [15](<../Bibbona/empty slides/MMCS9.pdf#page=15>) | Geometric PMF and CDF; trial index of the first success, with support 1,2,…. |
| [16](<../Bibbona/empty slides/MMCS9.pdf#page=16>) | Geometric-series derivation of the geometric CDF. |
| [17](<../Bibbona/empty slides/MMCS9.pdf#page=17>) | Geometric MGF and its domain of existence. |
| [18](<../Bibbona/empty slides/MMCS9.pdf#page=18>) | Geometric mean and variance using MGF differentiation; see correction note below. |
| [19](<../Bibbona/empty slides/MMCS9.pdf#page=19>) | Geometric memorylessness: conditional waiting time has the original tail law. |
| [20](<../Bibbona/empty slides/MMCS9.pdf#page=20>) | Poisson PMF and count-model examples: particles, calls, arrivals. |
| [21](<../Bibbona/empty slides/MMCS9.pdf#page=21>) | Poisson MGF. |
| [22](<../Bibbona/empty slides/MMCS9.pdf#page=22>) | Poisson mean and variance; see correction note below for the MGF notation. |
| [23](<../Bibbona/empty slides/MMCS9.pdf#page=23>) | Sums of independent Poisson variables; MGF proof exercise. |
| [24](<../Bibbona/empty slides/MMCS9.pdf#page=24>) | Hypergeometric PMF, mean, variance; sampling without replacement. |
| [25](<../Bibbona/empty slides/MMCS9.pdf#page=25>) | Closing page; no additional topic. |

### M10 — [Bibbona/empty slides/MMCS10.pdf](<../Bibbona/empty slides/MMCS10.pdf>) — 29 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Bibbona/empty slides/MMCS10.pdf#page=1>) | Title: Special Continuous Random Variables. |
| [2](<../Bibbona/empty slides/MMCS10.pdf#page=2>) | Overview: uniform, normal, exponential, gamma, beta; statistical roles of chi-square and Student t. |
| [3](<../Bibbona/empty slides/MMCS10.pdf#page=3>) | Uniform distribution on [a,b]: constant density and finite support. |
| [4](<../Bibbona/empty slides/MMCS10.pdf#page=4>) | Normalize the uniform PDF by area/integration. |
| [5](<../Bibbona/empty slides/MMCS10.pdf#page=5>) | Uniform CDF and its graph. |
| [6](<../Bibbona/empty slides/MMCS10.pdf#page=6>) | Uniform first/second moments, mean and variance. |
| [7](<../Bibbona/empty slides/MMCS10.pdf#page=7>) | Uniform MGF and its derivation; value at t=0. |
| [8](<../Bibbona/empty slides/MMCS10.pdf#page=8>) | Standard uniform U(0,1): PDF, CDF, moments and MGF. |
| [9](<../Bibbona/empty slides/MMCS10.pdf#page=9>) | Affine transformation between uniform intervals; embedded Chebyshev exercise. |
| [10](<../Bibbona/empty slides/MMCS10.pdf#page=10>) | Normal/Gaussian density, mean and variance; interpretation as measurement errors. |
| [11](<../Bibbona/empty slides/MMCS10.pdf#page=11>) | Graphical Chebyshev comparison for a standard normal. |
| [12](<../Bibbona/empty slides/MMCS10.pdf#page=12>) | Standard normal density, CDF Phi, mean and variance. |
| [13](<../Bibbona/empty slides/MMCS10.pdf#page=13>) | General normal CDF; numerical evaluation and notation. |
| [14](<../Bibbona/empty slides/MMCS10.pdf#page=14>) | Normal symmetry and interval probabilities. |
| [15](<../Bibbona/empty slides/MMCS10.pdf#page=15>) | Normal MGF derived by completing the square. |
| [16](<../Bibbona/empty slides/MMCS10.pdf#page=16>) | Affine normal transformations and linear combinations of independent normals; proof exercise. |
| [17](<../Bibbona/empty slides/MMCS10.pdf#page=17>) | Standardization Z=(X−mu)/sigma. |
| [18](<../Bibbona/empty slides/MMCS10.pdf#page=18>) | Exponential PDF, CDF and survival function; rate parameter. |
| [19](<../Bibbona/empty slides/MMCS10.pdf#page=19>) | Exponential memorylessness and proof by survival ratios. |
| [20](<../Bibbona/empty slides/MMCS10.pdf#page=20>) | Exponential first/second moments and variance by integration by parts. |
| [21](<../Bibbona/empty slides/MMCS10.pdf#page=21>) | Exponential MGF and its domain t<rate. |
| [22](<../Bibbona/empty slides/MMCS10.pdf#page=22>) | Chi-square as a sum of independent squared standard normals; degrees of freedom and moments. |
| [23](<../Bibbona/empty slides/MMCS10.pdf#page=23>) | Student t as a normal divided by an independent scaled chi-square root; moments and degrees of freedom. |
| [24](<../Bibbona/empty slides/MMCS10.pdf#page=24>) | Graphical comparison: Student t versus standard normal. |
| [25](<../Bibbona/empty slides/MMCS10.pdf#page=25>) | Gamma density, shape/rate parameters, gamma function, mean and variance. |
| [26](<../Bibbona/empty slides/MMCS10.pdf#page=26>) | Gamma special cases: exponential and chi-square; sums of iid exponentials. |
| [27](<../Bibbona/empty slides/MMCS10.pdf#page=27>) | Beta density on [0,1], beta function, mean and variance. |
| [28](<../Bibbona/empty slides/MMCS10.pdf#page=28>) | Beta shape properties and uniform special case. |
| [29](<../Bibbona/empty slides/MMCS10.pdf#page=29>) | Closing page; no additional topic. |

### M11 — [Bibbona/empty slides/MMCS11.pdf](<../Bibbona/empty slides/MMCS11.pdf>) — 38 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Bibbona/empty slides/MMCS11.pdf#page=1>) | Title: Quantile Function, Convergence of Random Sequences. |
| [2](<../Bibbona/empty slides/MMCS11.pdf#page=2>) | Continuous quantiles, medians and quartiles; inverse-CDF interpretation. |
| [3](<../Bibbona/empty slides/MMCS11.pdf#page=3>) | Uniform and exponential quantile formulas; plotting inverse functions. |
| [4](<../Bibbona/empty slides/MMCS11.pdf#page=4>) | Generalized inverse CDF for discrete quantiles. |
| [5](<../Bibbona/empty slides/MMCS11.pdf#page=5>) | Bernoulli quantile exercise and CDF/quantile graphs. |
| [6](<../Bibbona/empty slides/MMCS11.pdf#page=6>) | R statistical software: introduction and reproducibility of statistical work. |
| [7](<../Bibbona/empty slides/MMCS11.pdf#page=7>) | Distribution functions in R: d and p prefixes and normal-density example. |
| [8](<../Bibbona/empty slides/MMCS11.pdf#page=8>) | R binomial, Poisson, uniform, exponential and t function examples. |
| [9](<../Bibbona/empty slides/MMCS11.pdf#page=9>) | Quantiles and simulation in R: q and r prefixes. |
| [10](<../Bibbona/empty slides/MMCS11.pdf#page=10>) | Convergence in distribution: CDF convergence at continuity points; scalar and vector versions. |
| [11](<../Bibbona/empty slides/MMCS11.pdf#page=11>) | Degenerate limit distributions; convergence to a constant (continuity-point qualification needed). |
| [12](<../Bibbona/empty slides/MMCS11.pdf#page=12>) | Gaussian variances tending to zero: distributional convergence to zero; discontinuity at the limit point. |
| [13](<../Bibbona/empty slides/MMCS11.pdf#page=13>) | Portmanteau characterization through expectations of bounded continuous functions. |
| [14](<../Bibbona/empty slides/MMCS11.pdf#page=14>) | MGF convergence criterion on a common neighborhood of zero. |
| [15](<../Bibbona/empty slides/MMCS11.pdf#page=15>) | Embedded exercise: binomial rare-event limit converges to Poisson. |
| [16](<../Bibbona/empty slides/MMCS11.pdf#page=16>) | Marginal convergence does not generally imply joint convergence. |
| [17](<../Bibbona/empty slides/MMCS11.pdf#page=17>) | Alternating-dependent-sign counterexample to joint convergence. |
| [18](<../Bibbona/empty slides/MMCS11.pdf#page=18>) | Special cases where marginal limits imply a joint limit: independence or a constant component. |
| [19](<../Bibbona/empty slides/MMCS11.pdf#page=19>) | Integer-supported distributions: convergence via individual PMF values. |
| [20](<../Bibbona/empty slides/MMCS11.pdf#page=20>) | Continuous mapping theorem for convergence in distribution. |
| [21](<../Bibbona/empty slides/MMCS11.pdf#page=21>) | Slutsky theorem: sums, products and ratios with a constant limit. |
| [22](<../Bibbona/empty slides/MMCS11.pdf#page=22>) | Convergence in probability: definition and intuition. |
| [23](<../Bibbona/empty slides/MMCS11.pdf#page=23>) | Relationships between convergence in probability and distribution; constant limits and vector components. |
| [24](<../Bibbona/empty slides/MMCS11.pdf#page=24>) | Continuous mapping theorem for convergence in probability. |
| [25](<../Bibbona/empty slides/MMCS11.pdf#page=25>) | Mean converges and variance vanishes: sufficient criterion using Chebyshev (printed proof needs correction). |
| [26](<../Bibbona/empty slides/MMCS11.pdf#page=26>) | Embedded exercise: Student t converges to a standard normal using its ratio representation. |
| [27](<../Bibbona/empty slides/MMCS11.pdf#page=27>) | Deterministic convergence as convergence of degenerate random variables. |
| [28](<../Bibbona/empty slides/MMCS11.pdf#page=28>) | Seven numbered convergence exercises: shrinking uniform, exponential rates, scaling, ratios, Gaussian parameters, sample maximum, scaled geometric waiting. |
| [29](<../Bibbona/empty slides/MMCS11.pdf#page=29>) | Alternating X and −X with normal X: distributional convergence example. |
| [30](<../Bibbona/empty slides/MMCS11.pdf#page=30>) | Same example: convergence in probability fails along the even subsequence. |
| [31](<../Bibbona/empty slides/MMCS11.pdf#page=31>) | Weak law of large numbers for independent common-mean/common-variance variables. |
| [32](<../Bibbona/empty slides/MMCS11.pdf#page=32>) | LLN proof using sample-mean mean and variance. |
| [33](<../Bibbona/empty slides/MMCS11.pdf#page=33>) | Exact sum and normalized-sum laws for independent normal variables. |
| [34](<../Bibbona/empty slides/MMCS11.pdf#page=34>) | Central limit theorem: iid finite-variance sums and sample means. |
| [35](<../Bibbona/empty slides/MMCS11.pdf#page=35>) | CLT proof using MGFs: normalized variables and product of MGFs. |
| [36](<../Bibbona/empty slides/MMCS11.pdf#page=36>) | CLT proof: second-order expansion at zero (standardized variables need not be normal). |
| [37](<../Bibbona/empty slides/MMCS11.pdf#page=37>) | CLT proof: limiting MGF exp(t²/2) and conclusion; extra MGF assumptions apply to this proof. |
| [38](<../Bibbona/empty slides/MMCS11.pdf#page=38>) | Closing page; no additional topic. |

### D — [Mastrantonio/slides/Distributions.pdf](<../Mastrantonio/slides/Distributions.pdf>) — 36 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Mastrantonio/slides/Distributions.pdf#page=1>) | Title: Distributions, version 1.1.0. |
| [2](<../Mastrantonio/slides/Distributions.pdf#page=2>) | Outline: multivariate normal, chi-square, Student t, Fisher–Snedecor F. |
| [3](<../Mastrantonio/slides/Distributions.pdf#page=3>) | Recap of univariate standard/general normal laws and degenerate case. |
| [4](<../Mastrantonio/slides/Distributions.pdf#page=4>) | Affine transformation of a univariate normal. |
| [5](<../Mastrantonio/slides/Distributions.pdf#page=5>) | Joint density, mean vector and covariance matrix of iid standard normals. |
| [6](<../Mastrantonio/slides/Distributions.pdf#page=6>) | Definition of the standard multivariate Gaussian vector. |
| [7](<../Mastrantonio/slides/Distributions.pdf#page=7>) | General Gaussian vector Y=mu+AX; covariance Sigma=AA-transpose. |
| [8](<../Mastrantonio/slides/Distributions.pdf#page=8>) | Componentwise derivation of the Gaussian mean vector and covariance matrix. |
| [9](<../Mastrantonio/slides/Distributions.pdf#page=9>) | Matrix mean/covariance identities; closure under linear transformations. |
| [10](<../Mastrantonio/slides/Distributions.pdf#page=10>) | Proof of closure under an affine transformation. |
| [11](<../Mastrantonio/slides/Distributions.pdf#page=11>) | Covariance matrices are symmetric and positive semidefinite; proof begins. |
| [12](<../Mastrantonio/slides/Distributions.pdf#page=12>) | Quadratic-form variance proof; principal square root of a covariance matrix. |
| [13](<../Mastrantonio/slides/Distributions.pdf#page=13>) | Nonsingular multivariate Gaussian density and whitening transformation. |
| [14](<../Mastrantonio/slides/Distributions.pdf#page=14>) | Density derivation by the Jacobian and determinant identities. |
| [15](<../Mastrantonio/slides/Distributions.pdf#page=15>) | Singular covariance: degenerate Gaussian and failure of a full-dimensional density. |
| [16](<../Mastrantonio/slides/Distributions.pdf#page=16>) | Bivariate Gaussian contour example. |
| [17](<../Mastrantonio/slides/Distributions.pdf#page=17>) | Embedded exercise 1: distribution of two linear combinations of a three-dimensional Gaussian; worked solution. |
| [18](<../Mastrantonio/slides/Distributions.pdf#page=18>) | Embedded exercise 2: validity and absolute continuity of a bivariate Gaussian covariance; worked solution. |
| [19](<../Mastrantonio/slides/Distributions.pdf#page=19>) | Embedded exercise 3: identify Gaussian parameters from a quadratic density; solution begins. |
| [20](<../Mastrantonio/slides/Distributions.pdf#page=20>) | Exercise 3 conclusion; exercise 4 begins: singular affine Gaussian transformation. |
| [21](<../Mastrantonio/slides/Distributions.pdf#page=21>) | Exercise 4 solution: singular covariance, perfect correlation and support on a line. |
| [22](<../Mastrantonio/slides/Distributions.pdf#page=22>) | Gaussian marginals; block independence iff cross-covariance is zero. |
| [23](<../Mastrantonio/slides/Distributions.pdf#page=23>) | Generalization of Gaussian block independence. |
| [24](<../Mastrantonio/slides/Distributions.pdf#page=24>) | Conditional multivariate normal: conditional mean and Schur-complement covariance. |
| [25](<../Mastrantonio/slides/Distributions.pdf#page=25>) | Gaussian conditioning under arbitrary partitions; recap. |
| [26](<../Mastrantonio/slides/Distributions.pdf#page=26>) | Plot of conditional normal densities at different conditioning values. |
| [27](<../Mastrantonio/slides/Distributions.pdf#page=27>) | Chi-square PDF, moments, degrees of freedom; squared-normal construction. |
| [28](<../Mastrantonio/slides/Distributions.pdf#page=28>) | Chi-square addition and transformation of a uniform variable. |
| [29](<../Mastrantonio/slides/Distributions.pdf#page=29>) | Chi-square density plots for different degrees of freedom. |
| [30](<../Mastrantonio/slides/Distributions.pdf#page=30>) | Student t density, moments, symmetry and ratio construction. |
| [31](<../Mastrantonio/slides/Distributions.pdf#page=31>) | Noncentral t and large-degree normal approximation. |
| [32](<../Mastrantonio/slides/Distributions.pdf#page=32>) | Student t density plots and comparison with standard normal. |
| [33](<../Mastrantonio/slides/Distributions.pdf#page=33>) | F distribution: density, moments and ratio of independent scaled chi-squares. |
| [34](<../Mastrantonio/slides/Distributions.pdf#page=34>) | Relations between t, F and beta distributions. |
| [35](<../Mastrantonio/slides/Distributions.pdf#page=35>) | F density plots for different degrees of freedom. |
| [36](<../Mastrantonio/slides/Distributions.pdf#page=36>) | Blank closing page; no additional topic. |

### SS — [Mastrantonio/slides/Sample statistics.pdf](<../Mastrantonio/slides/Sample statistics.pdf>) — 19 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Mastrantonio/slides/Sample statistics.pdf#page=1>) | Title: Sample Statistics, version 1.1.1. |
| [2](<../Mastrantonio/slides/Sample statistics.pdf#page=2>) | Descriptive versus inferential statistics and the role of a sample. |
| [3](<../Mastrantonio/slides/Sample statistics.pdf#page=3>) | Population/sample definitions; finite/infinite populations; default iid convention. |
| [4](<../Mastrantonio/slides/Sample statistics.pdf#page=4>) | Random sample definition and product joint density; unknown model parameters. |
| [5](<../Mastrantonio/slides/Sample statistics.pdf#page=5>) | Bernoulli quality-control and Poisson family-size modeling examples. |
| [6](<../Mastrantonio/slides/Sample statistics.pdf#page=6>) | Limits of modeling assumptions; dataset examples mentioned. |
| [7](<../Mastrantonio/slides/Sample statistics.pdf#page=7>) | Statistic and sampling distribution; sample mean, corrected variance, maximum and ordered sample. |
| [8](<../Mastrantonio/slides/Sample statistics.pdf#page=8>) | Indicator counts and the empirical CDF. |
| [9](<../Mastrantonio/slides/Sample statistics.pdf#page=9>) | Empirical CDF plots for Beta(1,3) samples of different sizes. |
| [10](<../Mastrantonio/slides/Sample statistics.pdf#page=10>) | Empirical quantiles, median and quartiles from ordered observations. |
| [11](<../Mastrantonio/slides/Sample statistics.pdf#page=11>) | Normal-sample theorem: mean/variance independence, normal mean, chi-square variance and t pivot. |
| [12](<../Mastrantonio/slides/Sample statistics.pdf#page=12>) | Proofs of sample-mean normal law and Student-t pivot. |
| [13](<../Mastrantonio/slides/Sample statistics.pdf#page=13>) | Two independent normal samples: difference of means and variance ratio/F distribution. |
| [14](<../Mastrantonio/slides/Sample statistics.pdf#page=14>) | Proof and exercise for two-sample mean and variance-ratio laws. |
| [15](<../Mastrantonio/slides/Sample statistics.pdf#page=15>) | Decorative section-continuation page; no statistical statement beyond the heading. |
| [16](<../Mastrantonio/slides/Sample statistics.pdf#page=16>) | General order-statistic CDF from binomial exceedance counts. |
| [17](<../Mastrantonio/slides/Sample statistics.pdf#page=17>) | Special cases: sample maximum and minimum CDFs. |
| [18](<../Mastrantonio/slides/Sample statistics.pdf#page=18>) | Univariate delta method for asymptotically normal sequences and smooth transformations. |
| [19](<../Mastrantonio/slides/Sample statistics.pdf#page=19>) | Blank closing page; no additional topic. |

### PE — [Mastrantonio/slides/Point Estimate.pdf](<../Mastrantonio/slides/Point Estimate.pdf>) — 53 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Mastrantonio/slides/Point Estimate.pdf#page=1>) | Title: Point Estimates, version 1.1.3. |
| [2](<../Mastrantonio/slides/Point Estimate.pdf#page=2>) | Outline: method of moments, likelihood, bias, MSE and Cramer–Rao. |
| [3](<../Mastrantonio/slides/Point Estimate.pdf#page=3>) | Estimator versus observed estimate; statistic used for a parameter. |
| [4](<../Mastrantonio/slides/Point Estimate.pdf#page=4>) | Constructing estimators and evaluating their quality. |
| [5](<../Mastrantonio/slides/Point Estimate.pdf#page=5>) | Method of moments motivation via LLN for empirical moments. |
| [6](<../Mastrantonio/slides/Point Estimate.pdf#page=6>) | Matching sample and population moments; system for several parameters. |
| [7](<../Mastrantonio/slides/Point Estimate.pdf#page=7>) | Normal method-of-moments example: first and second moments. |
| [8](<../Mastrantonio/slides/Point Estimate.pdf#page=8>) | Normal moment-estimator solution and variance identity. |
| [9](<../Mastrantonio/slides/Point Estimate.pdf#page=9>) | Gamma method-of-moments example: mean and second moment equations. |
| [10](<../Mastrantonio/slides/Point Estimate.pdf#page=10>) | Gamma moment-estimator solution for shape and rate. |
| [11](<../Mastrantonio/slides/Point Estimate.pdf#page=11>) | Exponential method-of-moments estimate of its rate. |
| [12](<../Mastrantonio/slides/Point Estimate.pdf#page=12>) | Binomial method-of-moments with unknown trial count and probability; derivation exercise. |
| [13](<../Mastrantonio/slides/Point Estimate.pdf#page=13>) | Parameter-space issue: moment-estimated trial count need not be an integer. |
| [14](<../Mastrantonio/slides/Point Estimate.pdf#page=14>) | Likelihood definition; sample versus parameter argument; no iid requirement in general. |
| [15](<../Mastrantonio/slides/Point Estimate.pdf#page=15>) | Likelihood ratios for a discrete sample and interpretation. |
| [16](<../Mastrantonio/slides/Point Estimate.pdf#page=16>) | Likelihood fixes data and varies the parameter; ratios, not a posterior distribution. |
| [17](<../Mastrantonio/slides/Point Estimate.pdf#page=17>) | Log-likelihood monotonicity and continuous-data likelihood ratios. |
| [18](<../Mastrantonio/slides/Point Estimate.pdf#page=18>) | Likelihood principle: proportional likelihoods give the same inference. |
| [19](<../Mastrantonio/slides/Point Estimate.pdf#page=19>) | MLE definition, estimator versus estimate, and score-equation candidates. |
| [20](<../Mastrantonio/slides/Point Estimate.pdf#page=20>) | Check boundaries and maxima; normal mean with known variance example begins. |
| [21](<../Mastrantonio/slides/Point Estimate.pdf#page=21>) | Normal mean log-likelihood and first-order condition. |
| [22](<../Mastrantonio/slides/Point Estimate.pdf#page=22>) | Second-order/limit checks for the normal mean MLE; restricted parameter example begins. |
| [23](<../Mastrantonio/slides/Point Estimate.pdf#page=23>) | Restricted normal-mean MLE on {0,1}; two-parameter normal example begins. |
| [24](<../Mastrantonio/slides/Point Estimate.pdf#page=24>) | Normal mean and variance likelihood score equations. |
| [25](<../Mastrantonio/slides/Point Estimate.pdf#page=25>) | Normal mean/variance MLEs; denominator n for the variance; verify maximum as an exercise. |
| [26](<../Mastrantonio/slides/Point Estimate.pdf#page=26>) | Poisson likelihood and sample-mean MLE; concavity calculation. |
| [27](<../Mastrantonio/slides/Point Estimate.pdf#page=27>) | Poisson maximum check; normal likelihood expressed through the sample mean. |
| [28](<../Mastrantonio/slides/Point Estimate.pdf#page=28>) | Normal sufficient-summary example; invariance property of the MLE. |
| [29](<../Mastrantonio/slides/Point Estimate.pdf#page=29>) | Invariance under log reparameterization of a Poisson rate; numerical difficulties. |
| [30](<../Mastrantonio/slides/Point Estimate.pdf#page=30>) | Gamma two-parameter log-likelihood; gamma-function derivative complication. |
| [31](<../Mastrantonio/slides/Point Estimate.pdf#page=31>) | Numerical likelihood optimization in statistical software. |
| [32](<../Mastrantonio/slides/Point Estimate.pdf#page=32>) | Bias and unbiasedness definitions. |
| [33](<../Mastrantonio/slides/Point Estimate.pdf#page=33>) | Unbiasedness of the iid sample mean. |
| [34](<../Mastrantonio/slides/Point Estimate.pdf#page=34>) | Unbiased variance estimator around a known population mean. |
| [35](<../Mastrantonio/slides/Point Estimate.pdf#page=35>) | Variance estimated around the sample mean: bias question. |
| [36](<../Mastrantonio/slides/Point Estimate.pdf#page=36>) | Expected residual sum of squares; bias of the denominator-n variance estimator. |
| [37](<../Mastrantonio/slides/Point Estimate.pdf#page=37>) | Corrected sample variance S² with denominator n−1 is unbiased. |
| [38](<../Mastrantonio/slides/Point Estimate.pdf#page=38>) | MSE definition and variance-plus-squared-bias decomposition. |
| [39](<../Mastrantonio/slides/Point Estimate.pdf#page=39>) | Bias/variance trade-off and comparing estimators by MSE. |
| [40](<../Mastrantonio/slides/Point Estimate.pdf#page=40>) | Best unbiased estimator; comparing estimators with the same expectation function. |
| [41](<../Mastrantonio/slides/Point Estimate.pdf#page=41>) | Cramer–Rao motivation: a variance lower bound within an expectation class. |
| [42](<../Mastrantonio/slides/Point Estimate.pdf#page=42>) | Cramer–Rao inequality and interchange-of-differentiation regularity assumptions. |
| [43](<../Mastrantonio/slides/Point Estimate.pdf#page=43>) | Cramer–Rao proof: covariance bound and score identity begin. |
| [44](<../Mastrantonio/slides/Point Estimate.pdf#page=44>) | Cramer–Rao proof: mean-zero score and covariance relation. |
| [45](<../Mastrantonio/slides/Point Estimate.pdf#page=45>) | Support/regularity discussion; Fisher information; uniform-model caveat. |
| [46](<../Mastrantonio/slides/Point Estimate.pdf#page=46>) | Fisher information matrix; regular asymptotic normality/efficiency of MLEs. |
| [47](<../Mastrantonio/slides/Point Estimate.pdf#page=47>) | Information for iid samples: n times the single-observation information. |
| [48](<../Mastrantonio/slides/Point Estimate.pdf#page=48>) | Alternative information identity via expected negative second log-likelihood derivative. |
| [49](<../Mastrantonio/slides/Point Estimate.pdf#page=49>) | Poisson Cramer–Rao example for an estimator with expectation lambda/n. |
| [50](<../Mastrantonio/slides/Point Estimate.pdf#page=50>) | Poisson lower-bound conclusion; efficient sample-mean example begins. |
| [51](<../Mastrantonio/slides/Point Estimate.pdf#page=51>) | Poisson sample-mean information and bound calculation. |
| [52](<../Mastrantonio/slides/Point Estimate.pdf#page=52>) | Poisson sample mean attains the bound and is best unbiased. |
| [53](<../Mastrantonio/slides/Point Estimate.pdf#page=53>) | Blank closing page; no additional topic. |

### HT — [Mastrantonio/slides/hypothesis testing.pdf](<../Mastrantonio/slides/hypothesis testing.pdf>) — 68 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Mastrantonio/slides/hypothesis testing.pdf#page=1>) | Title: Statistical Hypothesis Testing and Interval Estimation, version 1.0.7. |
| [2](<../Mastrantonio/slides/hypothesis testing.pdf#page=2>) | Outline: estimator results, tests, likelihood ratios, p-values and confidence intervals. |
| [3](<../Mastrantonio/slides/hypothesis testing.pdf#page=3>) | Equality in Cramer–Rao and uniqueness of a best unbiased estimator. |
| [4](<../Mastrantonio/slides/hypothesis testing.pdf#page=4>) | Motivation: sedatives and speed-of-light data; estimating versus comparing parameters. |
| [5](<../Mastrantonio/slides/hypothesis testing.pdf#page=5>) | Further motivation: comparing experiments and Brexit proportions. |
| [6](<../Mastrantonio/slides/hypothesis testing.pdf#page=6>) | Random estimates, unknown sampling parameters and practical precision. |
| [7](<../Mastrantonio/slides/hypothesis testing.pdf#page=7>) | Paired treatment differences and a normal mean model. |
| [8](<../Mastrantonio/slides/hypothesis testing.pdf#page=8>) | Hypothesize a parameter value and assess the observed data. |
| [9](<../Mastrantonio/slides/hypothesis testing.pdf#page=9>) | Null/alternative hypotheses and parameter statements. |
| [10](<../Mastrantonio/slides/hypothesis testing.pdf#page=10>) | Point, one-sided and two-sided hypotheses; parameter-space conventions. |
| [11](<../Mastrantonio/slides/hypothesis testing.pdf#page=11>) | Sedative example with a two-sided mean hypothesis. |
| [12](<../Mastrantonio/slides/hypothesis testing.pdf#page=12>) | Test decision rule; acceptance/rejection regions; statistic-based rules. |
| [13](<../Mastrantonio/slides/hypothesis testing.pdf#page=13>) | Type I and Type II errors. |
| [14](<../Mastrantonio/slides/hypothesis testing.pdf#page=14>) | Power function and its relationship to both error probabilities. |
| [15](<../Mastrantonio/slides/hypothesis testing.pdf#page=15>) | Brexit example: binomial success count as test statistic. |
| [16](<../Mastrantonio/slides/hypothesis testing.pdf#page=16>) | Rejection-region choices for the binomial count and observed data. |
| [17](<../Mastrantonio/slides/hypothesis testing.pdf#page=17>) | Decorative section-continuation page; no new statement or graph. |
| [18](<../Mastrantonio/slides/hypothesis testing.pdf#page=18>) | Power-curve comparison for different rejection thresholds. |
| [19](<../Mastrantonio/slides/hypothesis testing.pdf#page=19>) | Trade-off between false positives and power as a rejection threshold changes. |
| [20](<../Mastrantonio/slides/hypothesis testing.pdf#page=20>) | Test size versus level and discrete-test conservatism; printed wording needs care. |
| [21](<../Mastrantonio/slides/hypothesis testing.pdf#page=21>) | Pivotal quantities; standard-normal mean pivot. |
| [22](<../Mastrantonio/slides/hypothesis testing.pdf#page=22>) | Binomial proportion CLT and approximate pivot construction. |
| [23](<../Mastrantonio/slides/hypothesis testing.pdf#page=23>) | Plug-in standard error and Slutsky justification for a proportion pivot. |
| [24](<../Mastrantonio/slides/hypothesis testing.pdf#page=24>) | Two-sided proportion rejection limits; calibrate under the null. |
| [25](<../Mastrantonio/slides/hypothesis testing.pdf#page=25>) | Split significance between two tails and obtain critical values. |
| [26](<../Mastrantonio/slides/hypothesis testing.pdf#page=26>) | Equivalent acceptance regions for the approximate proportion test. |
| [27](<../Mastrantonio/slides/hypothesis testing.pdf#page=27>) | Speed-of-light example: two-sided and one-sided normal-mean tests. |
| [28](<../Mastrantonio/slides/hypothesis testing.pdf#page=28>) | Known-variance two-sided normal rejection region; one-sided setup. |
| [29](<../Mastrantonio/slides/hypothesis testing.pdf#page=29>) | Composite one-sided null: worst-case rejection probability at its boundary. |
| [30](<../Mastrantonio/slides/hypothesis testing.pdf#page=30>) | One-sided normal rejection region; left-tail exercise. |
| [31](<../Mastrantonio/slides/hypothesis testing.pdf#page=31>) | Normal-test power and the effect of sample size. |
| [32](<../Mastrantonio/slides/hypothesis testing.pdf#page=32>) | Uniformly most powerful tests: definition and comparison class. |
| [33](<../Mastrantonio/slides/hypothesis testing.pdf#page=33>) | Neyman–Pearson lemma for simple hypotheses; source marks theorem as not required. |
| [34](<../Mastrantonio/slides/hypothesis testing.pdf#page=34>) | Karlin–Rubin theorem and monotone likelihood ratios; source marks theorem as not required. |
| [35](<../Mastrantonio/slides/hypothesis testing.pdf#page=35>) | Unbiased test definition in terms of the power function. |
| [36](<../Mastrantonio/slides/hypothesis testing.pdf#page=36>) | General likelihood ratio: null supremum divided by full-space supremum; reject small ratios. |
| [37](<../Mastrantonio/slides/hypothesis testing.pdf#page=37>) | LRT optimality in special cases satisfying the earlier theorem assumptions. |
| [38](<../Mastrantonio/slides/hypothesis testing.pdf#page=38>) | Four normal-model LRT tasks: known/unknown variance mean tests and variance tests. |
| [39](<../Mastrantonio/slides/hypothesis testing.pdf#page=39>) | Known-variance mean LRT algebra; absolute sample-mean deviation. |
| [40](<../Mastrantonio/slides/hypothesis testing.pdf#page=40>) | Calibrate normal mean LRT; move to unknown variance case. |
| [41](<../Mastrantonio/slides/hypothesis testing.pdf#page=41>) | Unknown-variance mean LRT and residual sums of squares. |
| [42](<../Mastrantonio/slides/hypothesis testing.pdf#page=42>) | Student-t statistic and rejection threshold for an unknown-variance normal mean. |
| [43](<../Mastrantonio/slides/hypothesis testing.pdf#page=43>) | Student-t acceptance interval; normal-variance LRT begins. |
| [44](<../Mastrantonio/slides/hypothesis testing.pdf#page=44>) | Normal-variance LRT calibration; approximate equal-tail alternative. |
| [45](<../Mastrantonio/slides/hypothesis testing.pdf#page=45>) | Chi-square variance-test acceptance region; equal tails versus exact LR ordering. |
| [46](<../Mastrantonio/slides/hypothesis testing.pdf#page=46>) | Variance-test conclusion; one-sided variance LRT left as an exercise. |
| [47](<../Mastrantonio/slides/hypothesis testing.pdf#page=47>) | Normal one-sided test: power and sample-size design problem. |
| [48](<../Mastrantonio/slides/hypothesis testing.pdf#page=48>) | Solve required sample size for target normal-test power. |
| [49](<../Mastrantonio/slides/hypothesis testing.pdf#page=49>) | Round sample size up; Poisson one-sided LRT example begins. |
| [50](<../Mastrantonio/slides/hypothesis testing.pdf#page=50>) | Poisson LRT, sufficient count sum and power function. |
| [51](<../Mastrantonio/slides/hypothesis testing.pdf#page=51>) | Calibrate discrete Poisson threshold; normal approximation for a two-sided alternative. |
| [52](<../Mastrantonio/slides/hypothesis testing.pdf#page=52>) | p-value definition, validity and rejection at a chosen significance level. |
| [53](<../Mastrantonio/slides/hypothesis testing.pdf#page=53>) | Tail-probability construction of valid p-values; one-sided normal example. |
| [54](<../Mastrantonio/slides/hypothesis testing.pdf#page=54>) | One-sided and two-sided p-values; absolute/squared statistics and two-tail formula. |
| [55](<../Mastrantonio/slides/hypothesis testing.pdf#page=55>) | Continuation note: multivariate-statistic p-values are more complex and not developed. |
| [56](<../Mastrantonio/slides/hypothesis testing.pdf#page=56>) | Interval estimator versus observed confidence interval; parameter is fixed. |
| [57](<../Mastrantonio/slides/hypothesis testing.pdf#page=57>) | Coverage probability and confidence coefficient (minimum coverage). |
| [58](<../Mastrantonio/slides/hypothesis testing.pdf#page=58>) | Coverage counterexample: an interval based on absolute observations. |
| [59](<../Mastrantonio/slides/hypothesis testing.pdf#page=59>) | Normal-variance confidence-interval problem. |
| [60](<../Mastrantonio/slides/hypothesis testing.pdf#page=60>) | Invert chi-square pivot bounds to obtain a variance interval. |
| [61](<../Mastrantonio/slides/hypothesis testing.pdf#page=61>) | Test/interval relationship and use of pivots. |
| [62](<../Mastrantonio/slides/hypothesis testing.pdf#page=62>) | Test inversion theorem: confidence sets and point-null acceptance regions. |
| [63](<../Mastrantonio/slides/hypothesis testing.pdf#page=63>) | Equal-tail versus shortest intervals for unimodal densities. |
| [64](<../Mastrantonio/slides/hypothesis testing.pdf#page=64>) | Reference statistics: one-sample Z, Student-t and normal-variance chi-square tests. |
| [65](<../Mastrantonio/slides/hypothesis testing.pdf#page=65>) | Reference statistics: proportions and two independent means with known variances. |
| [66](<../Mastrantonio/slides/hypothesis testing.pdf#page=66>) | Pooled two-sample Student-t statistic for unknown equal variances. |
| [67](<../Mastrantonio/slides/hypothesis testing.pdf#page=67>) | F statistic for a ratio of two normal-population variances. |
| [68](<../Mastrantonio/slides/hypothesis testing.pdf#page=68>) | Blank closing page; no additional topic. |

### MC — [Mastrantonio/slides/monte carlo short.pdf](<../Mastrantonio/slides/monte carlo short.pdf>) — 33 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Mastrantonio/slides/monte carlo short.pdf#page=1>) | Title: Monte Carlo Methods, version 1.0.0. |
| [2](<../Mastrantonio/slides/monte carlo short.pdf#page=2>) | Section divider: simulating with a computer. |
| [3](<../Mastrantonio/slides/monte carlo short.pdf#page=3>) | Pseudo-random numbers, deterministic seeds and reproducibility; R set.seed/runif. |
| [4](<../Mastrantonio/slides/monte carlo short.pdf#page=4>) | R r/d/p/q distribution functions and sample() for finite sets. |
| [5](<../Mastrantonio/slides/monte carlo short.pdf#page=5>) | Section divider: the Monte Carlo method. |
| [6](<../Mastrantonio/slides/monte carlo short.pdf#page=6>) | Expectations and indicator probabilities as simulation averages. |
| [7](<../Mastrantonio/slides/monte carlo short.pdf#page=7>) | LLN justification of Monte Carlo estimates; event-frequency interpretation. |
| [8](<../Mastrantonio/slides/monte carlo short.pdf#page=8>) | Example 1: probability that ten dice have a sum at least forty. |
| [9](<../Mastrantonio/slides/monte carlo short.pdf#page=9>) | Example 2: estimate pi using a uniform square and unit-circle indicator. |
| [10](<../Mastrantonio/slides/monte carlo short.pdf#page=10>) | Plots: random points in the square and running pi estimate. |
| [11](<../Mastrantonio/slides/monte carlo short.pdf#page=11>) | Example 3: birthday collisions; simulation and exact complement probability. |
| [12](<../Mastrantonio/slides/monte carlo short.pdf#page=12>) | Birthday-probability comparison plot as the class size changes. |
| [13](<../Mastrantonio/slides/monte carlo short.pdf#page=13>) | Monte Carlo variance, sample variance and standard error. |
| [14](<../Mastrantonio/slides/monte carlo short.pdf#page=14>) | CLT-based error intervals; inverse-square-root error rate and simulation-budget design. |
| [15](<../Mastrantonio/slides/monte carlo short.pdf#page=15>) | Exponential-tail probability example with simulated error bands. |
| [16](<../Mastrantonio/slides/monte carlo short.pdf#page=16>) | Empirical CDF as an average of indicators. |
| [17](<../Mastrantonio/slides/monte carlo short.pdf#page=17>) | Beta empirical-CDF comparison figure. |
| [18](<../Mastrantonio/slides/monte carlo short.pdf#page=18>) | R code generating empirical CDF comparisons. |
| [19](<../Mastrantonio/slides/monte carlo short.pdf#page=19>) | Empirical quantiles from sorted simulations; Beta quantile example. |
| [20](<../Mastrantonio/slides/monte carlo short.pdf#page=20>) | Section divider: simulating from a distribution. |
| [21](<../Mastrantonio/slides/monte carlo short.pdf#page=21>) | Inverse-transform theorem and proof for continuous strictly increasing CDFs. |
| [22](<../Mastrantonio/slides/monte carlo short.pdf#page=22>) | Exponential inverse-transform formula and simulation code. |
| [23](<../Mastrantonio/slides/monte carlo short.pdf#page=23>) | Inverse-transform exponential histogram versus theoretical density. |
| [24](<../Mastrantonio/slides/monte carlo short.pdf#page=24>) | Discrete simulation: Bernoulli event from a uniform threshold. |
| [25](<../Mastrantonio/slides/monte carlo short.pdf#page=25>) | Section divider: preview of statistics through Monte Carlo. |
| [26](<../Mastrantonio/slides/monte carlo short.pdf#page=26>) | Repeated-sample simulation workflow for later inference topics. |
| [27](<../Mastrantonio/slides/monte carlo short.pdf#page=27>) | CLT simulation: means of iid exponentials and normal approximation. |
| [28](<../Mastrantonio/slides/monte carlo short.pdf#page=28>) | CLT comparison histograms for n=1,5,30. |
| [29](<../Mastrantonio/slides/monte carlo short.pdf#page=29>) | Repeated-sampling coverage of a known-variance normal mean confidence interval. |
| [30](<../Mastrantonio/slides/monte carlo short.pdf#page=30>) | Plot of confidence intervals and those failing to cover the true mean. |
| [31](<../Mastrantonio/slides/monte carlo short.pdf#page=31>) | Estimate normal-test level and power by repeated simulation. |
| [32](<../Mastrantonio/slides/monte carlo short.pdf#page=32>) | Power curve: simulated rejection frequencies versus true mean. |
| [33](<../Mastrantonio/slides/monte carlo short.pdf#page=33>) | Summary: expectations, standard errors, empirical laws, inverse transforms and inference simulation. |

### Embedded lecture exercises

Embedded questions and worked examples are included in the page indexes above. Useful checkpoints: M1 p.11 has eight event-algebra items; M2 pp.8–11 has committee/birthday questions and solutions; M4 pp.9–10,14–16 has PDF/CDF construction; M6 pp.4,6,8,10 has transformation exercises; M7 p.4 has the order-statistic density; M8 pp.15–17,22,33–37 has moment/Chebyshev/covariance work; M9 p.23 asks for the independent Poisson-sum proof; M10 pp.9,16 has uniform/normal proof exercises; D pp.17–21 has four multivariate Gaussian exercises. PE and HT examples/proof tasks are identified on their individual pages.

| M11 page / item | Exercise name | Concepts and prerequisites |
| --- | --- | --- |
| 15 | Binomial rare-event limit | MGF/PMF convergence to Poisson; [M11 pp.14–15](<../Bibbona/empty slides/MMCS11.pdf#page=14>); [M9 pp.5–14,20–23](<../Bibbona/empty slides/MMCS9.pdf#page=5>) |
| 26 | Student t approaches a normal | Chi-square average tends to one; ratio and Slutsky; [M11 pp.21–26,31–32](<../Bibbona/empty slides/MMCS11.pdf#page=21>) |
| 28 / 1 | Shrinking uniform interval about two | Probability convergence from support containment; [M10 pp.3–9](<../Bibbona/empty slides/MMCS10.pdf#page=3>); [M11 pp.22–25](<../Bibbona/empty slides/MMCS11.pdf#page=22>) |
| 28 / 2 | Limit of exponential laws with changing rates | CDF convergence and parameter limit; [M10 pp.18–21](<../Bibbona/empty slides/MMCS10.pdf#page=18>); [M11 p.10](<../Bibbona/empty slides/MMCS11.pdf#page=10>) |
| 28 / 3 | Scale an exponential variable | Transformation of the rate; [M6 pp.5–7](<../Bibbona/empty slides/MMCS6.pdf#page=5>); [M10 pp.18–21](<../Bibbona/empty slides/MMCS10.pdf#page=18>) |
| 28 / 4 | Limit of a ratio of exponential and shrinking-uniform variables | Constant denominator limit and Slutsky; [M11 pp.18–24](<../Bibbona/empty slides/MMCS11.pdf#page=18>) |
| 28 / 5 | Normal laws with convergent parameters | Distributional convergence via CDF or MGF; [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>); [M11 pp.10,14](<../Bibbona/empty slides/MMCS11.pdf#page=10>) |
| 28 / 6 | Limit of a uniform sample maximum | Order-statistic CDF, consistency and convergence in probability; [M7 p.3](<../Bibbona/empty slides/MMCS7.pdf#page=3>); [SS p.17](<../Mastrantonio/slides/Sample statistics.pdf#page=17>); [M11 pp.22–25](<../Bibbona/empty slides/MMCS11.pdf#page=22>) |
| 28 / 7 | Scaled geometric wait tends to exponential | Discrete-to-continuous waiting-time limit; [M9 pp.15–19](<../Bibbona/empty slides/MMCS9.pdf#page=15>); [M10 pp.18–21](<../Bibbona/empty slides/MMCS10.pdf#page=18>); [M11 pp.10,14](<../Bibbona/empty slides/MMCS11.pdf#page=10>) |

## 3. Annotated material, supplementary sheets and class notes

These files add exercises, examples or annotation rather than new unnamed lecture decks. PDF pages that are image-only were inspected visually where needed; a blank text layer does not imply a blank page. Bibbona’s filenames `Set1.pdf` and `Set4.pdf` include annotations despite not saying “annotated”.

### [Slides/Set4.pdf](<../Slides/Set4.pdf>) — 5 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Slides/Set4.pdf#page=1>) | Continuous-variable exercises 1–5: uniform waiting; exponential comparison; nonlinear Gaussian power; normal measurement error; normal supplier mixture. |
| [2](<../Slides/Set4.pdf#page=2>) | Exercises 6–10, beginning: normal tolerances/conditional probabilities/quantiles; binomial counts of Gaussian outliers; exponential lifetimes. |
| [3](<../Slides/Set4.pdf#page=3>) | Exercise 10 conclusion and exercises 11–16: exponential memorylessness; geometric repeat time; expected diode current; lifetime mixtures; power-law density. |
| [4](<../Slides/Set4.pdf#page=4>) | Exercises 17–21, beginning: recovering Gaussian parameters; uniform/normal production mixture; binomial counts; piecewise/polynomial density and moments. |
| [5](<../Slides/Set4.pdf#page=5>) | Exercise 21 conclusion and exercise 22: affine mean/variance transformation; normalize a density by finding a support endpoint. |

### [Slides/Set3_solutions_selected_exercises.pdf](<../Slides/Set3_solutions_selected_exercises.pdf>) — 11 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Slides/Set3_solutions_selected_exercises.pdf#page=1>) | Selected-exercise list; worked Set3 exercise 12: binomial bonus count, reward intervals, and cumulative probabilities. |
| [2](<../Slides/Set3_solutions_selected_exercises.pdf#page=2>) | Set3 exercise 2(a,b): random-walk PMF; Bernoulli step indicators; binomial representation; parity constraint. |
| [3](<../Slides/Set3_solutions_selected_exercises.pdf#page=3>) | Set3 exercise 2(c): conditional path probability; exercise 4: lotto success probability and geometric mean waiting time. |
| [4](<../Slides/Set3_solutions_selected_exercises.pdf#page=4>) | Set3 exercise 9: binomial damaged-glass counts; total probability; Bayes for the factory. |
| [5](<../Slides/Set3_solutions_selected_exercises.pdf#page=5>) | Set3 exercise 5: blood-group Bernoulli indicators; binomial probability, mean, variance, and standard deviation. |
| [6](<../Slides/Set3_solutions_selected_exercises.pdf#page=6>) | Set3 exercise 8: binomial compliant-ECU counts and a second binomial model for defect-free weeks. |
| [7](<../Slides/Set3_solutions_selected_exercises.pdf#page=7>) | Set3 exercise 10: nested binomial models for defective items, affected packages, and batch acceptance. |
| [8](<../Slides/Set3_solutions_selected_exercises.pdf#page=8>) | Set3 exercise 13: k-out-of-n reliability, conditional independence, expected failures; exercise 14(a,b): binomial replacement rule. |
| [9](<../Slides/Set3_solutions_selected_exercises.pdf#page=9>) | Set3 exercise 14(c,d): geometric waiting time to the first replaced package. |
| [10](<../Slides/Set3_solutions_selected_exercises.pdf#page=10>) | Set3 exercise 19: fair/biased die mixture; PMF/CDF; expectation and variance. |
| [11](<../Slides/Set3_solutions_selected_exercises.pdf#page=11>) | Set3 exercise 22: distinguish physical balls with equal labels; equiprobable sample space; sum PMF; moments and interval events. |

### [Slides/algebra_not_sigma_algebra.pdf](<../Slides/algebra_not_sigma_algebra.pdf>) — 3 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Slides/algebra_not_sigma_algebra.pdf#page=1>) | Exercise statement and start of proof: algebra generated by half-open intervals; R, empty set, and finite unions. |
| [2](<../Slides/algebra_not_sigma_algebra.pdf#page=2>) | Complements, De Morgan's laws, finite intersections; start of a countable-union counterexample. |
| [3](<../Slides/algebra_not_sigma_algebra.pdf#page=3>) | Union of shrinking-right-endpoint intervals gives an open interval; failure of countable closure; algebra/σ-algebra summary. |

### [Annotated slides/Set1.pdf](<../Annotated slides/Set1.pdf>) — 10 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Annotated slides/Set1.pdf#page=1>) | Set1 exercises 1–7: product rule; permutations; constrained assignments; distinct/identical objects; repeated arrangements. |
| [2](<../Annotated slides/Set1.pdf#page=2>) | Exercises 8–16, beginning: combinations; committees; seating; password constraints; unions/complements of events. |
| [3](<../Annotated slides/Set1.pdf#page=3>) | Inserted handwritten solution to exercise 12: subtract forbidden invitation groups; split the together-or-neither cases. |
| [4](<../Annotated slides/Set1.pdf#page=4>) | Exercise 16 conclusion and exercises 17–24: independent dice colors; urns; tagging; sampled exam questions; hotels; balanced groups; three-event inclusion–exclusion. |
| [5](<../Annotated slides/Set1.pdf#page=5>) | Exercises 25–31: polygon vertices; birthdays; special ball; urn colors; Braille; shoe pairs; dice sums. |
| [6](<../Annotated slides/Set1.pdf#page=6>) | Exercises 32–39: committee complement; card unions; languages; nonuniform die; lottery events; disjointness; dice sums; increasing codes. |
| [7](<../Annotated slides/Set1.pdf#page=7>) | Exercises 40–45: Venn regions; occupancy; ordered sampling; grid paths; nonattacking rooks; minimum of dice. |
| [8](<../Annotated slides/Set1.pdf#page=8>) | Inserted handwritten solution to exercise 43: encode paths as up/right strings; binomial coefficients and symmetry. |
| [9](<../Annotated slides/Set1.pdf#page=9>) | Inserted handwritten solution to exercise 44: row/column restrictions and sequential counts for rooks. |
| [10](<../Annotated slides/Set1.pdf#page=10>) | Exercises 46–50: bridge deals; multinomial group allocation; distinguishable versus identical objects; stars-and-bars. Marked program-dependent in the source. |

### [Annotated slides/Set2 2.pdf](<../Annotated slides/Set2 2.pdf>) — 6 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Annotated slides/Set2 2.pdf#page=1>) | Set2 exercises 1–6, beginning: independent-system reliability; repeated dice; manufacturer mixture; coin Bayes; without-replacement draws; contracts. |
| [2](<../Annotated slides/Set2 2.pdf#page=2>) | Inserted worked solutions to exercises 3–4: total probability and Bayes for manufacturers and coin types. |
| [3](<../Annotated slides/Set2 2.pdf#page=3>) | Exercise 6 conclusion and exercises 7–12: contract conditioning; Monty Hall; urn transfer; guessed quiz; key searches; system reliability. |
| [4](<../Annotated slides/Set2 2.pdf#page=4>) | Exercises 13–19: transmission errors; card dealing; inverse Bayes; urn transfer; independent shots; admissions; sequential escape paths. |
| [5](<../Annotated slides/Set2 2.pdf#page=5>) | Exercises 20–26, beginning: supplier Bayes; births; diagnostic test; replacement versus no replacement; latent urn; aces; training course. |
| [6](<../Annotated slides/Set2 2.pdf#page=6>) | Exercise 26 conclusion and exercises 27–30: changing-urn chain rule; insurance mixtures; conditional independence of quality tests; urn mixtures with/without replacement. |

### [Annotated slides/Set3.pdf](<../Annotated slides/Set3.pdf>) — 8 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Annotated slides/Set3.pdf#page=1>) | Set3 exercises 1–6, beginning: binomial quiz; random walk; geometric/two-success waiting; lotto; inheritance; hypergeometric versus binomial cards. Handwritten model labels added. |
| [2](<../Annotated slides/Set3.pdf#page=2>) | Exercise 6 conclusion and exercises 7–9: binomial survey; limiting dispersion as p approaches endpoints; ECU quality; factory mixture. |
| [3](<../Annotated slides/Set3.pdf#page=3>) | Exercises 9 conclusion and 10–14: nested binomial sampling; two-part reliability; rewards; k-out-of-n system; screw-package replacement. |
| [4](<../Annotated slides/Set3.pdf#page=4>) | Exercises 14 conclusion and 15–20, beginning: weighted factory mixture; geometric waiting; hypergeometric survey; Poisson counts; mixed dice; Poisson mixture. |
| [5](<../Annotated slides/Set3.pdf#page=5>) | Inserted handwritten solution to exercise 19: fair/biased die mixture; PMF; expectation and second-moment method. |
| [6](<../Annotated slides/Set3.pdf#page=6>) | Exercise 20 conclusion and exercises 21–22: Poisson mixture; mobile-phone replacement binomial; sum of draws without replacement. Handwritten sample-space/PMF work added. |
| [7](<../Annotated slides/Set3.pdf#page=7>) | Inserted handwritten solution to exercise 20: condition a Poisson count on its random rate; marginalize; begin expectation calculation. |
| [8](<../Annotated slides/Set3.pdf#page=8>) | Exercise 20 continuation: conditional expectations and total expectation E[X]=E[E[X given rate]]. |

### [Annotated slides/Nota 9 ott 2025.pdf](<../Annotated slides/Nota 9 ott 2025.pdf>) — 1 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Annotated slides/Nota 9 ott 2025.pdf#page=1>) | Handwritten dice note: one-die PMF; two-dice-sum PMF; expectations 3.5 and 7; PMF plot. Connects MMCS4 p.4 and MMCS8 pp.3,11. |

### [Bibbona/exercises/Set1.pdf](<../Bibbona/exercises/Set1.pdf>) — 10 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Bibbona/exercises/Set1.pdf#page=1>) | Set1 exercises 1–7: product rule; permutations; constrained assignments; distinct/identical objects; repeated arrangements. |
| [2](<../Bibbona/exercises/Set1.pdf#page=2>) | Exercises 8–16, beginning: combinations; committees; seating; password constraints; unions/complements of events. |
| [3](<../Bibbona/exercises/Set1.pdf#page=3>) | Inserted handwritten solution to exercise 12: subtract forbidden invitation groups; split the together-or-neither cases. |
| [4](<../Bibbona/exercises/Set1.pdf#page=4>) | Exercise 16 conclusion and exercises 17–24: independent dice colors; urns; tagging; sampled exam questions; hotels; balanced groups; three-event inclusion–exclusion. |
| [5](<../Bibbona/exercises/Set1.pdf#page=5>) | Exercises 25–31: polygon vertices; birthdays; special ball; urn colors; Braille; shoe pairs; dice sums. |
| [6](<../Bibbona/exercises/Set1.pdf#page=6>) | Exercises 32–39: committee complement; card unions; languages; nonuniform die; lottery events; disjointness; dice sums; increasing codes. |
| [7](<../Bibbona/exercises/Set1.pdf#page=7>) | Exercises 40–45: Venn regions; occupancy; ordered sampling; grid paths; nonattacking rooks; minimum of dice. |
| [8](<../Bibbona/exercises/Set1.pdf#page=8>) | Inserted handwritten solution to exercise 43: encode paths as up/right strings; binomial coefficients and symmetry. |
| [9](<../Bibbona/exercises/Set1.pdf#page=9>) | Inserted handwritten solution to exercise 44: row/column restrictions and sequential counts for rooks. |
| [10](<../Bibbona/exercises/Set1.pdf#page=10>) | Exercises 46–50: bridge deals; multinomial group allocation; distinguishable versus identical objects; stars-and-bars. Marked program-dependent in the source. |

### [Bibbona/exercises/Set1_annotated.pdf](<../Bibbona/exercises/Set1_annotated.pdf>) — 10 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Bibbona/exercises/Set1_annotated.pdf#page=1>) | Set1 exercises 1–7: product rule; permutations; constrained assignments; distinct/identical objects; repeated arrangements. |
| [2](<../Bibbona/exercises/Set1_annotated.pdf#page=2>) | Exercises 8–16, beginning: combinations; committees; seating; password constraints; unions/complements of events. |
| [3](<../Bibbona/exercises/Set1_annotated.pdf#page=3>) | Inserted handwritten solution to exercise 12: subtract forbidden invitation groups; split the together-or-neither cases. |
| [4](<../Bibbona/exercises/Set1_annotated.pdf#page=4>) | Exercise 16 conclusion and exercises 17–24: independent dice colors; urns; tagging; sampled exam questions; hotels; balanced groups; three-event inclusion–exclusion. |
| [5](<../Bibbona/exercises/Set1_annotated.pdf#page=5>) | Exercises 25–31: polygon vertices; birthdays; special ball; urn colors; Braille; shoe pairs; dice sums. |
| [6](<../Bibbona/exercises/Set1_annotated.pdf#page=6>) | Exercises 32–39: committee complement; card unions; languages; nonuniform die; lottery events; disjointness; dice sums; increasing codes. |
| [7](<../Bibbona/exercises/Set1_annotated.pdf#page=7>) | Exercises 40–45: Venn regions; occupancy; ordered sampling; grid paths; nonattacking rooks; minimum of dice. |
| [8](<../Bibbona/exercises/Set1_annotated.pdf#page=8>) | Inserted handwritten solution to exercise 43: encode paths as up/right strings; binomial coefficients and symmetry. |
| [9](<../Bibbona/exercises/Set1_annotated.pdf#page=9>) | Inserted handwritten solution to exercise 44: row/column restrictions and sequential counts for rooks. |
| [10](<../Bibbona/exercises/Set1_annotated.pdf#page=10>) | Exercises 46–50: bridge deals; multinomial group allocation; distinguishable versus identical objects; stars-and-bars. Marked program-dependent in the source. |

### [Bibbona/exercises/Set3.pdf](<../Bibbona/exercises/Set3.pdf>) — 5 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Bibbona/exercises/Set3.pdf#page=1>) | Exercises 1–6: binomial guessing, Bernoulli random walk, geometric waits, genetic counts, replacement versus hypergeometric sampling. |
| [2](<../Bibbona/exercises/Set3.pdf#page=2>) | Exercises 6–9: hypergeometric/binomial comparison, survey count moments, nested shipment events, factory mixture begins. |
| [3](<../Bibbona/exercises/Set3.pdf#page=3>) | Exercises 9–14: factory mixture and Bayes; nested binomials; component reliability; reward count; geometric replacement wait begins. |
| [4](<../Bibbona/exercises/Set3.pdf#page=4>) | Exercises 14–20: geometric waiting; production mixtures; die waiting; hypergeometric poverty count; Poisson rates; dice mixtures; random-rate Poisson begins. |
| [5](<../Bibbona/exercises/Set3.pdf#page=5>) | Exercises 20–22: random-rate Poisson mixture and total expectation; replacement count; sum of sampled labels. |

### [Bibbona/exercises/Set4.pdf](<../Bibbona/exercises/Set4.pdf>) — 11 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Bibbona/exercises/Set4.pdf#page=1>) | Original continuous-variable sheet page 1: exercises 1–5, with notes. |
| [2](<../Bibbona/exercises/Set4.pdf#page=2>) | Worked exercise 1: uniform bus-arrival windows and waiting-time events. |
| [3](<../Bibbona/exercises/Set4.pdf#page=3>) | Worked exercise 2(a,b): uniform bus duration and conditional waiting probability. |
| [4](<../Bibbona/exercises/Set4.pdf#page=4>) | Worked exercise 2(c): exponential density and memorylessness; conditional-survival calculation begins. |
| [5](<../Bibbona/exercises/Set4.pdf#page=5>) | Exercise 2(c) conclusion; worked exercise 3: normal voltage, squared power, moments and tails. |
| [6](<../Bibbona/exercises/Set4.pdf#page=6>) | Exercise 3 normal-tail conclusion; exercise 4 begins: normal measurement error and standardization. |
| [7](<../Bibbona/exercises/Set4.pdf#page=7>) | Exercise 4 continuation: normal quantile determines the error standard deviation. |
| [8](<../Bibbona/exercises/Set4.pdf#page=8>) | Original sheet page 2: exercises 6–10, beginning; normal tolerances/quantiles/counts and exponential lifetimes. |
| [9](<../Bibbona/exercises/Set4.pdf#page=9>) | Original sheet page 3: exercise 10 conclusion and exercises 11–16; exponential memorylessness, waiting, expectations, mixtures and densities. |
| [10](<../Bibbona/exercises/Set4.pdf#page=10>) | Original sheet page 4: exercises 17–21, beginning; normal parameters, uniform/normal mixtures and polynomial densities. |
| [11](<../Bibbona/exercises/Set4.pdf#page=11>) | Original sheet page 5: exercise 21 conclusion and exercise 22; affine moments and normalization by support endpoint. |

### [Bibbona/exercises/exercises_continuous_rv_text.pdf](<../Bibbona/exercises/exercises_continuous_rv_text.pdf>) — 4 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Bibbona/exercises/exercises_continuous_rv_text.pdf#page=1>) | Seven printed proof exercises: normal affine laws/sums; competing exponential clocks; clock identity/time independence; gamma MGF/moments; exponential sum. Gamma-function notes. |
| [2](<../Bibbona/exercises/exercises_continuous_rv_text.pdf#page=2>) | Exercise 4 worked proof: probability that the first exponential clock is the minimum, using a joint-density integral. |
| [3](<../Bibbona/exercises/exercises_continuous_rv_text.pdf#page=3>) | Exercise 4 conclusion; exercise 5 proof of independence between winning clock and elapsed minimum time. |
| [4](<../Bibbona/exercises/exercises_continuous_rv_text.pdf#page=4>) | Exercise 6 gamma MGF/moments; exercise 7 sum of two iid exponentials is gamma, via MGF multiplication. |

### [Bibbona/exercises/algebra_not_sigma_algebra.pdf](<../Bibbona/exercises/algebra_not_sigma_algebra.pdf>) — 3 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Bibbona/exercises/algebra_not_sigma_algebra.pdf#page=1>) | Exercise statement and start of proof: algebra generated by half-open intervals; R, empty set, and finite unions. |
| [2](<../Bibbona/exercises/algebra_not_sigma_algebra.pdf#page=2>) | Complements, De Morgan's laws, finite intersections; start of a countable-union counterexample. |
| [3](<../Bibbona/exercises/algebra_not_sigma_algebra.pdf#page=3>) | Union of shrinking-right-endpoint intervals gives an open interval; failure of countable closure; algebra/σ-algebra summary. |

### [Mastrantonio/classes/october 9.pdf](<../Mastrantonio/classes/october 9.pdf>) — 7 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Mastrantonio/classes/october 9.pdf#page=1>) | Poisson simulation and plotting in R; title/date of the exported notebook. |
| [2](<../Mastrantonio/classes/october 9.pdf#page=2>) | Normal density plot; random seed; gamma expectation as an integral. |
| [3](<../Mastrantonio/classes/october 9.pdf#page=3>) | Simulate gamma observations, estimate their mean, and plot data/histogram. |
| [4](<../Mastrantonio/classes/october 9.pdf#page=4>) | Monte Carlo approximation of expectations and log-expectations; running sample means. |
| [5](<../Mastrantonio/classes/october 9.pdf#page=5>) | Repeated sample-mean paths stored in a simulation matrix. |
| [6](<../Mastrantonio/classes/october 9.pdf#page=6>) | Plot repeated running means; rewrite an integral as an expectation using a sampling density. |
| [7](<../Mastrantonio/classes/october 9.pdf#page=7>) | Monte Carlo integration of x on [0,1] under a Beta(1,1) proposal. |

## 4. Original exercise collections: names and updated lecture mapping

The original 169 numbered entries are retained here. The lecture references now point to the retained clean Bibbona files; continuous-model, convergence and inference questions have additional lecture support. E-codes are interpreted using the updated status table, not the former missing-material status.

### Elementary probability and combinatorics

Source: [Exercises/Set1.pdf](<../Exercises/Set1.pdf>).

50 exercises. Same numbered sheet in Annotated slides/Set1.pdf, Bibbona/exercises/Set1.pdf and Bibbona/exercises/Set1_annotated.pdf; annotation pagination differs from the seven-page clean original. Program-dependent markers on 46–50 are retained without assuming exam eligibility.

| Original item | PDF page(s) | Descriptive name | Concepts used | Lecture pages / support |
| --- | --- | --- | --- | --- |
| 1 | [1](<../Exercises/Set1.pdf#page=1>) | Licence plates, with and without repeated characters | Product rule; independent position choices; ordered selections without repetition. | [M2 pp.3,5](<../Bibbona/empty slides/MMCS2.pdf#page=3>) |
| 2 | [1](<../Exercises/Set1.pdf#page=1>) | Four die-roll outcome sequences | Product rule; ordered outcomes with repetition; distinguish sequences from sums. | [M2 pp.2–3](<../Bibbona/empty slides/MMCS2.pdf#page=2>) |
| 3 | [1](<../Exercises/Set1.pdf#page=1>) | Assign twenty workers to twenty jobs | One-to-one assignments; permutations of distinguishable objects. | [M2 p.5](<../Bibbona/empty slides/MMCS2.pdf#page=5>) |
| 4 | [1](<../Exercises/Set1.pdf#page=1>) | Four musicians and four instruments | Permutations; constraints on allowed assignments; count restricted cases. | [M2 pp.3,5](<../Bibbona/empty slides/MMCS2.pdf#page=3>) |
| 5 | [1](<../Exercises/Set1.pdf#page=1>) | Distribute four different books to seven children | Functions/assignments with repetition versus injective ordered assignments. | [M2 pp.3,5](<../Bibbona/empty slides/MMCS2.pdf#page=3>) |
| 6 | [1](<../Exercises/Set1.pdf#page=1>) | Arrange colored wooden blocks | Repeated-object permutations; divide by factorials for indistinguishable colors (E01). | [M2 pp.5,7](<../Bibbona/empty slides/MMCS2.pdf#page=5>); selected Set1 solutions p.1 |
| 7 | [1](<../Exercises/Set1.pdf#page=1>) | Present five distinct awards to students | Product rule versus ordered selections; whether multiple awards may go to one person. | [M2 pp.3,5](<../Bibbona/empty slides/MMCS2.pdf#page=3>) |
| 8 | [2](<../Exercises/Set1.pdf#page=2>) | Handshakes among twenty people | Unordered pairs; combinations; avoid counting each pair twice. | [M2 p.7](<../Bibbona/empty slides/MMCS2.pdf#page=7>) |
| 9 | [2](<../Exercises/Set1.pdf#page=2>) | Select and pair dancers | Choose two subsets, then count bijections between the chosen groups. | [M2 pp.3,5,7](<../Bibbona/empty slides/MMCS2.pdf#page=3>) |
| 10 | [2](<../Exercises/Set1.pdf#page=2>) | Seven gifts with at most one per child | Ordered selection/injective assignment of distinct gifts to children. | [M2 p.5](<../Bibbona/empty slides/MMCS2.pdf#page=5>) |
| 11 | [2](<../Exercises/Set1.pdf#page=2>) | Committee with political-party quotas | Product of combinations for disjoint categories. | [M2 pp.7–9](<../Bibbona/empty slides/MMCS2.pdf#page=7>) |
| 12 | [2](<../Exercises/Set1.pdf#page=2>) | Invite enemies or friends who attend together | Restricted combinations; subtract forbidden groups; split together-or-neither cases. | [M2 p.7](<../Bibbona/empty slides/MMCS2.pdf#page=7>); Annotated Set1 p.3 |
| 13 | [2](<../Exercises/Set1.pdf#page=2>) | Carlo and Francesca: bar and round-table seating | Linear/circular arrangements; adjacency probability; rotational/reflection equivalence specified by source (E01). | [M2 pp.5–6](<../Bibbona/empty slides/MMCS2.pdf#page=5>); selected Set1 solutions pp.22–23 |
| 14 | [2](<../Exercises/Set1.pdf#page=2>) | Passwords with minimum digits and letters | Choose characters by category; sum over allowed digit counts; permute selected characters. | [M2 pp.3,5,7](<../Bibbona/empty slides/MMCS2.pdf#page=3>); selected Set1 solutions pp.3–4 |
| 15 | [2](<../Exercises/Set1.pdf#page=2>) | Rings and necklaces | Union, intersection, complement, and two-event inclusion–exclusion. | [M1 pp.8–9,13](<../Bibbona/empty slides/MMCS1.pdf#page=8>) |
| 16 | [2–3](<../Exercises/Set1.pdf#page=2>) | Cigarette and cigar smokers | Complement of a union; one event excluding its intersection with another. | [M1 pp.13,15](<../Bibbona/empty slides/MMCS1.pdf#page=13>) |
| 17 | [3](<../Exercises/Set1.pdf#page=3>) | Two colored dice match | Disjoint color cases; product probabilities for independent dice; unequal color probabilities. | [M1 p.12](<../Bibbona/empty slides/MMCS1.pdf#page=12>); [M3 pp.15–16](<../Bibbona/empty slides/MMCS3.pdf#page=15>); selected Set1 solutions p.24 |
| 18 | [3](<../Exercises/Set1.pdf#page=3>) | Three balls with the same or different colors | Sampling without replacement; combinations by category; disjoint-case sum; hypergeometric-style counting. | [M2 pp.4,7–9](<../Bibbona/empty slides/MMCS2.pdf#page=4>); [M9 p.24](<../Bibbona/empty slides/MMCS9.pdf#page=24>) |
| 19 | [3](<../Exercises/Set1.pdf#page=3>) | Recapture tagged elks | Hypergeometric model for tagged animals in a fixed sample without replacement. | [M9 p.24](<../Bibbona/empty slides/MMCS9.pdf#page=24>); [M2 p.7](<../Bibbona/empty slides/MMCS2.pdf#page=7>) |
| 20 | [3](<../Exercises/Set1.pdf#page=3>) | Exam samples from prepared problems | Hypergeometric count of familiar questions; exact/all and at-least thresholds. | [M9 p.24](<../Bibbona/empty slides/MMCS9.pdf#page=24>); selected Set1 solutions p.7 |
| 21 | [3](<../Exercises/Set1.pdf#page=3>) | Infer the drawer size from red-sock probability | Combination ratio; unordered pair sampling without replacement; solve a probability equation. | [M2 pp.2,7](<../Bibbona/empty slides/MMCS2.pdf#page=2>); [M9 p.24](<../Bibbona/empty slides/MMCS9.pdf#page=24>) |
| 22 | [3](<../Exercises/Set1.pdf#page=3>) | Three guests choose different hotels | Equiprobable ordered assignments; product rule; count injective assignments. | [M2 pp.2–5](<../Bibbona/empty slides/MMCS2.pdf#page=2>) |
| 23 | [3](<../Exercises/Set1.pdf#page=3>) | Split men and women into balanced groups | Combination ratio for a group sample; hypergeometric balance constraint. | [M2 pp.7–9](<../Bibbona/empty slides/MMCS2.pdf#page=7>); [M9 p.24](<../Bibbona/empty slides/MMCS9.pdf#page=24>) |
| 24 | [3–4](<../Exercises/Set1.pdf#page=3>) | Read zero, one, or several newspapers | Three-event inclusion–exclusion; Venn regions; exactly-one counts; complement. | [M1 pp.8,13](<../Bibbona/empty slides/MMCS1.pdf#page=8>); selected Set1 solutions p.5 develops the three-event extension |
| 25 | [4](<../Exercises/Set1.pdf#page=4>) | Choose nonconsecutive polygon vertices | Unordered pairs; count/subtract adjacent pairs; symmetry. | [M2 pp.2,7](<../Bibbona/empty slides/MMCS2.pdf#page=2>); selected Set1 solutions p.13 |
| 26 | [4](<../Exercises/Set1.pdf#page=4>) | Shared birthdays | Complement of all-distinct outcomes; product rule with/without repeated birthday values. | [M2 pp.10–11](<../Bibbona/empty slides/MMCS2.pdf#page=10>) |
| 27 | [4](<../Exercises/Set1.pdf#page=4>) | Include a special ball in a sample | Symmetry or combinations; sampling without replacement; union over possible draw positions. | [M2 pp.2,5,7](<../Bibbona/empty slides/MMCS2.pdf#page=2>); selected Set1 solutions p.11 |
| 28 | [4](<../Exercises/Set1.pdf#page=4>) | One white and two black balls | Hypergeometric probability; product of category combinations over total combinations. | [M2 pp.7–9](<../Bibbona/empty slides/MMCS2.pdf#page=7>); [M9 p.24](<../Bibbona/empty slides/MMCS9.pdf#page=24>) |
| 29 | [4](<../Exercises/Set1.pdf#page=4>) | Braille patterns and rectangular dot sets | Binary choices; exclude empty pattern; choose four positions; count geometric subsets. | [M2 pp.2–3,7](<../Bibbona/empty slides/MMCS2.pdf#page=2>) |
| 30 | [4](<../Exercises/Set1.pdf#page=4>) | Complete pairs among four selected shoes | Constrained combination counting; distinguish complete pairs from single shoes; complement for at least one pair. | [M2 pp.3,7](<../Bibbona/empty slides/MMCS2.pdf#page=3>); [M1 p.13](<../Bibbona/empty slides/MMCS1.pdf#page=13>); selected Set1 solutions p.14 |
| 31 | [4](<../Exercises/Set1.pdf#page=4>) | Two- and three-dice sums | Ordered equiprobable outcomes; enumerate favorable tuples; induced distribution of a sum. | [M2 pp.2–3](<../Bibbona/empty slides/MMCS2.pdf#page=2>); [M4 pp.4,10](<../Bibbona/empty slides/MMCS4.pdf#page=4>) |
| 32 | [5](<../Exercises/Set1.pdf#page=5>) | Committee containing a mathematician | Combination ratio; at-least-one event by complement; hypergeometric interpretation. | [M1 p.13](<../Bibbona/empty slides/MMCS1.pdf#page=13>); [M2 pp.7–9](<../Bibbona/empty slides/MMCS2.pdf#page=7>); [M9 p.24](<../Bibbona/empty slides/MMCS9.pdf#page=24>) |
| 33 | [5](<../Exercises/Set1.pdf#page=5>) | Club face card versus club or face card | Intersection versus union; count overlap once; inclusion–exclusion. | [M1 pp.7–9,13](<../Bibbona/empty slides/MMCS1.pdf#page=7>); [M2 p.2](<../Bibbona/empty slides/MMCS2.pdf#page=2>) |
| 34 | [5](<../Exercises/Set1.pdf#page=5>) | Speak neither English nor Spanish | Complement of a union and inclusion–exclusion. | [M1 pp.13,15](<../Bibbona/empty slides/MMCS1.pdf#page=13>) |
| 35 | [5](<../Exercises/Set1.pdf#page=5>) | A nonuniform die | Normalize unequal elementary probabilities; probability space; sum masses over events. | [M1 pp.12–14](<../Bibbona/empty slides/MMCS1.pdf#page=12>); [M4 pp.7–8](<../Bibbona/empty slides/MMCS4.pdf#page=7>); expanded lecture coverage: [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>) |
| 36 | [5](<../Exercises/Set1.pdf#page=5>) | Lottery prize liked by Laura or Mark | Exactly one versus at least one versus neither; set differences and overlaps. | [M1 pp.8–9,13](<../Bibbona/empty slides/MMCS1.pdf#page=8>) |
| 37 | [5](<../Exercises/Set1.pdf#page=5>) | Probability bound for disjoint events | Set inclusion A⊆B-complement; monotonicity of probability; disjointness. | [M1 pp.8–9,12–13](<../Bibbona/empty slides/MMCS1.pdf#page=8>); [M3 p.16](<../Bibbona/empty slides/MMCS3.pdf#page=16>) |
| 38 | [5](<../Exercises/Set1.pdf#page=5>) | Soft four in a dice game | Translate a verbal condition into ordered outcomes; compare event subsets. | [M2 pp.2–3](<../Bibbona/empty slides/MMCS2.pdf#page=2>); [M4 p.4](<../Bibbona/empty slides/MMCS4.pdf#page=4>) |
| 39 | [5](<../Exercises/Set1.pdf#page=5>) | Distinct and increasing safe-code digits | Ordered selections for distinct digits; combinations for strictly increasing digits; equal-likelihood ratio. | [M2 pp.2,5,7](<../Bibbona/empty slides/MMCS2.pdf#page=2>) |
| 40 | [6](<../Exercises/Set1.pdf#page=6>) | Instrument, sport, and language activities | Three-event Venn regions; subtract overlaps; add the triple intersection where needed. | [M1 pp.8,13](<../Bibbona/empty slides/MMCS1.pdf#page=8>); Set1 24 as a three-event worked model |
| 41 | [6](<../Exercises/Set1.pdf#page=6>) | Occupied cells include a designated subset | Unordered subset sample space; force specified occupied cells, choose remaining cells freely. | [M2 pp.2,7](<../Bibbona/empty slides/MMCS2.pdf#page=2>); selected Set1 solutions p.18 |
| 42 | [6](<../Exercises/Set1.pdf#page=6>) | Red draws at specified positions | Ordered sampling without replacement; sample-space size; symmetry; joint probabilities; distinguish i=j from i≠j. | [M2 p.5](<../Bibbona/empty slides/MMCS2.pdf#page=5>); [M3 pp.2,21](<../Bibbona/empty slides/MMCS3.pdf#page=2>); selected Set1 solutions pp.16–17 |
| 43 | [6](<../Exercises/Set1.pdf#page=6>) | Monotone grid paths through a point | Encode paths as up/right strings; choose step positions; multiply counts for the two path segments. | [M2 pp.3,7](<../Bibbona/empty slides/MMCS2.pdf#page=3>); Annotated Set1 p.8; selected Set1 solutions p.19 |
| 44 | [6](<../Exercises/Set1.pdf#page=6>) | Place eight nonattacking rooks | Restricted row/column assignments; ordered versus unordered placements; matching permutations. | [M2 pp.2–5,7](<../Bibbona/empty slides/MMCS2.pdf#page=2>); Annotated Set1 p.9; selected Set1 solutions p.15 |
| 45 | [6](<../Exercises/Set1.pdf#page=6>) | Minimum of three dice | Minimum survival event requires every die above a threshold; independence; complements. | [M7 p.2](<../Bibbona/empty slides/MMCS7.pdf#page=2>); [M3 p.21](<../Bibbona/empty slides/MMCS3.pdf#page=21>); [M4 p.8](<../Bibbona/empty slides/MMCS4.pdf#page=8>) |
| 46 | [7](<../Exercises/Set1.pdf#page=7>) | Deal a bridge hand to four players | Multinomial allocation of distinguishable cards to labeled groups of fixed sizes (E01). | [M2 pp.5,7](<../Bibbona/empty slides/MMCS2.pdf#page=5>); Set1 p.7 |
| 47 | [7](<../Exercises/Set1.pdf#page=7>) | Split people into committees of sizes 3, 4, 5 | Multinomial coefficient; successive combinations; group labels/sizes (E01). | [M2 pp.5,7](<../Bibbona/empty slides/MMCS2.pdf#page=5>); selected Set1 solutions p.3 |
| 48 | [7](<../Exercises/Set1.pdf#page=7>) | Assign eight teachers to four schools | Product rule with unrestricted counts; multinomial coefficient for equal-sized allocations (E01). | [M2 pp.3,5,7](<../Bibbona/empty slides/MMCS2.pdf#page=3>); Set1 p.7 |
| 49 | [7](<../Exercises/Set1.pdf#page=7>) | Distribute identical blackboards | Stars-and-bars; weak versus positive integer compositions; minimum-one constraints (E01). | selected Set1 solutions p.20; M2 provides counting foundations |
| 50 | [7](<../Exercises/Set1.pdf#page=7>) | Counts of fish by species | Stars-and-bars; fix or lower-bound one species count; distinguish count vectors from ordered catches (E01). | selected Set1 solutions p.21; M2 provides counting foundations |

### Conditional probability and independence

Source: [Exercises/Set2.pdf](<../Exercises/Set2.pdf>).

30 exercises. Annotated counterpart: [Annotated slides/Set2 2.pdf](<../Annotated slides/Set2 2.pdf>).

| Original item | PDF page(s) | Descriptive name | Concepts used | Lecture pages / support |
| --- | --- | --- | --- | --- |
| 1 | [1](<../Exercises/Set2.pdf#page=1>) | Parallel relay network with a series branch | Series intersections; parallel union via complement; independent component events. | [M1 p.13](<../Bibbona/empty slides/MMCS1.pdf#page=13>); [M3 pp.15–16,21](<../Bibbona/empty slides/MMCS3.pdf#page=15>) |
| 2 | [1](<../Exercises/Set2.pdf#page=1>) | Obtain dice sum five before sum seven | Independent repeated trials; first decisive outcome; sum disjoint stopping-time cases; geometric series. | [M3 pp.15,21](<../Bibbona/empty slides/MMCS3.pdf#page=15>); [M9 pp.15–16](<../Bibbona/empty slides/MMCS9.pdf#page=15>) |
| 3 | [1](<../Exercises/Set2.pdf#page=1>) | Infer the manufacturer of a defective item | Partition by manufacturer; total defect probability; Bayes posterior. | [M3 pp.7–14](<../Bibbona/empty slides/MMCS3.pdf#page=7>); Annotated Set2 p.2 |
| 4 | [1](<../Exercises/Set2.pdf#page=1>) | Fair, two-headed, or two-tailed coin | Mixture probability of heads; Bayes update on coin identity. | [M3 pp.7–14](<../Bibbona/empty slides/MMCS3.pdf#page=7>); Annotated Set2 p.2 |
| 5 | [1](<../Exercises/Set2.pdf#page=1>) | Three white draws and the third ball's color | Chain rule without replacement; marginal symmetry of an individual draw. | [M2 pp.4,7](<../Bibbona/empty slides/MMCS2.pdf#page=4>); [M3 p.21](<../Bibbona/empty slides/MMCS3.pdf#page=21>) |
| 6 | [1–2](<../Exercises/Set2.pdf#page=1>) | Furniture and computer contracts | Joint/conditional probabilities; partition by furniture sale; total probability; exactly one; Bayes. | [M1 p.13](<../Bibbona/empty slides/MMCS1.pdf#page=13>); [M3 pp.2–14](<../Bibbona/empty slides/MMCS3.pdf#page=2>) |
| 7 | [2](<../Exercises/Set2.pdf#page=2>) | Monty Hall: switch or stay | Conditional probability with an informed host; distinguish observed information from random elimination. | [M3 pp.4,11,20](<../Bibbona/empty slides/MMCS3.pdf#page=4>) |
| 8 | [2](<../Exercises/Set2.pdf#page=2>) | Transfer a ball, then observe white | Condition on transferred color; total probability in the updated urn; Bayes. | [M3 pp.7–14,21](<../Bibbona/empty slides/MMCS3.pdf#page=7>) |
| 9 | [2](<../Exercises/Set2.pdf#page=2>) | Guess five multiple-choice questions | Independent success/failure sequences; binomial tail; complement for none/at least one correct. | [M3 p.21](<../Bibbona/empty slides/MMCS3.pdf#page=21>); [M9 pp.5–10](<../Bibbona/empty slides/MMCS9.pdf#page=5>) |
| 10 | [2](<../Exercises/Set2.pdf#page=2>) | Find a key while discarding tested keys | Chain rule without replacement; symmetry of the successful key's position; not geometric. | [M2 p.5](<../Bibbona/empty slides/MMCS2.pdf#page=5>); [M3 p.21](<../Bibbona/empty slides/MMCS3.pdf#page=21>) |
| 11 | [2](<../Exercises/Set2.pdf#page=2>) | Find a key with versus without replacement | Changing conditional probabilities versus iid trials; geometric model only with replacement. | [M3 pp.15,21](<../Bibbona/empty slides/MMCS3.pdf#page=15>); [M9 pp.15–18](<../Bibbona/empty slides/MMCS9.pdf#page=15>) |
| 12 | [2](<../Exercises/Set2.pdf#page=2>) | Series of two parallel subsystems | Independent reliability events; condition on failed component; reverse conditioning by Bayes. | [M1 p.13](<../Bibbona/empty slides/MMCS1.pdf#page=13>); [M3 pp.4,11,15,21](<../Bibbona/empty slides/MMCS3.pdf#page=4>) |
| 13 | [3](<../Exercises/Set2.pdf#page=3>) | Binary-channel transmission errors | Sent/received joint events; total probability; inverse conditional errors; Bayes. | [M3 pp.2–14](<../Bibbona/empty slides/MMCS3.pdf#page=2>) |
| 14 | [3](<../Exercises/Set2.pdf#page=3>) | Deal one ace to each bridge player | Conditional sequential placement or favorable-deal counting; without replacement. | [M2 pp.5,7](<../Bibbona/empty slides/MMCS2.pdf#page=5>); [M3 p.21](<../Bibbona/empty slides/MMCS3.pdf#page=21>) |
| 15 | [3](<../Exercises/Set2.pdf#page=3>) | Recover a company's defect rate from a posterior | Rearrange Bayes/total-probability equations; prior source probabilities versus posterior probabilities. | [M3 pp.7–14](<../Bibbona/empty slides/MMCS3.pdf#page=7>) |
| 16 | [3](<../Exercises/Set2.pdf#page=3>) | Randomly choose an urn, then transfer a ball | Multi-stage event tree; condition on initial urn; changing composition; sum disjoint paths. | [M3 pp.7–8,21](<../Bibbona/empty slides/MMCS3.pdf#page=7>) |
| 17 | [3](<../Exercises/Set2.pdf#page=3>) | At least one target hit in two shots | Independent repetitions; complement of both misses. | [M1 p.13](<../Bibbona/empty slides/MMCS1.pdf#page=13>); [M3 pp.15,21](<../Bibbona/empty slides/MMCS3.pdf#page=15>) |
| 18 | [3](<../Exercises/Set2.pdf#page=3>) | Admissions to Oxford and Stanford | Inclusion–exclusion and complement; conditional probability from a known intersection. | [M1 p.13](<../Bibbona/empty slides/MMCS1.pdf#page=13>); [M3 pp.2,4](<../Bibbona/empty slides/MMCS3.pdf#page=2>) |
| 19 | [3](<../Exercises/Set2.pdf#page=3>) | Escape through three doors within four hours | Dice-sum probabilities; partition by first door; conditional remaining-door choices; admissible path enumeration. | [M2 pp.2–3](<../Bibbona/empty slides/MMCS2.pdf#page=2>); [M3 pp.7–8,21](<../Bibbona/empty slides/MMCS3.pdf#page=7>); [M4 p.4](<../Bibbona/empty slides/MMCS4.pdf#page=4>) |
| 20 | [4](<../Exercises/Set2.pdf#page=4>) | Infer a failed transistor's supplier | Total probability of failure; Bayes posterior on supplier. | [M3 pp.7–14](<../Bibbona/empty slides/MMCS3.pdf#page=7>) |
| 21 | [4](<../Exercises/Set2.pdf#page=4>) | Survival with versus without Cesarean delivery | Total-probability equation; recover an unknown conditional probability. | [M3 pp.7–8](<../Bibbona/empty slides/MMCS3.pdf#page=7>) |
| 22 | [4](<../Exercises/Set2.pdf#page=4>) | Recover diagnostic-test sensitivity | Bayes reversed; distinguish positivity, disease prevalence, and disease-given-positive. | [M3 pp.11–14](<../Bibbona/empty slides/MMCS3.pdf#page=11>) |
| 23 | [4](<../Exercises/Set2.pdf#page=4>) | Defective batteries with/without replacement | Hypergeometric/conditional sampling without replacement; independent trials with replacement; complement. | [M2 p.7](<../Bibbona/empty slides/MMCS2.pdf#page=7>); [M3 pp.15,21](<../Bibbona/empty slides/MMCS3.pdf#page=15>); [M9 pp.5–8,24](<../Bibbona/empty slides/MMCS9.pdf#page=5>) |
| 24 | [4](<../Exercises/Set2.pdf#page=4>) | A latent urn selected by a biased coin | Mixture probabilities; draws conditionally independent given the urn; posterior predictive probability; Bayes after two white draws. | [M3 pp.7–15,21](<../Bibbona/empty slides/MMCS3.pdf#page=7>); selected Set2 solutions p.5 |
| 25 | [4](<../Exercises/Set2.pdf#page=4>) | Two aces and the second-card marginal | Joint probability; conditional probability without replacement; symmetry/marginalization. | [M3 pp.2,4,7,21](<../Bibbona/empty slides/MMCS3.pdf#page=2>) |
| 26 | [4–5](<../Exercises/Set2.pdf#page=4>) | Training course and later income increase | Total probability over course attendance; Bayes after observed improvement. | [M3 pp.7–14](<../Bibbona/empty slides/MMCS3.pdf#page=7>) |
| 27 | [5](<../Exercises/Set2.pdf#page=5>) | Reinforced urn sequence BWWB | Chain rule with changing urn counts; conditional probabilities at each stage; no iid assumption. | [M3 p.21](<../Bibbona/empty slides/MMCS3.pdf#page=21>); selected Set2 solutions p.2 |
| 28 | [5](<../Exercises/Set2.pdf#page=5>) | New versus old policyholders | Mixture of risk classes; independence within a fixed class across years; Bayes by class. | [M3 pp.7–15,18,21](<../Bibbona/empty slides/MMCS3.pdf#page=7>) |
| 29 | [5](<../Exercises/Set2.pdf#page=5>) | Two quality tests conditional on true quality | Conditional independence; false rejection by union/complement; false acceptance by intersection. | [M1 p.13](<../Bibbona/empty slides/MMCS1.pdf#page=13>); [M3 pp.15,21](<../Bibbona/empty slides/MMCS3.pdf#page=15>); selected Set2 solutions p.6 |
| 30 | [5](<../Exercises/Set2.pdf#page=5>) | Pick an urn and draw two colors | Total probability across urns; within-urn ordered events; with/without replacement. The wording of part (b) and printed answers do not agree; check whether joint or posterior probability is intended. | [M2 pp.4,7](<../Bibbona/empty slides/MMCS2.pdf#page=4>); [M3 pp.2–14,21](<../Bibbona/empty slides/MMCS3.pdf#page=2>) |

### Discrete random variables

Source: [Exercises/Set3.pdf](<../Exercises/Set3.pdf>).

22 exercises. The clean Bibbona/exercises/Set3.pdf is identical to Exercises/Set3.pdf. Annotated counterpart and selected solutions are indexed separately.

| Original item | PDF page(s) | Descriptive name | Concepts used | Lecture pages / support |
| --- | --- | --- | --- | --- |
| 1 | [1](<../Exercises/Set3.pdf#page=1>) | Correct answers from random guessing | Binomial count; at-least-four tail; binomial mean and variance. | [M9 pp.5–10](<../Bibbona/empty slides/MMCS9.pdf#page=5>); [M4 p.8](<../Bibbona/empty slides/MMCS4.pdf#page=8>) |
| 2 | [1](<../Exercises/Set3.pdf#page=1>) | Symmetric random walk | Sum/transform of Bernoulli steps; binomial forward-step count; parity support; conditional path probability. | [M4 p.7](<../Bibbona/empty slides/MMCS4.pdf#page=7>); [M6 p.2](<../Bibbona/empty slides/MMCS6.pdf#page=2>); [M9 pp.5–10](<../Bibbona/empty slides/MMCS9.pdf#page=5>); [M3 p.4](<../Bibbona/empty slides/MMCS3.pdf#page=4>) |
| 3 | [1](<../Exercises/Set3.pdf#page=1>) | Search for one or two correct keys with replacement | Geometric first-success time; waiting for two distinct required successes; partition by which success occurs first (E09). | [M9 pp.15–18](<../Bibbona/empty slides/MMCS9.pdf#page=15>); [M3 p.21](<../Bibbona/empty slides/MMCS3.pdf#page=21>) |
| 4 | [1](<../Exercises/Set3.pdf#page=1>) | Bet on an overdue lotto number | Independence across weeks; fixed one-week success probability; geometric mean waiting time; avoid gambler's fallacy. | [M2 p.7](<../Bibbona/empty slides/MMCS2.pdf#page=7>); [M3 p.15](<../Bibbona/empty slides/MMCS3.pdf#page=15>); [M9 pp.15–18](<../Bibbona/empty slides/MMCS9.pdf#page=15>) |
| 5 | [1](<../Exercises/Set3.pdf#page=1>) | Children with blood group O | Bernoulli inheritance indicators; binomial count; PMF, mean, standard deviation. | [M9 pp.3–10](<../Bibbona/empty slides/MMCS9.pdf#page=3>); [M8 p.19](<../Bibbona/empty slides/MMCS8.pdf#page=19>) |
| 6 | [1–2](<../Exercises/Set3.pdf#page=1>) | Red cards with versus without replacement | Hypergeometric count without replacement; binomial count after replacing/shuffling; independence criterion. | [M9 pp.5–10,24](<../Bibbona/empty slides/MMCS9.pdf#page=5>); [M3 p.15](<../Bibbona/empty slides/MMCS3.pdf#page=15>) |
| 7 | [2](<../Exercises/Set3.pdf#page=2>) | Completed telephone questionnaires | Binomial PMF/CDF; expectation; standard deviation; dispersion as success probability tends to 0 or 1. | [M9 pp.8–10](<../Bibbona/empty slides/MMCS9.pdf#page=8>); [M8 p.19](<../Bibbona/empty slides/MMCS8.pdf#page=19>) |
| 8 | [2](<../Exercises/Set3.pdf#page=2>) | Noncompliant ECUs across shipments | Binomial defect count; complements/tails; independent weeks; second Bernoulli/binomial model for defect-free shipments. | [M9 pp.5–10](<../Bibbona/empty slides/MMCS9.pdf#page=5>); [M1 p.13](<../Bibbona/empty slides/MMCS1.pdf#page=13>); [M3 p.21](<../Bibbona/empty slides/MMCS3.pdf#page=21>) |
| 9 | [2–3](<../Exercises/Set3.pdf#page=2>) | Damaged glasses from two factories | Conditional binomial counts; total probability of any damage; Bayes for factory identity. | [M9 pp.5–10](<../Bibbona/empty slides/MMCS9.pdf#page=5>); [M3 pp.7–14](<../Bibbona/empty slides/MMCS3.pdf#page=7>) |
| 10 | [3](<../Exercises/Set3.pdf#page=3>) | Accept or reject packages and batches | Nested binomials: defects within one box; number of affected boxes; total defects in 100 items. | [M9 pp.5–10,14](<../Bibbona/empty slides/MMCS9.pdf#page=5>); selected Set3 solutions p.7 |
| 11 | [3](<../Exercises/Set3.pdf#page=3>) | Devices needing both components | Independent series-system reliability; binomial count of working devices; tail as a finite sum. | [M3 pp.15,21](<../Bibbona/empty slides/MMCS3.pdf#page=15>); [M9 pp.5–10](<../Bibbona/empty slides/MMCS9.pdf#page=5>) |
| 12 | [3](<../Exercises/Set3.pdf#page=3>) | Bonus stickers and free potato chips | Binomial bonus count; PMF; translate rewards into integer intervals and CDF events. | [M9 pp.5–10](<../Bibbona/empty slides/MMCS9.pdf#page=5>); [M4 p.8](<../Bibbona/empty slides/MMCS4.pdf#page=8>) |
| 13 | [3](<../Exercises/Set3.pdf#page=3>) | Six-out-of-ten system | Binomial reliability threshold; conditional independence of a component and other components; expected failures. | [M9 pp.5–10](<../Bibbona/empty slides/MMCS9.pdf#page=5>); [M3 pp.15,21](<../Bibbona/empty slides/MMCS3.pdf#page=15>); [M8 p.12](<../Bibbona/empty slides/MMCS8.pdf#page=12>) |
| 14 | [3–4](<../Exercises/Set3.pdf#page=3>) | Replace screw packages and wait for the first replacement | Binomial defect threshold becomes a package-level Bernoulli probability; geometric waiting time and mean. | [M9 pp.5–10,15–18](<../Bibbona/empty slides/MMCS9.pdf#page=5>) |
| 15 | [4](<../Exercises/Set3.pdf#page=4>) | Two machines with different defect rates | Production-rate-weighted source probabilities; total probability; Bayes; geometric wait to a defect. | [M3 pp.7–14](<../Bibbona/empty slides/MMCS3.pdf#page=7>); [M9 pp.15–18](<../Bibbona/empty slides/MMCS9.pdf#page=15>) |
| 16 | [4](<../Exercises/Set3.pdf#page=4>) | Roll a die until the first six | Geometric PMF, survival probability, and expectation; support counts the successful trial. | [M9 pp.15–18](<../Bibbona/empty slides/MMCS9.pdf#page=15>) |
| 17 | [4](<../Exercises/Set3.pdf#page=4>) | Sample houses below the poverty line | Hypergeometric exact/at-most/at-least probabilities; complement. | [M9 p.24](<../Bibbona/empty slides/MMCS9.pdf#page=24>); [M4 p.8](<../Bibbona/empty slides/MMCS4.pdf#page=8>) |
| 18 | [4](<../Exercises/Set3.pdf#page=4>) | Daily and weekly murder counts | Poisson model; time-rate scaling; zero and upper-tail probabilities; independent count addition. | [M9 pp.20–23](<../Bibbona/empty slides/MMCS9.pdf#page=20>) |
| 19 | [4](<../Exercises/Set3.pdf#page=4>) | Mixture of fair and biased dice | Total probability for a mixture PMF; expectation and second moment; variance. | [M3 pp.7–8](<../Bibbona/empty slides/MMCS3.pdf#page=7>); [M4 p.7](<../Bibbona/empty slides/MMCS4.pdf#page=7>); [M8 pp.4–6,14](<../Bibbona/empty slides/MMCS8.pdf#page=4>); Annotated Set3 p.5 |
| 20 | [4–5](<../Exercises/Set3.pdf#page=4>) | Poisson variable with a random two-point rate | Conditional Poisson PMFs; marginal mixture; conditional expectation and tower property (E05). | [M9 pp.20–22](<../Bibbona/empty slides/MMCS9.pdf#page=20>); [M3 pp.7–8](<../Bibbona/empty slides/MMCS3.pdf#page=7>); Annotated Set3 pp.7–8; expanded lecture coverage: [M8 p.41](<../Bibbona/empty slides/MMCS8.pdf#page=41>) |
| 21 | [5](<../Exercises/Set3.pdf#page=5>) | Phones that must be replaced | Compose conditional event probabilities to obtain replacement success probability; binomial count across phones. | [M3 pp.4,21](<../Bibbona/empty slides/MMCS3.pdf#page=4>); [M9 pp.5–10](<../Bibbona/empty slides/MMCS9.pdf#page=5>) |
| 22 | [5](<../Exercises/Set3.pdf#page=5>) | Sum of two drawn ball labels, including repeated fours | Choose physical-ball sample space; induced sum PMF; non-equiprobable label outcomes; interval probabilities. | [M2 pp.2,7](<../Bibbona/empty slides/MMCS2.pdf#page=2>); [M4 pp.4,7–8](<../Bibbona/empty slides/MMCS4.pdf#page=4>); [M6 p.2](<../Bibbona/empty slides/MMCS6.pdf#page=2>) |

### Continuous random variables

Source: [Slides/Set4.pdf](<../Slides/Set4.pdf>).

22 exercises. Current annotated counterpart: [Bibbona/exercises/Set4.pdf](<../Bibbona/exercises/Set4.pdf>). Its original-sheet pages are 1,8,9,10,11; inserted working is on pp.2–7. The former Annotated slides/Set4 2.pdf is archived and is not the pagination used for this counterpart.

| Original item | PDF page(s) | Descriptive name | Concepts used | Lecture pages / support |
| --- | --- | --- | --- | --- |
| 1 | [1](<../Slides/Set4.pdf#page=1>) | Scheduled bus and a uniformly arriving passenger | Uniform arrival time (E02); waiting time as a piecewise function; interval lengths; union of arrival windows. | [M4 pp.11–12](<../Bibbona/empty slides/MMCS4.pdf#page=11>); [M6 pp.5,9](<../Bibbona/empty slides/MMCS6.pdf#page=5>); Set4 1; expanded lecture coverage: [M10 pp.3–9](<../Bibbona/empty slides/MMCS10.pdf#page=3>) |
| 2 | [1](<../Slides/Set4.pdf#page=1>) | Uniform versus exponential bus waiting | Infer uniform support from its mean (E02); conditional survival; exponential model and memorylessness (E04). | [M3 p.4](<../Bibbona/empty slides/MMCS3.pdf#page=4>); [M4 p.12](<../Bibbona/empty slides/MMCS4.pdf#page=12>); Set4 2 and M10 (named-family lectures); expanded lecture coverage: [M10 pp.3–9](<../Bibbona/empty slides/MMCS10.pdf#page=3>); [M10 pp.18–21](<../Bibbona/empty slides/MMCS10.pdf#page=18>) |
| 3 | [1](<../Slides/Set4.pdf#page=1>) | Resistor power from normal voltage | Nonlinear transformation W=V²/R; E[V²] from mean/variance; two normal tails (E03). | [M6 p.9](<../Bibbona/empty slides/MMCS6.pdf#page=9>); [M8 pp.10,14](<../Bibbona/empty slides/MMCS8.pdf#page=10>); M10 (named-family lectures); expanded lecture coverage: [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>) |
| 4 | [1](<../Slides/Set4.pdf#page=1>) | Normal measurement errors and outlier counts | Normal symmetry/quantiles (E03); solve for error scale; binomial number of measurements outside tolerance. | [M4 p.12](<../Bibbona/empty slides/MMCS4.pdf#page=12>); [M9 pp.5–10](<../Bibbona/empty slides/MMCS9.pdf#page=5>); M10 (named-family lectures); expanded lecture coverage: [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>) |
| 5 | [1–2](<../Slides/Set4.pdf#page=1>) | Nonconforming goods from two normal suppliers | Normal interval probabilities (E03); weighted total probability by supplier. | [M3 pp.7–8](<../Bibbona/empty slides/MMCS3.pdf#page=7>); [M4 p.12](<../Bibbona/empty slides/MMCS4.pdf#page=12>); Set4 5; expanded lecture coverage: [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>) |
| 6 | [2](<../Slides/Set4.pdf#page=2>) | Tomato-can weight tolerances | Normal tails, quantiles, and scale (E03); conditional probability restricted to conforming cans. | [M3 p.4](<../Bibbona/empty slides/MMCS3.pdf#page=4>); [M4 p.12](<../Bibbona/empty slides/MMCS4.pdf#page=12>); Set4 6; expanded lecture coverage: [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>) |
| 7 | [2](<../Slides/Set4.pdf#page=2>) | Wheel spokes beyond two standard deviations | Normal standardization and symmetric tails (E03); binomial outlier count in 100 items. | [M9 pp.5–10](<../Bibbona/empty slides/MMCS9.pdf#page=5>); [M4 p.12](<../Bibbona/empty slides/MMCS4.pdf#page=12>); M10 (named-family lectures); expanded lecture coverage: [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>) |
| 8 | [2](<../Slides/Set4.pdf#page=2>) | Infer girls' height distribution | Recover normal parameters from CDF values/quantiles (E03); upper-tail conditional probability. | [M3 p.4](<../Bibbona/empty slides/MMCS3.pdf#page=4>); [M4 pp.5–6,12](<../Bibbona/empty slides/MMCS4.pdf#page=5>); Set4 8; expanded lecture coverage: [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>) |
| 9 | [2](<../Slides/Set4.pdf#page=2>) | Valve diameters conditional on meeting standards | Normal interval probabilities (E03); condition on a tolerance interval. | [M3 p.4](<../Bibbona/empty slides/MMCS3.pdf#page=4>); [M4 p.12](<../Bibbona/empty slides/MMCS4.pdf#page=12>); Set4 9; expanded lecture coverage: [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>) |
| 10 | [2–3](<../Slides/Set4.pdf#page=2>) | Exponential component lifetimes and survivors | Exponential survival/memorylessness (E04); binomial number lasting beyond a threshold. | [M4 p.12](<../Bibbona/empty slides/MMCS4.pdf#page=12>); [M9 pp.5–10](<../Bibbona/empty slides/MMCS9.pdf#page=5>); M10 (named-family lectures); expanded lecture coverage: [M10 pp.18–21](<../Bibbona/empty slides/MMCS10.pdf#page=18>) |
| 11 | [3](<../Slides/Set4.pdf#page=3>) | Chemical reactions and first repeat | Exponential tail/conditional duration (E04); convert an insufficient reaction into a Bernoulli event; geometric mean wait. | [M3 p.4](<../Bibbona/empty slides/MMCS3.pdf#page=4>); [M9 pp.15–18](<../Bibbona/empty slides/MMCS9.pdf#page=15>); Set4 11; expanded lecture coverage: [M10 pp.18–21](<../Bibbona/empty slides/MMCS10.pdf#page=18>) |
| 12 | [3](<../Slides/Set4.pdf#page=3>) | Expected diode current from uniform voltage | Expectation of a nonlinear function; integrate against uniform density (E02); uniform MGF route. | [M8 pp.10,38](<../Bibbona/empty slides/MMCS8.pdf#page=10>); M10 (named-family lectures); expanded lecture coverage: [M10 pp.3–9](<../Bibbona/empty slides/MMCS10.pdf#page=3>) |
| 13 | [3](<../Slides/Set4.pdf#page=3>) | Time between website visits | Exponential waiting and memorylessness (E04); survival/arrival complements; check that λ is a rate. | [M3 p.4](<../Bibbona/empty slides/MMCS3.pdf#page=4>); [M4 p.12](<../Bibbona/empty slides/MMCS4.pdf#page=12>); Set4 13; expanded lecture coverage: [M10 pp.18–21](<../Bibbona/empty slides/MMCS10.pdf#page=18>) |
| 14 | [3](<../Slides/Set4.pdf#page=3>) | Count components exceeding three hours | Exponential tail (E04) produces a success probability; binomial count of long-lived components. | [M9 pp.5–10](<../Bibbona/empty slides/MMCS9.pdf#page=5>); [M4 p.12](<../Bibbona/empty slides/MMCS4.pdf#page=12>); Set4 14; expanded lecture coverage: [M10 pp.18–21](<../Bibbona/empty slides/MMCS10.pdf#page=18>) |
| 15 | [3](<../Slides/Set4.pdf#page=3>) | Infer a battery brand from lifetime interval | Exponential CDF differences (E04); total probability and Bayes using interval evidence. | [M3 pp.7–14](<../Bibbona/empty slides/MMCS3.pdf#page=7>); [M4 p.12](<../Bibbona/empty slides/MMCS4.pdf#page=12>); M10 (named-family lectures); expanded lecture coverage: [M10 pp.18–21](<../Bibbona/empty slides/MMCS10.pdf#page=18>) |
| 16 | [3](<../Slides/Set4.pdf#page=3>) | Normalize a power-law flashlight lifetime | Density normalization; piecewise CDF; continuous expectation; survival probability. | [M4 pp.11–13,16](<../Bibbona/empty slides/MMCS4.pdf#page=11>); [M8 p.7](<../Bibbona/empty slides/MMCS8.pdf#page=7>); expanded lecture coverage: [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>) |
| 17 | [4](<../Slides/Set4.pdf#page=4>) | Washer diameters and unknown Gaussian parameters | Normal interval probability and inverse-quantile equations (E03). | [M4 p.12](<../Bibbona/empty slides/MMCS4.pdf#page=12>); Set4 17; normal-method examples in M10 (named-family lectures); expanded lecture coverage: [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>) |
| 18 | [4](<../Slides/Set4.pdf#page=4>) | Detergent from uniform and normal production lines | Uniform/normal component models (E02/E03); mixture tail; Bayes by line; binomial count of small fills. | [M3 pp.7–14](<../Bibbona/empty slides/MMCS3.pdf#page=7>); [M9 pp.5–10](<../Bibbona/empty slides/MMCS9.pdf#page=5>); Set4 18; expanded lecture coverage: [M10 pp.3–9](<../Bibbona/empty slides/MMCS10.pdf#page=3>); [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>) |
| 19 | [4](<../Slides/Set4.pdf#page=4>) | Valve parameter recovery and purchase counts | Infer Gaussian scale from a tail (E03); conditional intervals; binomial count in a purchase. | [M3 p.4](<../Bibbona/empty slides/MMCS3.pdf#page=4>); [M4 p.12](<../Bibbona/empty slides/MMCS4.pdf#page=12>); [M9 pp.5–10](<../Bibbona/empty slides/MMCS9.pdf#page=5>); Set4 19; expanded lecture coverage: [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>) |
| 20 | [4](<../Slides/Set4.pdf#page=4>) | Piecewise linear density | Integrate each support piece; find a normalization constant; compute first/second moments and variance. | [M4 pp.11–13,16](<../Bibbona/empty slides/MMCS4.pdf#page=11>); [M8 pp.7–8,14](<../Bibbona/empty slides/MMCS8.pdf#page=7>); M10 (named-family lectures); expanded lecture coverage: [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>) |
| 21 | [4–5](<../Slides/Set4.pdf#page=4>) | Symmetric quadratic density and affine transformation | Normalize a polynomial PDF; symmetry for mean; variance by second moment; E[2X+3] and Var(2X+3). | [M4 p.11](<../Bibbona/empty slides/MMCS4.pdf#page=11>); [M8 pp.7–8,12,14,18](<../Bibbona/empty slides/MMCS8.pdf#page=7>); expanded lecture coverage: [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>) |
| 22 | [5](<../Slides/Set4.pdf#page=5>) | Find the endpoint of a quadratic density's support | Normalize by integrating over unknown support; first and second moments; variance. | [M4 pp.11–13,16](<../Bibbona/empty slides/MMCS4.pdf#page=11>); [M8 pp.7–8,14](<../Bibbona/empty slides/MMCS8.pdf#page=7>); expanded lecture coverage: [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>) |

### Probability exam: 250207

Source: [Exercises/250207_part2.pdf](<../Exercises/250207_part2.pdf>).

All numbered questions are on PDF p.1; pp.2–3 are blank answer space.

| Original item | PDF page(s) | Descriptive name | Concepts used | Lecture pages / support |
| --- | --- | --- | --- | --- |
| 1 | [1](<../Exercises/250207_part2.pdf#page=1>) | Linear density, logarithmic transform, and a limiting sequence | (1–2) normalize support and integrate CDF; (3–4) moments/variance; (5–7) increasing log transformation; (8) X_n=1+X/n and convergence (E06). | [M4 pp.11–13,16](<../Bibbona/empty slides/MMCS4.pdf#page=11>); [M6 p.5](<../Bibbona/empty slides/MMCS6.pdf#page=5>); [M8 pp.7–8,14](<../Bibbona/empty slides/MMCS8.pdf#page=7>); [M11 pp.10–30](<../Bibbona/empty slides/MMCS11.pdf#page=10>); expanded lecture coverage: [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>); [M11 pp.22–25](<../Bibbona/empty slides/MMCS11.pdf#page=22>) |
| 2 | [1](<../Exercises/250207_part2.pdf#page=1>) | Telephone calls received by two clerks | (1) choose Poisson count models; (2–3) PMF and tails at given means; (4) maximum of two counts. Product-of-CDF calculation needs an independence assumption not stated in the question. | [M9 pp.20–22](<../Bibbona/empty slides/MMCS9.pdf#page=20>); [M4 p.8](<../Bibbona/empty slides/MMCS4.pdf#page=8>); [M7 p.3](<../Bibbona/empty slides/MMCS7.pdf#page=3>) |

### Probability exam: 250220

Source: [Exercises/250220_part2.pdf](<../Exercises/250220_part2.pdf>).

All numbered questions are on PDF p.1; pp.2–3 are blank answer space.

| Original item | PDF page(s) | Descriptive name | Concepts used | Lecture pages / support |
| --- | --- | --- | --- | --- |
| 1 | [1](<../Exercises/250220_part2.pdf#page=1>) | Sum, minimum, and conditioning for two uniforms | (1) independent events; (2) minimum CDF/PDF; (3–4) moments and covariance of a sum; (5) conditional shifted-uniform density; (6) triangular sum density via convolution, derived (E09); (7) product of uniform MGFs (E02). | [M3 p.15](<../Bibbona/empty slides/MMCS3.pdf#page=15>); [M5 pp.12–14](<../Bibbona/empty slides/MMCS5.pdf#page=12>); [M6 p.5](<../Bibbona/empty slides/MMCS6.pdf#page=5>); [M7 p.2](<../Bibbona/empty slides/MMCS7.pdf#page=2>); [M8 pp.10–14,25,36,38–39](<../Bibbona/empty slides/MMCS8.pdf#page=10>); M10 (named-family lectures); expanded lecture coverage: [M10 pp.3–9](<../Bibbona/empty slides/MMCS10.pdf#page=3>) |
| 2 | [1](<../Exercises/250220_part2.pdf#page=1>) | Typing counts and rare errors | (1–3) Poisson model/moments/tails; (4) binomial error count for eight characters; (5) condition on a Poisson character count and sum zero-error probabilities: Poisson thinning (E09), or equivalent expectation calculation. | [M9 pp.5–10,20–23](<../Bibbona/empty slides/MMCS9.pdf#page=5>); [M3 pp.7–8](<../Bibbona/empty slides/MMCS3.pdf#page=7>); [M8 p.10](<../Bibbona/empty slides/MMCS8.pdf#page=10>); conditional-count foundation [M5 p.13](<../Bibbona/empty slides/MMCS5.pdf#page=13>) |

### Probability quiz: 250901

Source: [Exercises/250901_quiz.pdf](<../Exercises/250901_quiz.pdf>).

| Original item | PDF page(s) | Descriptive name | Concepts used | Lecture pages / support |
| --- | --- | --- | --- | --- |
| 1 | [1](<../Exercises/250901_quiz.pdf#page=1>) | Product expectation of geometric variables | Recover E[XY] from covariance and geometric means; independence is not assumed. | [M8 p.27](<../Bibbona/empty slides/MMCS8.pdf#page=27>); [M9 pp.15–18](<../Bibbona/empty slides/MMCS9.pdf#page=15>) |
| 2 | [1](<../Exercises/250901_quiz.pdf#page=1>) | Uniform duration given elapsed time | Conditional survival as ratio of interval probabilities; uniform model (E02), which is not memoryless. | [M3 p.4](<../Bibbona/empty slides/MMCS3.pdf#page=4>); [M4 p.12](<../Bibbona/empty slides/MMCS4.pdf#page=12>); Set4 1–2; expanded lecture coverage: [M10 pp.3–9](<../Bibbona/empty slides/MMCS10.pdf#page=3>) |
| 3 | [1](<../Exercises/250901_quiz.pdf#page=1>) | A two-by-two joint distribution | Fill remaining joint mass; marginals; conditional law; independence check. | [M5 pp.5,8,13–14](<../Bibbona/empty slides/MMCS5.pdf#page=5>); [M8 p.4](<../Bibbona/empty slides/MMCS8.pdf#page=4>) |
| 4 | [1](<../Exercises/250901_quiz.pdf#page=1>) | Center and scale the sample mean of job durations | CLT for √n times a centered mean (E06); mean/variance scaling and required sampling assumptions. | [M8 pp.12,18,25](<../Bibbona/empty slides/MMCS8.pdf#page=12>); [M11 pp.33–37](<../Bibbona/empty slides/MMCS11.pdf#page=33>); expanded lecture coverage: [M11 pp.33–37](<../Bibbona/empty slides/MMCS11.pdf#page=33>) |

### June collection: Fontana exercises

Source: [Exercises/June23 (1)/03 - June/Exercises - Fontana.pdf](<../Exercises/June23 (1)/03 - June/Exercises - Fontana.pdf>).

Printed date is 28 June 2024 despite the directory name; pp.2,4 are worked answers to questions 1,2. Question 1 includes a derived stopping-time model.

| Original item | PDF page(s) | Descriptive name | Concepts used | Lecture pages / support |
| --- | --- | --- | --- | --- |
| 1 | [1–2](<../Exercises/June23 (1)/03 - June/Exercises - Fontana.pdf#page=1>) | First player to ten wins | Count paths ending in the decisive win; binomial coefficients; stopping-time/negative-binomial-type reasoning (E09); support with draws; P(X≥20) from the first 19 outcomes. Draw-count cases require multinomial-style counting (E01). | [M2 pp.3,5,7](<../Bibbona/empty slides/MMCS2.pdf#page=3>); [M3 p.21](<../Bibbona/empty slides/MMCS3.pdf#page=21>); [M4 pp.7–8](<../Bibbona/empty slides/MMCS4.pdf#page=7>); [M9 pp.5–8](<../Bibbona/empty slides/MMCS9.pdf#page=5>); Set1 46–48 for multinomial counting |
| 2 | [3–4](<../Exercises/June23 (1)/03 - June/Exercises - Fontana.pdf#page=3>) | Young versus senior daily cyclists | (1) total probability by age; (2) Bayes given cycling; (3) joint probability of young and cyclist. | [M3 pp.2,4,7–14](<../Bibbona/empty slides/MMCS3.pdf#page=2>) |

### June collection: Mastrantonio exercises

Source: [Exercises/June23 (1)/03 - June/Exercises_-_Mastrantonio.pdf](<../Exercises/June23 (1)/03 - June/Exercises_-_Mastrantonio.pdf>).

All numbered questions are on PDF p.1; pp.2–3 are blank answer space.

The newly supplied PE, SS and HT decks now cover its estimation/inference prerequisites. The source calls intervals “credible” without specifying a prior; retain that ambiguity.

| Original item | PDF page(s) | Descriptive name | Concepts used | Lecture pages / support |
| --- | --- | --- | --- | --- |
| 1 | [1](<../Exercises/June23 (1)/03 - June/Exercises_-_Mastrantonio.pdf#page=1>) | Estimate a uniform upper endpoint | Likelihood with parameter-dependent support; bias of 2×sample mean and sample mean; range of estimator; MSE via variance plus squared bias (E02/E07). Estimation definitions are now supplied by PE. | [M4 p.11](<../Bibbona/empty slides/MMCS4.pdf#page=11>); [M5 p.14](<../Bibbona/empty slides/MMCS5.pdf#page=14>); [M8 pp.7–8,12,14,18,25](<../Bibbona/empty slides/MMCS8.pdf#page=7>); [PE pp.14–40](<../Mastrantonio/slides/Point Estimate.pdf#page=14>); expanded lecture coverage: [M10 pp.3–9](<../Bibbona/empty slides/MMCS10.pdf#page=3>); [PE pp.14–40](<../Mastrantonio/slides/Point Estimate.pdf#page=14>) |
| 2 | [1](<../Exercises/June23 (1)/03 - June/Exercises_-_Mastrantonio.pdf#page=1>) | Intervals for normal mean and variance; sample-size design | Unknown-variance mean interval (Student t); variance interval (chi-square); known-variance mean interval width and minimum n (E03/E08). Source says “credible” but supplies no Bayesian prior. | [M8 pp.12,18–19,25](<../Bibbona/empty slides/MMCS8.pdf#page=12>) for moment foundations; [SS pp.11–14](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [HT pp.56–67](<../Mastrantonio/slides/hypothesis testing.pdf#page=56>); expanded lecture coverage: [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>); [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [HT pp.52–64](<../Mastrantonio/slides/hypothesis testing.pdf#page=52>) |

### June collection: Mastrantonio quiz

Source: [Exercises/June23 (1)/03 - June/Quiz Mastrantonio.pdf](<../Exercises/June23 (1)/03 - June/Quiz Mastrantonio.pdf>).

| Original item | PDF page(s) | Descriptive name | Concepts used | Lecture pages / support |
| --- | --- | --- | --- | --- |
| 1 | [1](<../Exercises/June23 (1)/03 - June/Quiz Mastrantonio.pdf#page=1>) | Means converge and variances vanish | Convergence in probability from mean-square control/Chebyshev; distinguish convergence modes (E06). | [M8 pp.14,20–22](<../Bibbona/empty slides/MMCS8.pdf#page=14>); [M11 pp.10–25](<../Bibbona/empty slides/MMCS11.pdf#page=10>); expanded lecture coverage: [M11 pp.22–25](<../Bibbona/empty slides/MMCS11.pdf#page=22>) |
| 2 | [1](<../Exercises/June23 (1)/03 - June/Quiz Mastrantonio.pdf#page=1>) | Rescale a normal variable by three | Mean scales linearly; variance scales by the square; normal assumption not needed for those identities. | [M8 pp.12,18](<../Bibbona/empty slides/MMCS8.pdf#page=12>); expanded lecture coverage: [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>) |
| 3 | [1](<../Exercises/June23 (1)/03 - June/Quiz Mastrantonio.pdf#page=1>) | Definition of an unbiased estimator | Zero bias means expected estimator equals the parameter (E07); expectation foundation. | [M8 pp.4,7,12](<../Bibbona/empty slides/MMCS8.pdf#page=4>); [PE pp.32–37](<../Mastrantonio/slides/Point Estimate.pdf#page=32>); expanded lecture coverage: [PE pp.14–40](<../Mastrantonio/slides/Point Estimate.pdf#page=14>) |
| 4 | [1](<../Exercises/June23 (1)/03 - June/Quiz Mastrantonio.pdf#page=1>) | Two-sided normal-test p-value | Standardized sample mean; two tails under the null; p-value definition (E03/E08). | [M4 p.12](<../Bibbona/empty slides/MMCS4.pdf#page=12>); [M8 pp.18,25](<../Bibbona/empty slides/MMCS8.pdf#page=18>) for foundations; [HT pp.52–55,64](<../Mastrantonio/slides/hypothesis testing.pdf#page=52>); expanded lecture coverage: [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>); [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [HT pp.52–64](<../Mastrantonio/slides/hypothesis testing.pdf#page=52>) |

### Mixed revision quiz: tests_en

Source: [Exercises/tests_en.pdf](<../Exercises/tests_en.pdf>).

Question 8 is incomplete in the source; it remains unclassified beyond the fragment. Questions 14 and 18 use figures. No missing wording has been invented.

| Original item | PDF page(s) | Descriptive name | Concepts used | Lecture pages / support |
| --- | --- | --- | --- | --- |
| 1 | [1](<../Exercises/tests_en.pdf#page=1>) | Expected square of a linear combination | Expand the square; use second moments and covariance with zero means/unit variances. | [M8 pp.10–14,26–27](<../Bibbona/empty slides/MMCS8.pdf#page=10>) |
| 2 | [1](<../Exercises/tests_en.pdf#page=1>) | Expected end time of maintenance | Uniform means (E02); linearity of expectation for start plus duration. | [M8 pp.7,12](<../Bibbona/empty slides/MMCS8.pdf#page=7>); Set4 uniform examples; expanded lecture coverage: [M10 pp.3–9](<../Bibbona/empty slides/MMCS10.pdf#page=3>) |
| 3 | [1](<../Exercises/tests_en.pdf#page=1>) | Condition a two-variable table on Y=2 | Recover missing mass; sum the conditioning marginal; divide the relevant joint mass. | [M5 pp.5,8,13](<../Bibbona/empty slides/MMCS5.pdf#page=5>) |
| 4 | [1](<../Exercises/tests_en.pdf#page=1>) | Limit of a mean of quality-control indicators | Bernoulli model and sample-mean moments; law of large numbers/convergence in probability (E06). | [M9 pp.3,10](<../Bibbona/empty slides/MMCS9.pdf#page=3>); [M8 pp.12,18,25](<../Bibbona/empty slides/MMCS8.pdf#page=12>); [M11 pp.31–32](<../Bibbona/empty slides/MMCS11.pdf#page=31>); expanded lecture coverage: [M11 pp.31–32](<../Bibbona/empty slides/MMCS11.pdf#page=31>) |
| 5 | [1–2](<../Exercises/tests_en.pdf#page=1>) | Covariance of overlapping sums | Covariance bilinearity; shared-variable variance; independence removes other terms; uniform variance (E02). | [M8 pp.25,27,36–37](<../Bibbona/empty slides/MMCS8.pdf#page=25>); Set4 uniform examples; expanded lecture coverage: [M10 pp.3–9](<../Bibbona/empty slides/MMCS10.pdf#page=3>) |
| 6 | [2](<../Exercises/tests_en.pdf#page=2>) | Normal work duration after 57 elapsed days | Conditional residual-time probability as a CDF difference divided by survival; normal model (E03), not exponential memorylessness. | [M3 p.4](<../Bibbona/empty slides/MMCS3.pdf#page=4>); [M4 p.12](<../Bibbona/empty slides/MMCS4.pdf#page=12>); Set4 normal examples; expanded lecture coverage: [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>); [M10 pp.18–21](<../Bibbona/empty slides/MMCS10.pdf#page=18>) |
| 7 | [2](<../Exercises/tests_en.pdf#page=2>) | Symbolic two-by-two joint table | Joint/marginal/conditional laws; distinguish independence conditions from symmetry of cells. | [M5 pp.5,8,13–14](<../Bibbona/empty slides/MMCS5.pdf#page=5>) |
| 8 | [2](<../Exercises/tests_en.pdf#page=2>) | Incomplete large-sample measurement question | The statement ends after “same distribution,” with no requested quantity or answer choices. Topic cannot be determined more precisely; do not infer missing wording. | Incomplete source; retained in coverage count |
| 9 | [2](<../Exercises/tests_en.pdf#page=2>) | Mean of centered measurements | Linearity and variance of a sample mean; law of large numbers for a centered average (E06). | [M8 pp.12,18,25](<../Bibbona/empty slides/MMCS8.pdf#page=12>); [M11 pp.31–32](<../Bibbona/empty slides/MMCS11.pdf#page=31>); expanded lecture coverage: [M11 pp.31–32](<../Bibbona/empty slides/MMCS11.pdf#page=31>) |
| 10 | [2–3](<../Exercises/tests_en.pdf#page=2>) | Exponential gap after a quiet year | Exponential rate from mean; memorylessness and survival over two additional years (E04). | [M3 p.4](<../Bibbona/empty slides/MMCS3.pdf#page=4>); [M4 p.12](<../Bibbona/empty slides/MMCS4.pdf#page=12>); M10 (named-family lectures); expanded lecture coverage: [M10 pp.18–21](<../Bibbona/empty slides/MMCS10.pdf#page=18>) |
| 11 | [3](<../Exercises/tests_en.pdf#page=3>) | Unknown cheap or expensive battery type | Exponential survival by type (E04); total probability with sales proportions. | [M3 pp.7–8](<../Bibbona/empty slides/MMCS3.pdf#page=7>); [M4 p.12](<../Bibbona/empty slides/MMCS4.pdf#page=12>); Set4 15; expanded lecture coverage: [M10 pp.18–21](<../Bibbona/empty slides/MMCS10.pdf#page=18>) |
| 12 | [3](<../Exercises/tests_en.pdf#page=3>) | Variance of errors in 3000 transmitted bits | Independent Bernoulli errors; binomial variance. | [M9 pp.3,5,10](<../Bibbona/empty slides/MMCS9.pdf#page=3>) |
| 13 | [3](<../Exercises/tests_en.pdf#page=3>) | CLT for centered battery-lifetime average | √n scaling; asymptotic normal with variance equal to individual variance; CLT (E06). | [M8 pp.12,18,25](<../Bibbona/empty slides/MMCS8.pdf#page=12>); [M11 pp.33–37](<../Bibbona/empty slides/MMCS11.pdf#page=33>); expanded lecture coverage: [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>); [M11 pp.33–37](<../Bibbona/empty slides/MMCS11.pdf#page=33>) |
| 14 | [3–4](<../Exercises/tests_en.pdf#page=3>) | Read a discrete CDF plot | Recover masses from jumps; evaluate CDF; compute expectation and standard deviation. Figure is on PDF p.4. | [M4 pp.5–8,10](<../Bibbona/empty slides/MMCS4.pdf#page=5>); [M8 pp.4,14,19](<../Bibbona/empty slides/MMCS8.pdf#page=4>) |
| 15 | [4](<../Exercises/tests_en.pdf#page=4>) | Overload/failure causes of a network interruption | Joint cause/outcome probabilities; union of interruption causes; independence assumption; small-probability approximation only if justified. | [M1 p.13](<../Bibbona/empty slides/MMCS1.pdf#page=13>); [M3 pp.4,7–8,15](<../Bibbona/empty slides/MMCS3.pdf#page=4>) |
| 16 | [4–5](<../Exercises/tests_en.pdf#page=4>) | Events and dependence in a joint table | Missing joint mass; marginal/event sums; covariance sign; conditional probability; independence. | [M5 pp.5,8,13–14](<../Bibbona/empty slides/MMCS5.pdf#page=5>); [M8 pp.11,27](<../Bibbona/empty slides/MMCS8.pdf#page=11>) |
| 17 | [5](<../Exercises/tests_en.pdf#page=5>) | Average air-conditioner power consumption | iid sample mean; LLN and correct mean/variance scaling; distinguish sum from average (E06). | [M8 pp.12,18,25](<../Bibbona/empty slides/MMCS8.pdf#page=12>); [M11 pp.31–32](<../Bibbona/empty slides/MMCS11.pdf#page=31>); expanded lecture coverage: [M11 pp.31–32](<../Bibbona/empty slides/MMCS11.pdf#page=31>) |
| 18 | [5](<../Exercises/tests_en.pdf#page=5>) | Recognize a distribution from an S-shaped CDF | CDF shape and location/scale; normal versus uniform/exponential/discrete models (E02–E04). | [M4 pp.5–6,11–13](<../Bibbona/empty slides/MMCS4.pdf#page=5>); Set4 normal examples; expanded lecture coverage: [M10 pp.3–9](<../Bibbona/empty slides/MMCS10.pdf#page=3>); [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>); [M10 pp.18–21](<../Bibbona/empty slides/MMCS10.pdf#page=18>) |
| 19 | [6](<../Exercises/tests_en.pdf#page=6>) | Total calls and complaint calls | Marginal Poisson total; binomial complaints conditional on that total; dependent count pair. Derived hierarchical model. | [M5 pp.13–14](<../Bibbona/empty slides/MMCS5.pdf#page=13>); [M9 pp.5–10,20–22](<../Bibbona/empty slides/MMCS9.pdf#page=5>) |
| 20 | [6](<../Exercises/tests_en.pdf#page=6>) | Marginal probability in a two-by-two table | Recover remaining mass; row/column sums; conditional probability and covariance alternatives. | [M5 pp.5,8,13](<../Bibbona/empty slides/MMCS5.pdf#page=5>); [M8 p.27](<../Bibbona/empty slides/MMCS8.pdf#page=27>) |
| 21 | [6](<../Exercises/tests_en.pdf#page=6>) | Uncentered sum divided by square root of n | Mean grows like √n; variance stays constant; CLT with its moving mean, not a centered limit (E06). | [M8 pp.12,18,25](<../Bibbona/empty slides/MMCS8.pdf#page=12>); [M11 pp.33–37](<../Bibbona/empty slides/MMCS11.pdf#page=33>); expanded lecture coverage: [M11 pp.33–37](<../Bibbona/empty slides/MMCS11.pdf#page=33>) |

### June collection: Fontana quiz, two printed versions

Source: [Exercises/June23 (1)/03 - June/Quiz - Fontana.pdf](<../Exercises/June23 (1)/03 - June/Quiz - Fontana.pdf>). A is on PDF p.1, dated 28 June 2024; B is on p.3, dated 21 February 2022. Pages 2 and 4 are blank. Both versions are included.

| Original item | PDF page(s) | Descriptive name | Concepts used | Lecture pages / support |
| --- | --- | --- | --- | --- |
| A 1.1 | [1](<../Exercises/June23 (1)/03 - June/Quiz - Fontana.pdf#page=1>) | Union from conditional overlap | Recover an intersection from P(B given A), then inclusion–exclusion. | [M1 p.13](<../Bibbona/empty slides/MMCS1.pdf#page=13>); [M3 pp.2,4](<../Bibbona/empty slides/MMCS3.pdf#page=2>) |
| A 1.2 | [1](<../Exercises/June23 (1)/03 - June/Quiz - Fontana.pdf#page=1>) | Conditional law from a joint table | Normalize one row by its marginal; distinguish joint and conditional masses. | [M5 pp.5,8,13](<../Bibbona/empty slides/MMCS5.pdf#page=5>); [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>) |
| A 1.3 | [1](<../Exercises/June23 (1)/03 - June/Quiz - Fontana.pdf#page=1>) | Standard deviation of a linear combination of uniforms | Uniform variances (E02); squared coefficients; independent variance addition; square root for standard deviation. | [M8 pp.18–19,25](<../Bibbona/empty slides/MMCS8.pdf#page=18>); Set4 uniform examples; [M10 pp.3–9](<../Bibbona/empty slides/MMCS10.pdf#page=3>) |
| A 1.4 | [1](<../Exercises/June23 (1)/03 - June/Quiz - Fontana.pdf#page=1>) | Normal left-tail probability | Normal standardization and CDF symmetry (E03). | [M4 p.12](<../Bibbona/empty slides/MMCS4.pdf#page=12>); [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>); [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>) |
| B 1.1 | [3](<../Exercises/June23 (1)/03 - June/Quiz - Fontana.pdf#page=3>) | Disjoint outcomes of one die | Mutual exclusion versus independence of positive-probability events. | [M1 pp.7–9](<../Bibbona/empty slides/MMCS1.pdf#page=7>); [M3 p.16](<../Bibbona/empty slides/MMCS3.pdf#page=16>) |
| B 1.2 | [3](<../Exercises/June23 (1)/03 - June/Quiz - Fontana.pdf#page=3>) | Assign nine dogs to nine people | Bijections/permutations, exactly one dog per person. | [M2 p.5](<../Bibbona/empty slides/MMCS2.pdf#page=5>) |
| B 1.3 | [3](<../Exercises/June23 (1)/03 - June/Quiz - Fontana.pdf#page=3>) | Absolute difference of iid normal variables | Mean/variance of a difference; normal-sum/difference law and standardization (E03). | [M8 pp.12,18,25](<../Bibbona/empty slides/MMCS8.pdf#page=12>); [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>); [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>) |
| B 1.4 | [3](<../Exercises/June23 (1)/03 - June/Quiz - Fontana.pdf#page=3>) | Exponential correlation converted to covariance | Correlation definition; exponential variance from its mean (E04). | [M8 pp.27,29–30](<../Bibbona/empty slides/MMCS8.pdf#page=27>); Set4 exponential examples; [M10 pp.18–21](<../Bibbona/empty slides/MMCS10.pdf#page=18>) |

## 5. Added Bibbona and Mastrantonio exercise collections

### Class exercises

Source: [Mastrantonio/exercises/exercises 1/Class exercises.pdf](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf>). **88 numbered items.**

The source has 88 labelled items, numbered 1–68 and 71–90. **69 and 70 do not occur in the supplied PDF**; the gap is preserved. Labels switch between Exercise and Quiz, but all items are mapped. Topics include Bayesian and GOF exercises whose full lecture theory is still absent.

| Original item | PDF page(s) | Descriptive name | Concepts used | Lecture pages / support |
| --- | --- | --- | --- | --- |
| 1 | [1](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=1>) | Grade 25 exams before a time limit | CLT for independent grading times; sum moments and a lower-tail normal approximation. | [M11 pp.33–34](<../Bibbona/empty slides/MMCS11.pdf#page=33>) |
| 2 | [1](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=1>) | Sum of 100 die rolls | Discrete sum moments; CLT and continuity correction for an inclusive integer interval. | [M8 pp.4–6,25](<../Bibbona/empty slides/MMCS8.pdf#page=4>); [M11 p.34](<../Bibbona/empty slides/MMCS11.pdf#page=34>) |
| 3 | [1](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=1>) | Limit of a geometric mean | Apply LLN to log observations and continuous mapping through exponentiation; positivity/log-integrability assumptions. | [M11 pp.24,31–32](<../Bibbona/empty slides/MMCS11.pdf#page=24>) |
| 4 | [1](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=1>) | Nicotine sample mean under a manufacturer claim | Standard error and CLT upper tail under an assumed true mean. | [M11 pp.33–34](<../Bibbona/empty slides/MMCS11.pdf#page=33>) |
| 5 | [1](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=1>) | Bound a variable within twenty units of its mean | Chebyshev bound; equivalently Markov applied to squared deviations. | [M8 pp.20–22](<../Bibbona/empty slides/MMCS8.pdf#page=20>); G03; class solutions pp.3–4 |
| 6 | [1](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=1>) | Sequential exponential light-bulb lifetimes | Sum of independent lifetimes; gamma interpretation and CLT approximation. | [M10 pp.18–21,25–26](<../Bibbona/empty slides/MMCS10.pdf#page=18>); [M11 p.34](<../Bibbona/empty slides/MMCS11.pdf#page=34>) |
| 7 | [1–2](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=1>) | Total annual insurance refunds | Moments of an independent total and normal tail approximation; sampling assumptions matter. | [M8 pp.12,25](<../Bibbona/empty slides/MMCS8.pdf#page=12>); [M11 p.34](<../Bibbona/empty slides/MMCS11.pdf#page=34>) |
| 8 | [2](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=2>) | Bound and approximate a Poisson sum | Markov versus CLT; exact independent Poisson-sum law is another check. | G03; [M9 pp.20–23](<../Bibbona/empty slides/MMCS9.pdf#page=20>); [M11 p.34](<../Bibbona/empty slides/MMCS11.pdf#page=34>) |
| 9 | [2](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=2>) | Bound a decreasing discrete PMF | Monotonicity and a weighted-sum lower bound for expectation; no direct lecture theorem. | G03; [M8 p.4](<../Bibbona/empty slides/MMCS8.pdf#page=4>); class solutions p.4 |
| 10 | [2](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=2>) | Moment estimate for a power density | Integrate the first moment and solve its parameter equation. | [PE pp.5–8](<../Mastrantonio/slides/Point Estimate.pdf#page=5>); [M8 p.7](<../Bibbona/empty slides/MMCS8.pdf#page=7>) |
| 11 | [2](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=2>) | Poisson likelihood estimate from four counts | Product likelihood, log-likelihood and rate MLE/sample mean. | [PE pp.14–19,26–27](<../Mastrantonio/slides/Point Estimate.pdf#page=14>) |
| 12 | [2–3](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=2>) | Estimate the mean lifetime of two serial exponential devices | Gamma sum likelihood and scale/mean parameterization; check the printed density exponents. | [M10 pp.25–26](<../Bibbona/empty slides/MMCS10.pdf#page=25>); [PE pp.14–19,30–31](<../Mastrantonio/slides/Point Estimate.pdf#page=14>) |
| 13 | [3](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=3>) | Annual claims: moment, likelihood and Bayesian estimates | Poisson estimation; gamma prior/posterior conjugacy and prior elicitation. | [PE pp.26–27](<../Mastrantonio/slides/Point Estimate.pdf#page=26>); [M10 pp.25–26](<../Bibbona/empty slides/MMCS10.pdf#page=25>); G01; class solutions pp.6–7 |
| 14 | [3](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=3>) | Exponential lifetime estimation with a gamma prior | Moment/MLE of rate; gamma–exponential conjugacy. | [PE p.11](<../Mastrantonio/slides/Point Estimate.pdf#page=11>); [M10 pp.18–21,25–26](<../Bibbona/empty slides/MMCS10.pdf#page=18>); G01 |
| 15 | [3](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=3>) | Likelihood estimate for a power density | Log-likelihood derivative and parameter-space checks. | [PE pp.14–20](<../Mastrantonio/slides/Point Estimate.pdf#page=14>); class solutions p.8 |
| 16 | [3–4](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=3>) | Defective-item probability with a uniform prior | Bernoulli/binomial likelihood, Beta posterior and posterior probability integral. | [M9 pp.3–10](<../Bibbona/empty slides/MMCS9.pdf#page=3>); [M10 pp.27–28](<../Bibbona/empty slides/MMCS10.pdf#page=27>); G01; class solutions p.8 |
| 17 | [4](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=4>) | Moment estimate for a beta-shaped density | Normalize/recognize a beta family; compute and equate the first moment. | [M10 pp.27–28](<../Bibbona/empty slides/MMCS10.pdf#page=27>); [PE pp.5–10](<../Mastrantonio/slides/Point Estimate.pdf#page=5>) |
| 18 | [4](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=4>) | Estimate center and half-width of a uniform interval | Match first/second moments for two parameters; distinguish raw and central moments. | [M10 pp.3–9](<../Bibbona/empty slides/MMCS10.pdf#page=3>); [PE pp.5–10](<../Mastrantonio/slides/Point Estimate.pdf#page=5>); class solutions pp.8–9 |
| 19 | [4](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=4>) | Pareto shape by method of moments | Integrate a tail density and match its mean; check moment existence. | [PE pp.5–6](<../Mastrantonio/slides/Point Estimate.pdf#page=5>); [M8 p.7](<../Bibbona/empty slides/MMCS8.pdf#page=7>) |
| 20 | [4](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=4>) | Bernoulli moment estimate from five observations | Sample mean equals population success probability. | [M9 p.3](<../Bibbona/empty slides/MMCS9.pdf#page=3>); [PE pp.5–6](<../Mastrantonio/slides/Point Estimate.pdf#page=5>) |
| 21 | [4](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=4>) | Bernoulli likelihood estimate from binary data | Binomial likelihood and maximization over a probability parameter. | [M9 pp.3–8](<../Bibbona/empty slides/MMCS9.pdf#page=3>); [PE pp.14–20](<../Mastrantonio/slides/Point Estimate.pdf#page=14>) |
| 22 | [4](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=4>) | Exponential rate MLE from four lifetimes | Log-likelihood and reciprocal sample mean; rate versus mean distinction. | [M10 pp.18–21](<../Bibbona/empty slides/MMCS10.pdf#page=18>); [PE pp.14–20](<../Mastrantonio/slides/Point Estimate.pdf#page=14>) |
| 23 | [5](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=5>) | MLE of a squared Poisson parameter | Reparameterize the Poisson mean and use MLE invariance; parameter-sign identifiability. | [PE pp.26–29](<../Mastrantonio/slides/Point Estimate.pdf#page=26>) |
| 24 | [5](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=5>) | Gamma scale likelihood estimate | Gamma likelihood; a known shape and unknown scale. | [M10 pp.25–26](<../Bibbona/empty slides/MMCS10.pdf#page=25>); [PE pp.14–20,30](<../Mastrantonio/slides/Point Estimate.pdf#page=14>) |
| 25 | [5](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=5>) | Power-density likelihood estimate from five observations | Product/log likelihood and score equation. | [PE pp.14–20](<../Mastrantonio/slides/Point Estimate.pdf#page=14>); class exercise 15 |
| 26 | [5](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=5>) | Parameter-dependent lower support endpoint | Support indicators and constrained likelihood; minimum observation at the boundary. | [PE pp.19–20](<../Mastrantonio/slides/Point Estimate.pdf#page=19>); [M7 pp.2–4](<../Bibbona/empty slides/MMCS7.pdf#page=2>); class solutions pp.9–10 |
| 27 | [5](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=5>) | Geometric success probability with a beta prior | Geometric likelihood, Beta conjugacy and posterior update. | [M9 pp.15–19](<../Bibbona/empty slides/MMCS9.pdf#page=15>); [M10 pp.27–28](<../Bibbona/empty slides/MMCS10.pdf#page=27>); G01 |
| 28 | [5](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=5>) | Accuracy probability of a binomial proportion estimate | Exact binomial interval probability; sampling error versus parameter value. | [M9 pp.5–10](<../Bibbona/empty slides/MMCS9.pdf#page=5>); [SS pp.3–7](<../Mastrantonio/slides/Sample statistics.pdf#page=3>); class solutions p.11 |
| 29 | [6](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=6>) | Bias of a scaled mean and sample maximum | Moments of a power-density sample and its maximum; estimator expectations. | [M7 pp.2–4](<../Bibbona/empty slides/MMCS7.pdf#page=2>); [SS pp.16–17](<../Mastrantonio/slides/Sample statistics.pdf#page=16>); [PE pp.32–37](<../Mastrantonio/slides/Point Estimate.pdf#page=32>); class solutions pp.11–12 |
| 30 | [6](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=6>) | Efficiency of unbiased endpoint estimators | Order-statistic moments and compare variances of unbiased estimators. | [SS pp.16–17](<../Mastrantonio/slides/Sample statistics.pdf#page=16>); [PE pp.38–40](<../Mastrantonio/slides/Point Estimate.pdf#page=38>); class solutions p.12 |
| 31 | [6](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=6>) | Cramer–Rao bound for a binomial proportion | Bernoulli/binomial information and efficient sample proportion. | [PE pp.41–48](<../Mastrantonio/slides/Point Estimate.pdf#page=41>); class solutions p.13 |
| 32 | [6](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=6>) | Consistency of a uniform sample maximum | Order-statistic CDF and probability convergence; source incorrectly calls the raw maximum unbiased. | [SS pp.16–17](<../Mastrantonio/slides/Sample statistics.pdf#page=16>); [M11 pp.22–25,28](<../Bibbona/empty slides/MMCS11.pdf#page=22>); class solutions p.13 |
| 33 | [6](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=6>) | Accuracy of a normal sample mean | Exact normal sampling distribution and standardization. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [M10 pp.14,17](<../Bibbona/empty slides/MMCS10.pdf#page=14>) |
| 34 | [6](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=6>) | Unbiased weighted statistic for an inverse endpoint | Integrate the mean of a scaled power density; linearity and solve the scaling constant. | [M8 pp.7,12](<../Bibbona/empty slides/MMCS8.pdf#page=7>); [PE pp.32–33](<../Mastrantonio/slides/Point Estimate.pdf#page=32>) |
| 35 | [6](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=6>) | Compare exponential first observation, mean and scaled minimum | Exponential minima, unbiasedness and relative variance/efficiency. | [M7 p.2](<../Bibbona/empty slides/MMCS7.pdf#page=2>); [M10 pp.18–21](<../Bibbona/empty slides/MMCS10.pdf#page=18>); [PE pp.32–40](<../Mastrantonio/slides/Point Estimate.pdf#page=32>) |
| 36 | [6](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=6>) | Is the exponential sample mean efficient? | Exponential mean parameter, Fisher information and attainable Cramer–Rao bound. | [PE pp.41–48](<../Mastrantonio/slides/Point Estimate.pdf#page=41>); [M10 pp.18–21](<../Bibbona/empty slides/MMCS10.pdf#page=18>) |
| 37 | [7](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=7>) | Efficiency of a known-variance normal mean | Information for a normal location and sample-mean variance. | [PE pp.41–48](<../Mastrantonio/slides/Point Estimate.pdf#page=41>); [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>) |
| 38 | [7](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=7>) | Normal sample size for a target accuracy probability | Exact standard error and symmetric normal quantiles. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [M10 pp.14,17](<../Bibbona/empty slides/MMCS10.pdf#page=14>); [HT pp.21,64](<../Mastrantonio/slides/hypothesis testing.pdf#page=21>) |
| 39 | [7](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=7>) | Aptitude-test mean from six students | Normal mean confidence interval with unknown variance; Student t and n−1 degrees of freedom. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [HT pp.56–62,64](<../Mastrantonio/slides/hypothesis testing.pdf#page=56>); class solutions p.14 |
| 40 | [7](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=7>) | Mean estimation with known variance and prescribed precision | Normal interval width/sample-size inversion. | [HT pp.21,56–62,64](<../Mastrantonio/slides/hypothesis testing.pdf#page=21>); [MC p.29](<../Mastrantonio/slides/monte carlo short.pdf#page=29>) |
| 41 | [7](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=7>) | Compare normal mean intervals at two confidence levels | Known-variance mean interval and quantile/width changes. | [HT pp.56–62,64](<../Mastrantonio/slides/hypothesis testing.pdf#page=56>); [MC p.29](<../Mastrantonio/slides/monte carlo short.pdf#page=29>) |
| 42 | [7](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=7>) | Mean and variance intervals from six normal observations | Student-t mean pivot and chi-square variance pivot. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [HT pp.59–64](<../Mastrantonio/slides/hypothesis testing.pdf#page=59>) |
| 43 | [7–8](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=7>) | Select the correct t interval for four measurements | Corrected sample variance and n−1 degrees of freedom; distinguish Z/t. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [HT p.64](<../Mastrantonio/slides/hypothesis testing.pdf#page=64>) |
| 44 | [8](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=8>) | When is an exact variance interval available? | Normal-sample chi-square law and its distributional assumption. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [HT pp.59–60](<../Mastrantonio/slides/hypothesis testing.pdf#page=59>) |
| 45 | [8](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=8>) | What determines mean-interval width? | Student-t critical value, sample standard deviation and sample size. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [HT pp.56–64](<../Mastrantonio/slides/hypothesis testing.pdf#page=56>) |
| 46 | [8](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=8>) | Width of an interval for two known-variance means | Variance of an independent mean difference and inverse-square-root sample-size scaling. | [SS pp.13–14](<../Mastrantonio/slides/Sample statistics.pdf#page=13>); [HT p.65](<../Mastrantonio/slides/hypothesis testing.pdf#page=65>) |
| 47 | [9](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=9>) | Interval for two means with unknown equal variances | Pooled variance and two-sample Student-t pivot; check the direction of subtraction. | [SS pp.13–14](<../Mastrantonio/slides/Sample statistics.pdf#page=13>); [HT p.66](<../Mastrantonio/slides/hypothesis testing.pdf#page=66>) |
| 48 | [9](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=9>) | Prediction interval for a future normal observation | Future-minus-sample-mean variance; known/unknown variance pivots; prediction versus mean confidence. | G04; [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); class solutions pp.15–16 |
| 49 | [9](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=9>) | Proportion of heat-damaged mask lenses | Bernoulli sample proportion; approximate normal confidence interval. | [HT pp.22–26,56–62,65](<../Mastrantonio/slides/hypothesis testing.pdf#page=22>) |
| 50 | [9–10](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=9>) | Exponential heat-pump mean intervals | Gamma/chi-square pivot for a sum of exponentials and invert for mean lifetime. | [M10 pp.22,25–26](<../Bibbona/empty slides/MMCS10.pdf#page=22>); G04; class exercise 80 and solutions p.27 |
| 51 | [10](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=10>) | Known/unknown variance mean intervals and a variance interval | Z versus t pivots; chi-square pivot; distinguish confidence coefficient from significance. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [HT pp.59–64](<../Mastrantonio/slides/hypothesis testing.pdf#page=59>) |
| 52 | [10](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=10>) | Tail cutoff of a studentized normal mean | Student-t sampling law and one-sided tail quantile. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [D pp.30–32](<../Mastrantonio/slides/Distributions.pdf#page=30>) |
| 53 | [10](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=10>) | Large-sample carbon-emission mean interval and test | Approximate normal mean inference using estimated variance; confidence/test duality. | [M11 p.34](<../Bibbona/empty slides/MMCS11.pdf#page=34>); [HT pp.52–64](<../Mastrantonio/slides/hypothesis testing.pdf#page=52>); class solutions p.16 |
| 54 | [10–11](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=10>) | Five-vehicle carbon-emission mean interval and test | Small normal sample, unknown variance: Student t. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [HT pp.42–43,56–64](<../Mastrantonio/slides/hypothesis testing.pdf#page=42>); class solutions p.17 |
| 55 | [11](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=11>) | Five-vehicle carbon-emission variance interval and test | Normal-variance chi-square statistic and quantile inversion. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [HT pp.44–46,59–64](<../Mastrantonio/slides/hypothesis testing.pdf#page=44>); class solutions p.17 |
| 56 | [11](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=11>) | Variance test and false-rejection probability of a mean rule | Chi-square variance test; Type I error from a fixed normal-mean acceptance interval. | [HT pp.13–21,44–46,64](<../Mastrantonio/slides/hypothesis testing.pdf#page=13>); class solutions p.18 |
| 57 | [11](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=11>) | Is cork spoilage above fifteen percent? | One-sided proportion test, null standard error and directional p-value. | [HT pp.22–26,52–55,65](<../Mastrantonio/slides/hypothesis testing.pdf#page=22>); class solutions p.18 |
| 58 | [12](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=12>) | Is the university paying an unusually high price? | One-sided Student-t mean test; compare alpha levels and p-value. | [HT pp.42–43,52–55,64](<../Mastrantonio/slides/hypothesis testing.pdf#page=42>); class solutions p.19 |
| 59 | [12](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=12>) | Pollution and a rare disease rate | One-sided proportion/binomial test; normal approximation versus discrete exact calibration. | [HT pp.20,22–26,65](<../Mastrantonio/slides/hypothesis testing.pdf#page=20>); class solutions pp.20–21 |
| 60 | [12](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=12>) | Eyeglass-lens mean thickness test | Two-sided mean test with estimated variance; exact t under normality or large-sample approximation. | [HT pp.42–43,64](<../Mastrantonio/slides/hypothesis testing.pdf#page=42>); [M11 p.34](<../Bibbona/empty slides/MMCS11.pdf#page=34>) |
| 61 | [12](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=12>) | Is the blood-type proportion different from forty percent? | Two-sided Bernoulli proportion test; significance-level comparison. | [HT pp.22–26,52–55,65](<../Mastrantonio/slides/hypothesis testing.pdf#page=22>) |
| 62 | [12–13](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=12>) | Poisson model for aluminium-bar flaws | Grouped observed/expected counts; chi-square goodness of fit, tail bins and expected-count adequacy. | G02; [M9 pp.20–22](<../Bibbona/empty slides/MMCS9.pdf#page=20>); class solutions p.22 |
| 63 | [13](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=13>) | Mother's age and low birth weight | Contingency-table independence test; expected counts and degrees of freedom. | G02; [M5 pp.5–14](<../Bibbona/empty slides/MMCS5.pdf#page=5>); class solutions p.22 |
| 64 | [13](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=13>) | Uniform goodness of fit from ordered observations | ECDF distances on both sides of each jump; Kolmogorov–Smirnov test. | G02; [SS pp.8–10](<../Mastrantonio/slides/Sample statistics.pdf#page=8>); K-S table; class solutions p.23 |
| 65 | [13](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=13>) | Normal goodness of fit from grouped counts | Normal fitted-bin probabilities; chi-square GOF and degrees-of-freedom adjustment for estimated parameters. | G02; [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>) |
| 66 | [13](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=13>) | Hypertension and smoking categories, table version | Chi-square contingency-table independence; verify inconsistent printed sample totals. | G02; class exercise 63 and solutions p.22 |
| 67 | [13–14](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=13>) | Normal goodness of fit with ambiguous dispersion wording | Grouped chi-square GOF; source says adjusted variance 15 while related exercise 65 says standard deviation 15. | G02; [M10 pp.10–17](<../Bibbona/empty slides/MMCS10.pdf#page=10>) |
| 68 | [14](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=14>) | Hypertension and smoking categories, prose version | Same contingency reasoning with changed cell counts and inconsistent printed totals; do not silently merge with 66. | G02; class exercise 63 and solutions p.22 |
| 71 | [14](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=14>) | Side-effect probability confidence intervals | Approximate one-/two-sided proportion intervals and tail critical values. | [HT pp.22–26,56–62,65](<../Mastrantonio/slides/hypothesis testing.pdf#page=22>); class solutions p.24 |
| 72 | [14–15](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=14>) | Halve a normal mean interval's width | Width proportional to inverse square root of n; multiply sample size by four. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [MC p.29](<../Mastrantonio/slides/monte carlo short.pdf#page=29>); class solutions p.24 |
| 73 | [15](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=15>) | Estimate a high-temperature entry probability | Define Bernoulli indicators and estimate a proportion rather than fitting a full temperature law. | [M9 pp.3–10](<../Bibbona/empty slides/MMCS9.pdf#page=3>); [PE pp.14–20](<../Mastrantonio/slides/Point Estimate.pdf#page=14>); [SS pp.3–7](<../Mastrantonio/slides/Sample statistics.pdf#page=3>) |
| 74 | [15–16](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=15>) | Repeated geometric waiting with a beta prior | Beta–geometric conjugacy, prior mean/variance elicitation and posterior summaries. | [M9 pp.15–19](<../Bibbona/empty slides/MMCS9.pdf#page=15>); [M10 pp.27–28](<../Bibbona/empty slides/MMCS10.pdf#page=27>); G01; class solutions p.25 |
| 75 | [16](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=16>) | Precise electrical-scale mean intervals | Known-variance normal mean intervals at two confidence levels. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [HT pp.56–62,64](<../Mastrantonio/slides/hypothesis testing.pdf#page=56>); class solutions p.25 |
| 76 | [16](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=16>) | Two-stage sample-size planning with unknown variance | Pilot sample estimates dispersion; approximate required n for a maximum interval width. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [HT pp.56–64](<../Mastrantonio/slides/hypothesis testing.pdf#page=56>); class solutions p.26 |
| 77 | [16](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=16>) | Water percentage from ten chemistry measurements | Student-t mean confidence interval under normality. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [HT pp.56–64](<../Mastrantonio/slides/hypothesis testing.pdf#page=56>); class solutions p.26 |
| 78 | [16–17](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=16>) | Compare production-machine mean weights | Independent mean difference; large-sample interval with two estimated variances; pooled equality must not be assumed without justification. | [SS pp.13–14](<../Mastrantonio/slides/Sample statistics.pdf#page=13>); [HT pp.65–66](<../Mastrantonio/slides/hypothesis testing.pdf#page=65>); class solutions p.26 |
| 79 | [17](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=17>) | Lung-cancer mortality proportion and additional sampling | Proportion estimate, normal interval half-width and required additional sample size. | [HT pp.22–26,56–62,65](<../Mastrantonio/slides/hypothesis testing.pdf#page=22>); class solutions p.27 |
| 80 | [17](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=17>) | Exponential battery mean confidence interval | Sum of exponentials gives gamma; chi-square pivot and reciprocal interval bounds. | [M10 pp.22,25–26](<../Bibbona/empty slides/MMCS10.pdf#page=22>); G04; class solutions p.27 |
| 81 | [17](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=17>) | Choose between equally risky estimators | MSE equals variance plus squared bias; a tie need not imply identical bias. | [PE pp.38–40](<../Mastrantonio/slides/Point Estimate.pdf#page=38>); class solutions p.27 |
| 82 | [17](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=17>) | Bayesian Poisson accident rate with an exponential prior | Exponential prior is a gamma special case; gamma posterior mean versus MLE. | [M10 pp.25–26](<../Bibbona/empty slides/MMCS10.pdf#page=25>); [PE pp.26–27](<../Mastrantonio/slides/Point Estimate.pdf#page=26>); G01; class solutions p.28 |
| 83 | [17–18](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=17>) | Normal-test p-values for three sample means | Standardize a known-variance sample mean and distinguish one-/two-sided alternatives if unspecified. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [HT pp.52–55,64](<../Mastrantonio/slides/hypothesis testing.pdf#page=52>); class solutions p.29 |
| 84 | [18](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=18>) | Is the mean salmon weight below the advertised minimum? | Left-sided known-variance normal test and p-value at two significance levels. | [HT pp.27–31,52–55,64](<../Mastrantonio/slides/hypothesis testing.pdf#page=27>); class solutions p.29 |
| 85 | [18](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=18>) | Phenobarbital capsule mean claim | Two-sided Student-t test for an unknown-variance normal mean. | [HT pp.42–43,52–55,64](<../Mastrantonio/slides/hypothesis testing.pdf#page=42>); class solutions p.30 |
| 86 | [18](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=18>) | Fuel mileage below an advertised lower bound | One-sided t test and normal-population assumption for a small sample. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [HT pp.42–43,64](<../Mastrantonio/slides/hypothesis testing.pdf#page=42>); class solutions p.30 |
| 87 | [18–19](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=18>) | Compare engineering graduates' mean starting salaries | Two independent mean tests; pooled t requires an equal-variance assumption; otherwise use an appropriate unequal-variance approximation. | [SS pp.13–14](<../Mastrantonio/slides/Sample statistics.pdf#page=13>); [HT pp.65–66](<../Mastrantonio/slides/hypothesis testing.pdf#page=65>) |
| 88 | [19](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=19>) | Are fewer than forty-five percent of ambulance calls life-threatening? | One-sided proportion test and decisions at two alpha levels. | [HT pp.22–26,52–55,65](<../Mastrantonio/slides/hypothesis testing.pdf#page=22>); class solutions p.31 |
| 89 | [19](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=19>) | Exponential goodness of fit for vacuum-tube lifetimes | Exponential bin probabilities and chi-square GOF; printed observed counts do not sum to the claimed 100. | [M10 pp.18–21](<../Bibbona/empty slides/MMCS10.pdf#page=18>); G02; class solutions p.31 |
| 90 | [19](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf#page=19>) | Birthweight and infant survival | Two-by-two contingency-table independence and chi-square statistic. | G02; class solutions p.32 |

### Additional inference collection

Source: [Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf>). **43 numbered items.**

Printed numbering restarts three times: **P1–P12**, **I1–I15**, **H1–H16**. Printed questions/short answers occupy pp.1–9; selected handwritten solutions occupy pp.10–25 and are indexed below. These section prefixes are navigation labels added here.

| Original item | PDF page(s) | Descriptive name | Concepts used | Lecture pages / support |
| --- | --- | --- | --- | --- |
| P:1 | [1](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=1>) | Sample size for a normal or unspecified population mean | Normal quantile accuracy versus distribution-free Chebyshev bound. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [M8 pp.20–22](<../Bibbona/empty slides/MMCS8.pdf#page=20>); [HT p.64](<../Mastrantonio/slides/hypothesis testing.pdf#page=64>) |
| P:2 | [1](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=1>) | Uniform symmetric-support MLE | Likelihood support constraint; maximum absolute observation. | [PE pp.14–20](<../Mastrantonio/slides/Point Estimate.pdf#page=14>); [M10 pp.3–9](<../Bibbona/empty slides/MMCS10.pdf#page=3>); [SS pp.16–17](<../Mastrantonio/slides/Sample statistics.pdf#page=16>) |
| P:3 | [1](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=1>) | Uniform endpoint: mean versus maximum estimates | Boundary MLE; order-statistic moments; bias correction and MSE comparison. | [SS pp.16–17](<../Mastrantonio/slides/Sample statistics.pdf#page=16>); [PE pp.19–20,32–40](<../Mastrantonio/slides/Point Estimate.pdf#page=19>) |
| P:4 | [1](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=1>) | Moment estimate for a symmetric uniform endpoint | First moment is uninformative; equate the second raw moment and select a positive root. | [M10 pp.3–9](<../Bibbona/empty slides/MMCS10.pdf#page=3>); [PE pp.5–6](<../Mastrantonio/slides/Point Estimate.pdf#page=5>) |
| P:5 | [1–2](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=1>) | Power-density likelihood and moment estimates | Score equation versus first-moment equation; parameter/support restrictions. | [PE pp.5–6,14–20](<../Mastrantonio/slides/Point Estimate.pdf#page=5>) |
| P:6 | [2](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=2>) | Gamma-shaped density rate MLE | Product likelihood with known shape; score equation and rate parameter. | [M10 pp.25–26](<../Bibbona/empty slides/MMCS10.pdf#page=25>); [PE pp.14–20,30](<../Mastrantonio/slides/Point Estimate.pdf#page=14>) |
| P:7 | [2](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=2>) | Squared exponential mean parameter | MLE and moment estimate; bias of squared sample mean and correction. | [M10 pp.18–21](<../Bibbona/empty slides/MMCS10.pdf#page=18>); [PE pp.5–6,14–20,32–40](<../Mastrantonio/slides/Point Estimate.pdf#page=5>) |
| P:8 | [2](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=2>) | Compare four linear mean estimators | Sum of weights for unbiasedness; squared weights for variance and MSE. | [M8 pp.12,18,25–26](<../Bibbona/empty slides/MMCS8.pdf#page=12>); [PE pp.32–40](<../Mastrantonio/slides/Point Estimate.pdf#page=32>) |
| P:9 | [2–3](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=2>) | Weighted exponential observations | Bias and variance of two weighted estimates of the exponential mean. | [M10 pp.18–21](<../Bibbona/empty slides/MMCS10.pdf#page=18>); [PE pp.32–40](<../Mastrantonio/slides/Point Estimate.pdf#page=32>) |
| P:10 | [3](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=3>) | Sum versus scaled observation for a Poisson target | Common bias and different variances/MSE; independent-sum variance. | [M9 pp.20–23](<../Bibbona/empty slides/MMCS9.pdf#page=20>); [PE pp.32–40](<../Mastrantonio/slides/Point Estimate.pdf#page=32>) |
| P:11 | [3](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=3>) | Asymptotic unbiasedness of a scaled uniform sum | Estimator expectation, finite-n bias correction and limiting bias. | [M10 pp.3–9](<../Bibbona/empty slides/MMCS10.pdf#page=3>); [PE pp.32–37](<../Mastrantonio/slides/Point Estimate.pdf#page=32>); [M11 p.27](<../Bibbona/empty slides/MMCS11.pdf#page=27>) |
| P:12 | [3](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=3>) | Likelihood over three discrete parameter values | Construct joint density, evaluate a finite parameter set, and compare likelihood values. | [PE pp.14–23](<../Mastrantonio/slides/Point Estimate.pdf#page=14>) |
| I:1 | [3](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=3>) | Instrument measurements: normal mean and variance intervals | Corrected variance, Student-t mean pivot, chi-square variance pivot. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [HT pp.59–64](<../Mastrantonio/slides/hypothesis testing.pdf#page=59>) |
| I:2 | [3–4](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=3>) | Interval width, confidence level and sample size | Unknown-variance mean interval; invert t critical value/width; approximate design with a pilot estimate. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [HT pp.56–64](<../Mastrantonio/slides/hypothesis testing.pdf#page=56>) |
| I:3 | [4](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=4>) | Proportion receiving more than fifteen daily emails | Sample proportion and approximate two-sided normal interval. | [HT pp.22–26,56–62,65](<../Mastrantonio/slides/hypothesis testing.pdf#page=22>) |
| I:4 | [4](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=4>) | Recover poll size from its margin of error | Invert normal proportion half-width and use the stated confidence level. | [HT pp.22–26,65](<../Mastrantonio/slides/hypothesis testing.pdf#page=22>) |
| I:5 | [4](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=4>) | Packaging times from two machines | Mean-difference interval; independent samples; pooled t under equal normal variances. | [SS pp.13–14](<../Mastrantonio/slides/Sample statistics.pdf#page=13>); [HT p.66](<../Mastrantonio/slides/hypothesis testing.pdf#page=66>) |
| I:6 | [4](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=4>) | Difference of vegetarian proportions | Independent Bernoulli proportions and asymptotic variance of their difference; extension of single-proportion methods. | [HT pp.22–26,65](<../Mastrantonio/slides/hypothesis testing.pdf#page=22>); [M8 pp.25–26](<../Bibbona/empty slides/MMCS8.pdf#page=25>) |
| I:7 | [4–5](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=4>) | Chemical pH: interval and design | Known-variance mean interval, required n, then unknown-variance t method if requested. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [HT pp.56–64](<../Mastrantonio/slides/hypothesis testing.pdf#page=56>) |
| I:8 | [5](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=5>) | Proportion of foreign residents | Approximate normal confidence interval for a Bernoulli probability. | [HT pp.22–26,65](<../Mastrantonio/slides/hypothesis testing.pdf#page=22>) |
| I:9 | [5](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=5>) | Infer confidence level from a reported mean interval | Recover t critical value from half-width and compute its central probability. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [HT pp.56–64](<../Mastrantonio/slides/hypothesis testing.pdf#page=56>) |
| I:10 | [5](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=5>) | Additional chip inspections for a target proportion precision | Pilot proportion; normal interval width; total versus additional n. | [HT pp.22–26,65](<../Mastrantonio/slides/hypothesis testing.pdf#page=22>) |
| I:11 | [5](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=5>) | IQ mean: two-sided and lower confidence bounds | Student-t mean intervals and one-sided quantiles. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [HT pp.56–64](<../Mastrantonio/slides/hypothesis testing.pdf#page=56>) |
| I:12 | [5](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=5>) | Plan a television-viewing proportion survey | Worst-case Bernoulli variance and sample-size inversion for prescribed error. | [HT pp.22–26,65](<../Mastrantonio/slides/hypothesis testing.pdf#page=22>) |
| I:13 | [5–6](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=5>) | Male-birth proportion at two confidence levels | Normal proportion intervals and the effect of confidence on width. | [HT pp.22–26,65](<../Mastrantonio/slides/hypothesis testing.pdf#page=22>) |
| I:14 | [6](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=6>) | Pooled variance as an unbiased minimum-variance combination | Normal variance sampling moments, weighted independent estimators and optimization. | [SS pp.11–14](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [PE pp.32–40](<../Mastrantonio/slides/Point Estimate.pdf#page=32>); [HT p.66](<../Mastrantonio/slides/hypothesis testing.pdf#page=66>) |
| I:15 | [6](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=6>) | Normal data: known/unknown variance mean and variance intervals | Z, t and chi-square pivots; significance/confidence wording in source is inconsistent. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [HT pp.59–64](<../Mastrantonio/slides/hypothesis testing.pdf#page=59>) |
| H:1 | [6–7](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=6>) | Normal mean tests with known/unknown variance and a fixed critical region | Z versus t, test rejection rule, size and power. | [HT pp.13–31,42–43,64](<../Mastrantonio/slides/hypothesis testing.pdf#page=13>) |
| H:2 | [7](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=7>) | Left-sided normal-mean p-value | Studentized mean and left Student-t tail. | [HT pp.42–43,52–55,64](<../Mastrantonio/slides/hypothesis testing.pdf#page=42>) |
| H:3 | [7](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=7>) | Confidence interval and matching normal-mean test | Unknown-variance t interval and test inversion. | [HT pp.42–43,56–64](<../Mastrantonio/slides/hypothesis testing.pdf#page=42>) |
| H:4 | [7](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=7>) | Sample size controlling a Type II error | Normal power function; left/one-sided critical rule and solve for n. | [HT pp.27–31,47–48](<../Mastrantonio/slides/hypothesis testing.pdf#page=27>) |
| H:5 | [7](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=7>) | Estimated-variance sample size for target power | Pilot standard deviation and approximate normal power/sample-size planning. | [HT pp.31,47–48,64](<../Mastrantonio/slides/hypothesis testing.pdf#page=31>) |
| H:6 | [7](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=7>) | Airline loyalty enrollment proportion | Two-sided Bernoulli proportion test and approximate p-value. | [HT pp.22–26,52–55,65](<../Mastrantonio/slides/hypothesis testing.pdf#page=22>) |
| H:7 | [7–8](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=7>) | Test a normal mean and variance; false acceptance | Student-t/large-sample mean test, chi-square variance test, Type II probability at an alternative. | [HT pp.13–21,42–46,64](<../Mastrantonio/slides/hypothesis testing.pdf#page=13>) |
| H:8 | [8](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=8>) | Compare insect-spray success proportions | Two-proportion asymptotic test/p-value; use a pooled null proportion when appropriate. | [HT pp.22–26,52–55,65](<../Mastrantonio/slides/hypothesis testing.pdf#page=22>); two-proportion extension |
| H:9 | [8](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=8>) | Compare two blood-pressure devices | Check paired versus independent design before selecting a t test; power calculation depends on that design. | [HT pp.7,42–43,66](<../Mastrantonio/slides/hypothesis testing.pdf#page=7>); [SS pp.13–14](<../Mastrantonio/slides/Sample statistics.pdf#page=13>) |
| H:10 | [8](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=8>) | Bernoulli sum with a proposed critical region | Exact binomial rejection probability; level and power at a specified alternative. | [M9 pp.5–10](<../Bibbona/empty slides/MMCS9.pdf#page=5>); [HT pp.12–20](<../Mastrantonio/slides/hypothesis testing.pdf#page=12>) |
| H:11 | [8](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=8>) | Has an Internet provider's market share increased? | One-sided proportion test with a specified null probability. | [HT pp.22–26,52–55,65](<../Mastrantonio/slides/hypothesis testing.pdf#page=22>) |
| H:12 | [8–9](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=8>) | Poisson test based on a single count | Compute Type I and Type II errors for a discrete rejection event. | [M9 pp.20–22](<../Bibbona/empty slides/MMCS9.pdf#page=20>); [HT pp.12–20](<../Mastrantonio/slides/hypothesis testing.pdf#page=12>) |
| H:13 | [9](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=9>) | Mercury in fish: mean test and critical-region significance | Normal/t sampling law and probability of rejection under the null. | [HT pp.13–21,42–43,64](<../Mastrantonio/slides/hypothesis testing.pdf#page=13>) |
| H:14 | [9](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=9>) | Compare normal mean tests and test a variance | Known/unknown variance distinction; chi-square variance test. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [HT pp.42–46,64](<../Mastrantonio/slides/hypothesis testing.pdf#page=42>) |
| H:15 | [9](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=9>) | Check normality, then test mean and variance | Kolmogorov–Smirnov normality check plus Z/chi-square inference; fitted-parameter K-S calibration needs care. | G02; [HT p.64](<../Mastrantonio/slides/hypothesis testing.pdf#page=64>); K-S table |
| H:16 | [9](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=9>) | Fair-die goodness of fit | Multinomial observed/expected counts and chi-square GOF. | G02; [M2 pp.2–3](<../Bibbona/empty slides/MMCS2.pdf#page=2>) |

### Bias, MSE and Cramer–Rao

Source: [Mastrantonio/exercises/bias MSE Cramer-Rao - exercises.pdf](<../Mastrantonio/exercises/bias MSE Cramer-Rao - exercises.pdf>). **20 numbered items.**

Includes formula reminders and short answer checks. Difficulty markers are those printed in the source; they do not establish exam scope.

| Original item | PDF page(s) | Descriptive name | Concepts used | Lecture pages / support |
| --- | --- | --- | --- | --- |
| 1 | [1](<../Mastrantonio/exercises/bias MSE Cramer-Rao - exercises.pdf#page=1>) | Five estimators of a common mean | Expectation, linearity, independence, squared weights, bias and MSE. | [M8 pp.12,18,25](<../Bibbona/empty slides/MMCS8.pdf#page=12>); [PE pp.32–40](<../Mastrantonio/slides/Point Estimate.pdf#page=32>) |
| 2 | [2](<../Mastrantonio/exercises/bias MSE Cramer-Rao - exercises.pdf#page=2>) | Bernoulli sample mean versus shrinkage estimate | Binomial moments, bias/variance/MSE, risk depending on the true p. | [M9 pp.3–10](<../Bibbona/empty slides/MMCS9.pdf#page=3>); [PE pp.32–40](<../Mastrantonio/slides/Point Estimate.pdf#page=32>) |
| 3 | [2](<../Mastrantonio/exercises/bias MSE Cramer-Rao - exercises.pdf#page=2>) | Combine two laboratories' mean estimates | Unbiased weighted mean, variance minimization and precision-based weighting. | [M8 pp.12,25–26](<../Bibbona/empty slides/MMCS8.pdf#page=12>); [PE pp.38–40](<../Mastrantonio/slides/Point Estimate.pdf#page=38>) |
| 4 | [2](<../Mastrantonio/exercises/bias MSE Cramer-Rao - exercises.pdf#page=2>) | Estimate an exponential mean | Exponential mean-parameter likelihood; compare single observation versus sample mean MSE. | [M10 pp.18–21](<../Bibbona/empty slides/MMCS10.pdf#page=18>); [PE pp.14–20,32–40](<../Mastrantonio/slides/Point Estimate.pdf#page=14>) |
| 5 | [3](<../Mastrantonio/exercises/bias MSE Cramer-Rao - exercises.pdf#page=3>) | Poisson information and an inefficient two-observation mean | Log-likelihood second derivative; Cramer–Rao bound and relative efficiency. | [PE pp.41–52](<../Mastrantonio/slides/Point Estimate.pdf#page=41>) |
| 6 | [3](<../Mastrantonio/exercises/bias MSE Cramer-Rao - exercises.pdf#page=3>) | Normal information and an affine mean target | Known-variance location information; derivative of target expectation in the bound. | [PE pp.41–48](<../Mastrantonio/slides/Point Estimate.pdf#page=41>); [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>) |
| 7 | [3](<../Mastrantonio/exercises/bias MSE Cramer-Rao - exercises.pdf#page=3>) | Bernoulli efficient estimate and worst-case precision | Bernoulli information; sample proportion attains the bound; maximize p(1−p) to plan n. | [M9 pp.3–10](<../Bibbona/empty slides/MMCS9.pdf#page=3>); [PE pp.41–48](<../Mastrantonio/slides/Point Estimate.pdf#page=41>) |
| 8 | [3](<../Mastrantonio/exercises/bias MSE Cramer-Rao - exercises.pdf#page=3>) | Moment estimator of a uniform endpoint | First-moment matching, unbiasedness and MSE of twice the mean. | [M10 pp.3–9](<../Bibbona/empty slides/MMCS10.pdf#page=3>); [PE pp.5–6,32–40](<../Mastrantonio/slides/Point Estimate.pdf#page=5>) |
| 9 | [4](<../Mastrantonio/exercises/bias MSE Cramer-Rao - exercises.pdf#page=4>) | Estimate normal variance when the mean is known | Squared-normal chi-square law; bias/MSE and information for a variance parameter. | [D pp.27–29](<../Mastrantonio/slides/Distributions.pdf#page=27>); [PE pp.34,41–48](<../Mastrantonio/slides/Point Estimate.pdf#page=34>) |
| 10 | [4](<../Mastrantonio/exercises/bias MSE Cramer-Rao - exercises.pdf#page=4>) | Bias/MSE definitions and true-or-false claims | Recover variance or risk from bias and MSE; biased does not automatically mean worse. | [PE pp.32–40](<../Mastrantonio/slides/Point Estimate.pdf#page=32>) |
| 11 | [4](<../Mastrantonio/exercises/bias MSE Cramer-Rao - exercises.pdf#page=4>) | Optimize a residual-sum-of-squares variance estimator | Chi-square moments, bias/MSE as a function of scaling, biased minimum-risk versus unbiased scaling. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [PE pp.35–40](<../Mastrantonio/slides/Point Estimate.pdf#page=35>) |
| 12 | [5](<../Mastrantonio/exercises/bias MSE Cramer-Rao - exercises.pdf#page=5>) | Uniform maximum, bias correction and invalid regular CR comparison | Order-statistic PDF, moments, boundary MLE and support-dependent regularity failure. | [SS pp.16–17](<../Mastrantonio/slides/Sample statistics.pdf#page=16>); [PE pp.19–20,32–45](<../Mastrantonio/slides/Point Estimate.pdf#page=19>) |
| 13 | [5](<../Mastrantonio/exercises/bias MSE Cramer-Rao - exercises.pdf#page=5>) | Exponential rate MLE bias and correction | Reciprocal-gamma moments, rate MLE, unbiased correction and Cramer–Rao comparison. | [M10 pp.18–21,25–26](<../Bibbona/empty slides/MMCS10.pdf#page=18>); [PE pp.14–20,32–48](<../Mastrantonio/slides/Point Estimate.pdf#page=14>) |
| 14 | [5](<../Mastrantonio/exercises/bias MSE Cramer-Rao - exercises.pdf#page=5>) | Estimate a squared-lifetime scale | Transform X² to an exponential, maximize its original likelihood, compute MSE/information. | [M6 pp.4–9](<../Bibbona/empty slides/MMCS6.pdf#page=4>); [M10 pp.18–21](<../Bibbona/empty slides/MMCS10.pdf#page=18>); [PE pp.14–20,32–48](<../Mastrantonio/slides/Point Estimate.pdf#page=14>) |
| 15 | [6](<../Mastrantonio/exercises/bias MSE Cramer-Rao - exercises.pdf#page=6>) | Normal two-parameter information matrix | Mean/variance cross derivatives, inverse Fisher matrix and individual lower bounds. | [PE pp.46–48](<../Mastrantonio/slides/Point Estimate.pdf#page=46>); [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>) |
| 16 | [6](<../Mastrantonio/exercises/bias MSE Cramer-Rao - exercises.pdf#page=6>) | Estimate a zero-call probability | Indicator mean and Bernoulli variance; transformed-target Cramer–Rao bound and efficiency. | [M9 pp.3,20–22](<../Bibbona/empty slides/MMCS9.pdf#page=3>); [PE pp.41–48](<../Mastrantonio/slides/Point Estimate.pdf#page=41>) |
| 17 | [6](<../Mastrantonio/exercises/bias MSE Cramer-Rao - exercises.pdf#page=6>) | Shrink a normal sample mean toward zero | Bias–variance risk; optimize tuning depending on an unknown parameter; compare risk ranges. | [PE pp.32–40](<../Mastrantonio/slides/Point Estimate.pdf#page=32>); [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>) |
| 18 | [7](<../Mastrantonio/exercises/bias MSE Cramer-Rao - exercises.pdf#page=7>) | Unequal-precision normal measurements | Independent non-iid likelihood; inverse-variance weighted mean and total information. | [M8 pp.12,25–26](<../Bibbona/empty slides/MMCS8.pdf#page=12>); [PE pp.14–19,41–46](<../Mastrantonio/slides/Point Estimate.pdf#page=14>) |
| 19 | [7](<../Mastrantonio/exercises/bias MSE Cramer-Rao - exercises.pdf#page=7>) | Estimate the square of an exponential mean | Gamma raw moments, bias-corrected squared mean, transformed-target information bound and variance. | [M10 pp.25–26](<../Bibbona/empty slides/MMCS10.pdf#page=25>); [PE pp.32–48](<../Mastrantonio/slides/Point Estimate.pdf#page=32>) |
| 20 | [7](<../Mastrantonio/exercises/bias MSE Cramer-Rao - exercises.pdf#page=7>) | Estimate the square of a normal mean | Normal-square moments, subtract known sampling variance for unbiasedness, compare MSE and CR bound. | [SS pp.11–12](<../Mastrantonio/slides/Sample statistics.pdf#page=11>); [PE pp.32–48](<../Mastrantonio/slides/Point Estimate.pdf#page=32>) |

### Hypothesis testing and likelihood ratio

Source: [Mastrantonio/exercises/hypothesis testing - exercises.pdf](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf>). **26 numbered items.**

Includes formula reminders and short answer checks. Difficulty markers are those printed in the source; they do not establish exam scope.

| Original item | PDF page(s) | Descriptive name | Concepts used | Lecture pages / support |
| --- | --- | --- | --- | --- |
| 1 | [1–2](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf#page=1>) | Formulate null and alternative hypotheses | Parameter, point/one-sided hypotheses and limits of accepting a null. | [HT pp.9–12](<../Mastrantonio/slides/hypothesis testing.pdf#page=9>) |
| 2 | [2](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf#page=2>) | Coin test with ten trials | Exact binomial Type I/II errors, power, level and conservative threshold selection. | [M9 pp.5–10](<../Bibbona/empty slides/MMCS9.pdf#page=5>); [HT pp.12–20](<../Mastrantonio/slides/hypothesis testing.pdf#page=12>) |
| 3 | [2](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf#page=2>) | Single-uniform-observation endpoint test | Piecewise power function and supremum under a composite null. | [M10 pp.3–9](<../Bibbona/empty slides/MMCS10.pdf#page=3>); [HT pp.13–20](<../Mastrantonio/slides/hypothesis testing.pdf#page=13>) |
| 4 | [2](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf#page=2>) | Known-variance normal mean tests | One-/two-sided Z rejection rules and power at an alternative. | [HT pp.21,27–31,64](<../Mastrantonio/slides/hypothesis testing.pdf#page=21>) |
| 5 | [2](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf#page=2>) | Underweight products: two-sided versus one-sided t tests | Unknown-variance normal mean and different Student-t tails. | [HT pp.42–43,64](<../Mastrantonio/slides/hypothesis testing.pdf#page=42>) |
| 6 | [3](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf#page=3>) | Bottle-fill variability threshold | One-sided normal-variance chi-square test at two significance levels. | [HT pp.44–46,64](<../Mastrantonio/slides/hypothesis testing.pdf#page=44>) |
| 7 | [3](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf#page=3>) | Referendum proportion by two standard-error formulas | Null versus plug-in standard error, normal approximation and significance choices. | [HT pp.22–26,65](<../Mastrantonio/slides/hypothesis testing.pdf#page=22>) |
| 8 | [3](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf#page=3>) | Sample size for a target normal-test power | One-sided power curve, quantile algebra and round n upward. | [HT pp.27–31,47–48](<../Mastrantonio/slides/hypothesis testing.pdf#page=27>) |
| 9 | [3](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf#page=3>) | Likelihood ratio for two possible normal means | Finite parameter space, simple hypotheses, LR threshold and Type II error. | [PE pp.22–23](<../Mastrantonio/slides/Point Estimate.pdf#page=22>); [HT pp.33,36,38–40](<../Mastrantonio/slides/hypothesis testing.pdf#page=33>) |
| 10 | [4](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf#page=4>) | Compare two production-line means with known variances | Independent mean-difference normal law; two-sided and shifted one-sided tests. | [SS pp.13–14](<../Mastrantonio/slides/Sample statistics.pdf#page=13>); [HT p.65](<../Mastrantonio/slides/hypothesis testing.pdf#page=65>) |
| 11 | [4](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf#page=4>) | Calibrate an exact two-sided binomial test | Symmetric rejection tails, attainable size, power and Type II error. | [HT pp.12–20](<../Mastrantonio/slides/hypothesis testing.pdf#page=12>); [M9 pp.5–10](<../Bibbona/empty slides/MMCS9.pdf#page=5>) |
| 12 | [4](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf#page=4>) | Exponential-mean LRT and chi-square pivot | Constrained/unconstrained likelihood; two-sided versus one-sided LR; gamma sum and chi-square quantiles. | [M10 pp.22,25–26](<../Bibbona/empty slides/MMCS10.pdf#page=22>); [HT pp.36–37](<../Mastrantonio/slides/hypothesis testing.pdf#page=36>) |
| 13 | [5](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf#page=5>) | Poisson server-failure LRT | Independent Poisson sum, worst-case boundary of composite null, discrete critical values and power. | [HT pp.49–51](<../Mastrantonio/slides/hypothesis testing.pdf#page=49>); [M9 pp.20–23](<../Bibbona/empty slides/MMCS9.pdf#page=20>) |
| 14 | [5](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf#page=5>) | Uniform endpoint LRT using the maximum | Parameter-dependent support, order-statistic CDF, critical threshold and power. | [SS pp.16–17](<../Mastrantonio/slides/Sample statistics.pdf#page=16>); [PE pp.19–20](<../Mastrantonio/slides/Point Estimate.pdf#page=19>); [HT pp.13–20,36](<../Mastrantonio/slides/hypothesis testing.pdf#page=13>) |
| 15 | [5](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf#page=5>) | One-sided unknown-variance normal LRT | Constrained MLE, LR as a monotone function of t, one-sided Student-t threshold. | [HT pp.36,41–43,64](<../Mastrantonio/slides/hypothesis testing.pdf#page=36>) |
| 16 | [6](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf#page=6>) | Compare one-/two-sided normal power curves | Exact normal tails; directionality, power and unbiased-test definition. | [HT pp.13–20,27–35](<../Mastrantonio/slides/hypothesis testing.pdf#page=13>) |
| 17 | [6](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf#page=6>) | Is customer satisfaction above one half? | One-sided proportion test; approximate power under an alternative and sample-size design. | [HT pp.22–26,31,65](<../Mastrantonio/slides/hypothesis testing.pdf#page=22>) |
| 18 | [6](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf#page=6>) | Variance LRT with known normal mean | MLE of variance, constrained LR and chi-square with n rather than n−1 degrees of freedom. | [D pp.27–29](<../Mastrantonio/slides/Distributions.pdf#page=27>); [PE p.34](<../Mastrantonio/slides/Point Estimate.pdf#page=34>); [HT pp.36,44–46](<../Mastrantonio/slides/hypothesis testing.pdf#page=36>) |
| 19 | [7](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf#page=7>) | Two simple exponential-mean hypotheses | Neyman–Pearson/LR reasoning, gamma sum tails and reversal of direction. | [HT pp.33,36](<../Mastrantonio/slides/hypothesis testing.pdf#page=33>); [M10 pp.22,25–26](<../Bibbona/empty slides/MMCS10.pdf#page=22>) |
| 20 | [7](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf#page=7>) | Is an equal-tail variance test unbiased? | Chi-square variance-test power at variance ratios; equal tails need not reproduce LR optimality. | [HT pp.35,44–46](<../Mastrantonio/slides/hypothesis testing.pdf#page=35>) |
| 21 | [7](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf#page=7>) | Compare task-completion times with two software packages | Known-variance two-sample Z test, directional alternative and power. | [SS pp.13–14](<../Mastrantonio/slides/Sample statistics.pdf#page=13>); [HT pp.31,65](<../Mastrantonio/slides/hypothesis testing.pdf#page=31>) |
| 22 | [8](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf#page=8>) | Compare catalyst yields with equal unknown variances | Pooled variance, two-sample Student t and one-/two-sided critical values. | [SS pp.13–14](<../Mastrantonio/slides/Sample statistics.pdf#page=13>); [HT p.66](<../Mastrantonio/slides/hypothesis testing.pdf#page=66>) |
| 23 | [8](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf#page=8>) | Before/after blood pressure: paired versus independent tests | Form within-patient differences; paired t; distinguish from an independent pooled t design. | [HT pp.7,42–43,66](<../Mastrantonio/slides/hypothesis testing.pdf#page=7>) |
| 24 | [8](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf#page=8>) | Plan equal group sizes for two-mean power | Difference-of-means standard error, two-sided normal power and approximate n. | [SS pp.13–14](<../Mastrantonio/slides/Sample statistics.pdf#page=13>); [HT pp.31,47–48,65](<../Mastrantonio/slides/hypothesis testing.pdf#page=31>) |
| 25 | [9](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf#page=9>) | Allocate a fixed budget between two populations | Minimize independent mean-difference variance; unequal group allocation and resulting power. | [M8 pp.12,25–26](<../Bibbona/empty slides/MMCS8.pdf#page=12>); [HT pp.31,65](<../Mastrantonio/slides/hypothesis testing.pdf#page=31>) |
| 26 | [9](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf#page=9>) | Two-mean equality LRT with known common variance | Constrained common-mean MLE, weighted grand mean, LR and normal critical rule. | [PE pp.14–25](<../Mastrantonio/slides/Point Estimate.pdf#page=14>); [HT pp.36–40,65](<../Mastrantonio/slides/hypothesis testing.pdf#page=36>) |

### Continuous-variable proofs

Source: [Bibbona/exercises/exercises_continuous_rv_text.pdf](<../Bibbona/exercises/exercises_continuous_rv_text.pdf>). **7 numbered items.**

The seven original statements are on p.1; selected statements are repeated with handwritten proofs on pp.2–4. Repeated working is not counted as a new question.

| Original item | PDF page(s) | Descriptive name | Concepts used | Lecture pages / support |
| --- | --- | --- | --- | --- |
| 1 | [1](<../Bibbona/exercises/exercises_continuous_rv_text.pdf#page=1>) | Affine transformation of a normal | Derive its mean/variance and Gaussian law. | [M10 pp.15–17](<../Bibbona/empty slides/MMCS10.pdf#page=15>); [D pp.3–4](<../Mastrantonio/slides/Distributions.pdf#page=3>) |
| 2 | [1](<../Bibbona/exercises/exercises_continuous_rv_text.pdf#page=1>) | Linear combination of independent normals | Multiply MGFs or use normal closure and independent variance addition. | [M10 pp.15–16](<../Bibbona/empty slides/MMCS10.pdf#page=15>); [M8 pp.25,38–39](<../Bibbona/empty slides/MMCS8.pdf#page=25>) |
| 3 | [1](<../Bibbona/exercises/exercises_continuous_rv_text.pdf#page=1>) | Minimum of independent exponential clocks | Multiply survival functions; add rates. | [M7 p.2](<../Bibbona/empty slides/MMCS7.pdf#page=2>); [M10 pp.18–19](<../Bibbona/empty slides/MMCS10.pdf#page=18>) |
| 4 | [1–3](<../Bibbona/exercises/exercises_continuous_rv_text.pdf#page=1>) | Probability that a particular clock rings first | Integrate the joint density over a comparison region. | [M5 pp.12–14](<../Bibbona/empty slides/MMCS5.pdf#page=12>); [M10 pp.18–21](<../Bibbona/empty slides/MMCS10.pdf#page=18>); worked pp.2–3 |
| 5 | [1,3](<../Bibbona/exercises/exercises_continuous_rv_text.pdf#page=1>) | Winner identity independent of winning time | Joint event factorization for the winner indicator and minimum time. | [M5 pp.13–14](<../Bibbona/empty slides/MMCS5.pdf#page=13>); [M7 p.2](<../Bibbona/empty slides/MMCS7.pdf#page=2>); worked p.3 |
| 6 | [1,4](<../Bibbona/exercises/exercises_continuous_rv_text.pdf#page=1>) | Gamma MGF and moments | Gamma integral, domain of MGF and derivatives at zero. | [M8 pp.38–39](<../Bibbona/empty slides/MMCS8.pdf#page=38>); [M10 pp.25–26](<../Bibbona/empty slides/MMCS10.pdf#page=25>); worked p.4 |
| 7 | [1,4](<../Bibbona/exercises/exercises_continuous_rv_text.pdf#page=1>) | Sum of two iid exponentials is gamma | Product of independent MGFs and distribution identification. | [M8 pp.38–39](<../Bibbona/empty slides/MMCS8.pdf#page=38>); [M10 pp.21,25–26](<../Bibbona/empty slides/MMCS10.pdf#page=21>); worked p.4 |

## 6. Worked-solution page index

Solution companions answer existing questions. They are not counted as new exercise sets. Numbers are matched to the statement when a handwritten heading disagrees; uncertain handwriting is marked rather than reconstructed.

### [Exercises/Set1_solutions_selected_exercises.pdf](<../Exercises/Set1_solutions_selected_exercises.pdf>) — 24 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Exercises/Set1_solutions_selected_exercises.pdf#page=1>) | Set1 1–2 and 6: product rule; ordered selections without repetition; repeated-object permutations. The colored-block question is printed as (4) here, but matches original Set1 exercise 6. |
| [2](<../Exercises/Set1_solutions_selected_exercises.pdf#page=2>) | Set1 3: worker-job permutations; extension to more workers than jobs using ordered selections. |
| [3](<../Exercises/Set1_solutions_selected_exercises.pdf#page=3>) | Set1 10–11,14,47: gift assignments; quota committees; constrained password setup; multinomial allocation. |
| [4](<../Exercises/Set1_solutions_selected_exercises.pdf#page=4>) | Set1 14 continuation: choose digit/letter subsets, permute, and sum over admissible digit counts. |
| [5](<../Exercises/Set1_solutions_selected_exercises.pdf#page=5>) | Set1 24: three-newspaper Venn diagram and exact-region probabilities. |
| [6](<../Exercises/Set1_solutions_selected_exercises.pdf#page=6>) | Set1 28: combination ratio for one white/two black balls. |
| [7](<../Exercises/Set1_solutions_selected_exercises.pdf#page=7>) | Set1 20: hypergeometric probability for prepared exam questions; all versus at least four. |
| [8](<../Exercises/Set1_solutions_selected_exercises.pdf#page=8>) | Set1 32: at least one mathematician by complement of an all-physicist committee. |
| [9](<../Exercises/Set1_solutions_selected_exercises.pdf#page=9>) | Set1 35: normalize a nonuniform die; sum elementary probabilities. |
| [10](<../Exercises/Set1_solutions_selected_exercises.pdf#page=10>) | Set1 37: probability monotonicity from disjointness and inclusion in a complement. |
| [11](<../Exercises/Set1_solutions_selected_exercises.pdf#page=11>) | Set1 27: special-ball inclusion by combinations, draw-position cases, and symmetry. |
| [12](<../Exercises/Set1_solutions_selected_exercises.pdf#page=12>) | Set1 34: language union/intersection and complement. |
| [13](<../Exercises/Set1_solutions_selected_exercises.pdf#page=13>) | Set1 25: nonconsecutive polygon vertices by symmetry/counting. |
| [14](<../Exercises/Set1_solutions_selected_exercises.pdf#page=14>) | Set1 30: shoes with no/at-least-one/exactly-one complete pair; constrained combinations. |
| [15](<../Exercises/Set1_solutions_selected_exercises.pdf#page=15>) | Set1 44: nonattacking rooks; ordered/unordered sample spaces and row-column constraints. |
| [16](<../Exercises/Set1_solutions_selected_exercises.pdf#page=16>) | Set1 39 and 42(a): safe-code digits; ordered without-replacement sample space. |
| [17](<../Exercises/Set1_solutions_selected_exercises.pdf#page=17>) | Set1 42(b,c): marginal color at a position; joint color probabilities for equal/distinct positions. |
| [18](<../Exercises/Set1_solutions_selected_exercises.pdf#page=18>) | Set1 41: count occupied subsets containing a designated collection of cells. |
| [19](<../Exercises/Set1_solutions_selected_exercises.pdf#page=19>) | Set1 43: grid-path strings; binomial coefficients; factor path counts through an intermediate point. |
| [20](<../Exercises/Set1_solutions_selected_exercises.pdf#page=20>) | Set1 49: identical blackboards; weak/positive integer compositions; stars-and-bars. |
| [21](<../Exercises/Set1_solutions_selected_exercises.pdf#page=21>) | Set1 50: fish-species count vectors; fixed and lower-bounded trout counts; stars-and-bars. |
| [22](<../Exercises/Set1_solutions_selected_exercises.pdf#page=22>) | Set1 13(a,b): linear/circular seating under reversal/rotation equivalence. |
| [23](<../Exercises/Set1_solutions_selected_exercises.pdf#page=23>) | Set1 13(c): adjacency probabilities at a bar and round table. |
| [24](<../Exercises/Set1_solutions_selected_exercises.pdf#page=24>) | Set1 17: independent colored dice; sum disjoint same-color events. |

### [Exercises/Set2_solutions_selected_exercises.pdf](<../Exercises/Set2_solutions_selected_exercises.pdf>) — 13 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Exercises/Set2_solutions_selected_exercises.pdf#page=1>) | Set2 9: independent guessed answers; binomial tail; complement for none/at least one correct. |
| [2](<../Exercises/Set2_solutions_selected_exercises.pdf#page=2>) | Set2 27: evolving urn composition; conditional chain rule for BWWB. |
| [3](<../Exercises/Set2_solutions_selected_exercises.pdf#page=3>) | Set2 4: total probability and Bayes for fair/two-headed/two-tailed coins. |
| [4](<../Exercises/Set2_solutions_selected_exercises.pdf#page=4>) | Set2 16: partition by the first chosen urn; conditional ball-transfer paths. |
| [5](<../Exercises/Set2_solutions_selected_exercises.pdf#page=5>) | Set2 24: urn chosen once; conditional versus unconditional independence; posterior predictive calculation; Bayes. |
| [6](<../Exercises/Set2_solutions_selected_exercises.pdf#page=6>) | Set2 29: condition on true item quality; products/complements for two tests; numerical false-rejection/acceptance examples. |
| [7](<../Exercises/Set2_solutions_selected_exercises.pdf#page=7>) | Set2 5: successive white draws; without-replacement conditional probabilities; third-position symmetry. |
| [8](<../Exercises/Set2_solutions_selected_exercises.pdf#page=8>) | Set2 10: key search without replacement; telescoping product of conditional probabilities. |
| [9](<../Exercises/Set2_solutions_selected_exercises.pdf#page=9>) | Set2 3: manufacturer partition; total defect probability; Bayes. |
| [10](<../Exercises/Set2_solutions_selected_exercises.pdf#page=10>) | Set2 11: key search with versus without replacement; independent trials only after replacement. |
| [11](<../Exercises/Set2_solutions_selected_exercises.pdf#page=11>) | Set2 13: sent/received signal table; total error probability; Bayes after a received symbol. |
| [12](<../Exercises/Set2_solutions_selected_exercises.pdf#page=12>) | Set2 15: infer an unknown company's defect rate by rearranging Bayes. |
| [13](<../Exercises/Set2_solutions_selected_exercises.pdf#page=13>) | Set2 23: defective batteries with/without replacement; combination ratios; complements. |

### [Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf>) — 32 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=1>) | Cover: solutions to selected Class exercises; not a new question set. |
| [2](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=2>) | Class 1–3, beginning: CLT grading times and die sums; log-transform geometric mean. |
| [3](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=3>) | Class 3 continuation and 4–5: LLN/log transformation; nicotine CLT; Chebyshev bound. |
| [4](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=4>) | Class 5 continuation; 6 and 9: Chebyshev, total exponential lifetime, decreasing-PMF probability bound. |
| [5](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=5>) | Class 10–11: moment estimate for a power density; Poisson MLE. |
| [6](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=6>) | Class 12–13, beginning: gamma-sum lifetime estimate; Poisson moment/MLE setup. |
| [7](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=7>) | Class 13: gamma–Poisson conjugacy, posterior mean and prior elicitation. |
| [8](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=8>) | Class 15–16 and 18, beginning: power-density MLE, beta–binomial posterior and two-parameter uniform moments. |
| [9](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=9>) | Class 18 continuation; 26 begins: uniform moment estimates and support-constrained likelihood. |
| [10](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=10>) | Class 26 continuation: monotonic likelihood and minimum-observation endpoint. |
| [11](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=11>) | Class 28–29, beginning: binomial estimator accuracy and power-density endpoint bias. |
| [12](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=12>) | Class 29 continuation; 30: moments of a maximum and efficiency comparison. |
| [13](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=13>) | Class 31–32: binomial proportion CR bound; consistency of a uniform maximum. |
| [14](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=14>) | Class 39–40 by matching the data: aptitude-test t interval and known-variance sample size. Handwritten exercise labels are inconsistent with the question sheet. |
| [15](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=15>) | Class 48: prediction interval derivation for a future normal observation. |
| [16](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=16>) | Class 48 continuation; 53: prediction interval and large-sample carbon-emission inference. |
| [17](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=17>) | Class 54–55: small-sample carbon-emission mean and variance intervals/tests. |
| [18](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=18>) | Class 56–57: chi-square variance test, Type I error of a mean region and cork-spoilage proportion. |
| [19](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=19>) | Class 58: university price one-sided t test, two alpha levels and p-value. |
| [20](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=20>) | Class 59: rare-disease proportion test, normal approximation and exact-binomial comparison begins. |
| [21](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=21>) | Class 59 continuation: exact-binomial critical count and decision. |
| [22](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=22>) | Class 62–63: Poisson GOF chi-square and contingency-table independence. |
| [23](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=23>) | Class 64: two-sided ECDF distances and Kolmogorov–Smirnov uniform GOF. |
| [24](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=24>) | Class quizzes 71–72: proportion confidence bounds and interval-width/sample-size scaling. |
| [25](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=25>) | Class 74–75: beta–geometric conjugacy and known-variance scale measurement intervals. |
| [26](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=26>) | Class 76–78: pilot sample-size planning, chemistry t interval and independent mean-difference interval. |
| [27](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=27>) | Class 79–81: proportion design, exponential mean interval and equal-MSE estimator comparison. |
| [28](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=28>) | Class 82: exponential/gamma prior for Poisson accidents, posterior mean and MLE. |
| [29](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=29>) | Class 83–84: one-/two-sided p-values and salmon-weight directional Z test. |
| [30](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=30>) | Class 85–86: capsule-content two-sided t and fuel-mileage one-sided t. |
| [31](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=31>) | Class 88–89: ambulance proportion and exponential lifetime chi-square GOF; printed counts inconsistent. |
| [32](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf#page=32>) | Class 90: birthweight/survival contingency-table independence. |

### [Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf>) — 25 pages

| PDF page | Topics / content |
| --- | --- |
| [1](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=1>) | Point-estimation questions P1–P5 begin: sample size, uniform MLE, moments and power-density estimates. |
| [2](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=2>) | Point P5 continuation and P6–P9: gamma/exponential likelihood, bias and weighted estimators. |
| [3](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=3>) | Point P9 continuation and P10–P12; interval I1–I2 begin: biased sums, asymptotic bias, finite parameter MLE, normal mean/variance intervals. |
| [4](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=4>) | Interval I2 continuation and I3–I7: width/design, proportions, mean differences and pH. |
| [5](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=5>) | Interval I8–I13: proportion intervals, recovering confidence, design and IQ intervals. |
| [6](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=6>) | Interval I14–I15; hypothesis H1 begins: pooled variance, normal pivots and test construction. |
| [7](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=7>) | Hypothesis H1 continuation and H2–H7: p-values, test/interval relation, power/sample size, proportion and normal tests. |
| [8](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=8>) | Hypothesis H8–H12: two proportions, device comparison, exact binomial and Poisson errors. |
| [9](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=9>) | Hypothesis H12 continuation and H13–H16: normal tests, K-S normality, fair-die chi-square GOF. |
| [10](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=10>) | Handwritten solution P2: symmetric-uniform endpoint MLE is the maximum absolute observation. |
| [11](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=11>) | Handwritten P3: uniform maximum versus twice the mean, bias correction and MSE. |
| [12](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=12>) | Handwritten P9: weighted exponential estimates, expectations/bias; variance calculation begins. |
| [13](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=13>) | P9 continuation; P10: MSE comparison for Poisson sum versus scaled observation. |
| [14](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=14>) | Handwritten I2: confidence interval, infer confidence from width and sample-size design. |
| [15](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=15>) | Handwritten I4 and I10: poll/chip proportion precision and additional observations. |
| [16](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=16>) | Handwritten I12: conservative proportion sample-size bound. |
| [17](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=17>) | Handwritten H1: normal mean likelihood/test region begins. |
| [18](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=18>) | H1 continuation: mean/variance choices and rejection-rule construction. |
| [19](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=19>) | H1 continuation: rejection region and significance calculations. |
| [20](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=20>) | H1 continuation: test-region/tail calculation; some handwriting not fully legible. |
| [21](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=21>) | Handwritten H4: sample size from a normal Type II error target. |
| [22](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=22>) | Handwritten H5: estimated-dispersion power/sample-size approximation. |
| [23](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=23>) | Handwritten H7: false-acceptance probability at an alternative mean. |
| [24](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=24>) | Handwritten H11: directional proportion/market-share rejection rule. |
| [25](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf#page=25>) | Handwritten H12: single-Poisson-count Type I/II error probabilities. |

Selected Set3 solutions in [Slides/Set3_solutions_selected_exercises.pdf](<../Slides/Set3_solutions_selected_exercises.pdf>) are indexed page by page in section 3: they cover Set3 2,4,5,8,9,10,12,13,14,19,22. Fontana solution pages are included in section 4 source notes. The new short-answer sheets contain their own checks after each exercise.

## 7. Numerical tables and computational class material

### [Mastrantonio/tables/001 Binomial cdf.pdf](<../Mastrantonio/tables/001 Binomial cdf.pdf>)

| PDF page | Topics / content |
| --- | --- |
| [1](<../Mastrantonio/tables/001 Binomial cdf.pdf#page=1>) | Binomial CDF values P(X≤x), part 1. |
| [2](<../Mastrantonio/tables/001 Binomial cdf.pdf#page=2>) | Binomial CDF values, continuation (starts with n=9). |
| [3](<../Mastrantonio/tables/001 Binomial cdf.pdf#page=3>) | Binomial CDF values, continuation (starts with n=13). |
| [4](<../Mastrantonio/tables/001 Binomial cdf.pdf#page=4>) | Binomial CDF values, continuation (starts with n=16). |
| [5](<../Mastrantonio/tables/001 Binomial cdf.pdf#page=5>) | Binomial CDF values, final continuation. |

### [Mastrantonio/tables/002 Poisson cdf.pdf](<../Mastrantonio/tables/002 Poisson cdf.pdf>)

| PDF page | Topics / content |
| --- | --- |
| [1](<../Mastrantonio/tables/002 Poisson cdf.pdf#page=1>) | Poisson CDF values P(X≤x), small-rate rows. |
| [2](<../Mastrantonio/tables/002 Poisson cdf.pdf#page=2>) | Poisson CDF values, rate rows starting at 4.2. |
| [3](<../Mastrantonio/tables/002 Poisson cdf.pdf#page=3>) | Poisson CDF values, rate rows starting at 9.2. |
| [4](<../Mastrantonio/tables/002 Poisson cdf.pdf#page=4>) | Poisson CDF values, larger-rate rows starting at 16. |

### [Mastrantonio/tables/003 Standard Normal cdf.pdf](<../Mastrantonio/tables/003 Standard Normal cdf.pdf>)

| PDF page | Topics / content |
| --- | --- |
| [1](<../Mastrantonio/tables/003 Standard Normal cdf.pdf#page=1>) | Standard normal CDF Phi(z); symmetry for negative z. |
| [2](<../Mastrantonio/tables/003 Standard Normal cdf.pdf#page=2>) | Chi-square quantiles: this bundled PDF includes a chi-square table, despite its filename. |
| [3](<../Mastrantonio/tables/003 Standard Normal cdf.pdf#page=3>) | Student-t quantiles: this bundled PDF includes a t table, despite its filename. |

### [Mastrantonio/tables/004 Student cdf.pdf](<../Mastrantonio/tables/004 Student cdf.pdf>)

| PDF page | Topics / content |
| --- | --- |
| [1](<../Mastrantonio/tables/004 Student cdf.pdf#page=1>) | Student-t critical values by degrees of freedom and cumulative probability p=P(T≤t). |

### [Mastrantonio/tables/005 Chi-square quantiles.pdf](<../Mastrantonio/tables/005 Chi-square quantiles.pdf>)

| PDF page | Topics / content |
| --- | --- |
| [1](<../Mastrantonio/tables/005 Chi-square quantiles.pdf#page=1>) | Chi-square quantiles; use the stated probability/tail convention when selecting a critical value. |

### [Mastrantonio/tables/006 Quantiles for the K-S test.pdf](<../Mastrantonio/tables/006 Quantiles for the K-S test.pdf>)

| PDF page | Topics / content |
| --- | --- |
| [1](<../Mastrantonio/tables/006 Quantiles for the K-S test.pdf#page=1>) | Kolmogorov–Smirnov critical values; apply only for the null-distribution assumptions of the table. Fitting parameters can change calibration. |

### Class notebooks and script

| File | Topics / cell locations |
| --- | --- |
| [dd.ipynb](<../Mastrantonio/classes/dd.ipynb>) | Cells 1–5: two normal drug groups, simulated observations, plotted groups and sample-mean comparison; HT introduction/two-sample motivation. |
| [ff.ipynb](<../Mastrantonio/classes/ff.ipynb>) | Cells 1–4: Bernoulli observations, probability estimated by the sample mean and simulation; PE/T32–T33. |
| [october 12.ipynb](<../Mastrantonio/classes/october 12.ipynb>) | Cells 1–4: compare t(100) with standard normal, simulate a normal sample with a hidden mean and plot a reference/true mean. |
| [october 13.ipynb](<../Mastrantonio/classes/october 13.ipynb>) | Cells 1–3: dataset/library setup and fit a normal to the Morley data; cells 4–10: normal log-likelihood on a parameter grid and maximizing value; cells 11–14: empty/continuation cells and a likelihood plot. No code was executed for this guide. |
| [october 20.ipynb](<../Mastrantonio/classes/october 20.ipynb>) | Cells 1–4: Bernoulli/sample-proportion example; same substantive cell content as ff.ipynb, with separately stored notebook metadata/outputs. |
| [october 9.ipynb](<../Mastrantonio/classes/october 9.ipynb>) | Cells 1–6: Poisson/normal/gamma simulation; cells 7–10: Monte Carlo expectations and log-expectations; cells 11–17: sample-mean distributions/running paths; cells 18–19: integration as an expectation under a beta sampling density. The seven-page PDF export is indexed in section 3. |
| [16 novembre.R](<../Mastrantonio/classes/16 novembre.R>) | One line, plot(1,1): a plotting placeholder, not a substantive extra statistics lecture. |

## 8. Find practice by topic

| Topic | Lecture / coverage | Practice locations |
| --- | --- | --- |
| Events/counting/extended combinatorics | M1–M2; E01 | Set1 1–50; selected Set1 solutions; annotated Set1 |
| Conditioning, Bayes for events and independence | M3 | Set2 1–30; Set3 9,15,19–20; Set4 5,15,18; Fontana exercise 2 |
| PMF/PDF/CDF and transformations | M4–M6 | Set3 2,19,22; Set4 1–3,16,20–22; 250207 exercise 1; 250220 exercise 1; tests 3,7,14,16,18–20 |
| Moments/covariance/MGFs/order statistics | M7–M8; [SS pp.16–17](<../Mastrantonio/slides/Sample statistics.pdf#page=16>) | 250220 exercise 1; tests 1–2,5,16; class 29–35; Bias/CR 1–3,8,12,18 |
| Bernoulli/binomial/geometric/Poisson/hypergeometric | M9 | Set3 1–22; Set2 2,9,11,23; 250207 exercise 2; 250220 exercise 2; HT exercise sheet 2,11,13 |
| Uniform/normal/exponential/gamma/beta | M10 | Set4 1–22; continuous proofs 1–7; class 6,12–19,26–27,35,50,74,80 |
| Convergence/LLN/CLT | [M11 pp.10–37](<../Bibbona/empty slides/MMCS11.pdf#page=10>) | [M11 p.28](<../Bibbona/empty slides/MMCS11.pdf#page=28>) items 1–7; class 1–8,32; 250207 exercise 1(8); 250901 quiz 4; tests 4,9,13,17,21 |
| Multivariate Gaussian | [D pp.5–26](<../Mastrantonio/slides/Distributions.pdf#page=5>) | [D pp.17–21](<../Mastrantonio/slides/Distributions.pdf#page=17>) exercises 1–4; Gaussian block/conditioning examples pp.22–26 |
| Sampling distributions and empirical CDFs | [SS pp.7–17](<../Mastrantonio/slides/Sample statistics.pdf#page=7>) | Class 28,33,39–52; second collection interval I1–I15; [MC pp.16–19](<../Mastrantonio/slides/monte carlo short.pdf#page=16>) |
| Method of moments/MLE | [PE pp.5–31](<../Mastrantonio/slides/Point Estimate.pdf#page=5>) | Class 10–27,73,82; second collection P2–P7,P12; Bias/CR 4,8,12–14 |
| Bias, MSE, consistency and Fisher/CR | [PE pp.32–52](<../Mastrantonio/slides/Point Estimate.pdf#page=32>); [M11 pp.22–25](<../Bibbona/empty slides/MMCS11.pdf#page=22>) | Class 29–37,81; second collection P3,P7–P11,I14; Bias/CR 1–20 |
| Test errors, level, power and LR | [HT pp.9–51](<../Mastrantonio/slides/hypothesis testing.pdf#page=9>) | Class 53–61,83–88; second collection H1–H14; hypothesis-testing sheet 1–26 |
| p-values and confidence intervals | [HT pp.52–64](<../Mastrantonio/slides/hypothesis testing.pdf#page=52>) | Class 39–61,71–72,75–80,83–86; second collection I1–I15,H1–H7,H13–H14; June Mastrantonio exercises/quiz |
| Two-sample and paired inference | [SS pp.13–14](<../Mastrantonio/slides/Sample statistics.pdf#page=13>); [HT pp.65–67](<../Mastrantonio/slides/hypothesis testing.pdf#page=65>) | Class 46–47,78,87; second collection I5–I6,I14,H8–H9; hypothesis-testing sheet 10,21–26 |
| Monte Carlo simulation and integration | [MC pp.3–33](<../Mastrantonio/slides/monte carlo short.pdf#page=3>); [October9 pp.1–7](<../Mastrantonio/classes/october 9.pdf#page=1>) | MC dice/pi/birthday examples pp.8–12; error design pp.13–15; coverage/power pp.29–32; october 9 notebook cells 18–19 |
| Bayesian inference: practice-supported gap | G01 | Class 13–14,16,27,74,82; solutions pp.7–8,25,28 |
| GOF/independence and K-S: practice-supported gap | G02 | Class 62–68,89–90; class solutions pp.22–23,31–32; second collection H15–H16; K-S critical-value table |
| Prediction and exponential intervals | G04 | Class 48,50,80; solutions pp.15–16,27 |

## 9. Source inventory, versions and completeness

### Every current PDF

| File | Physical pages | Role / coverage |
| --- | --- | --- |
| [Bibbona/empty slides/MMCS1.pdf](<../Bibbona/empty slides/MMCS1.pdf>) | 16 | Lecture: every PDF page indexed in section 2 |
| [Bibbona/empty slides/MMCS10.pdf](<../Bibbona/empty slides/MMCS10.pdf>) | 29 | Lecture: every PDF page indexed in section 2 |
| [Bibbona/empty slides/MMCS11.pdf](<../Bibbona/empty slides/MMCS11.pdf>) | 38 | Lecture: every PDF page indexed in section 2 |
| [Bibbona/empty slides/MMCS2.pdf](<../Bibbona/empty slides/MMCS2.pdf>) | 12 | Lecture: every PDF page indexed in section 2 |
| [Bibbona/empty slides/MMCS3.pdf](<../Bibbona/empty slides/MMCS3.pdf>) | 22 | Lecture: every PDF page indexed in section 2 |
| [Bibbona/empty slides/MMCS4.pdf](<../Bibbona/empty slides/MMCS4.pdf>) | 17 | Lecture: every PDF page indexed in section 2 |
| [Bibbona/empty slides/MMCS5.pdf](<../Bibbona/empty slides/MMCS5.pdf>) | 15 | Lecture: every PDF page indexed in section 2 |
| [Bibbona/empty slides/MMCS6.pdf](<../Bibbona/empty slides/MMCS6.pdf>) | 11 | Lecture: every PDF page indexed in section 2 |
| [Bibbona/empty slides/MMCS7.pdf](<../Bibbona/empty slides/MMCS7.pdf>) | 5 | Lecture: every PDF page indexed in section 2 |
| [Bibbona/empty slides/MMCS8.pdf](<../Bibbona/empty slides/MMCS8.pdf>) | 42 | Lecture: every PDF page indexed in section 2 |
| [Bibbona/empty slides/MMCS9.pdf](<../Bibbona/empty slides/MMCS9.pdf>) | 25 | Lecture: every PDF page indexed in section 2 |
| [Bibbona/exercises/Set1.pdf](<../Bibbona/exercises/Set1.pdf>) | 10 | Annotation/supplement/class note: every PDF page indexed in section 3 |
| [Bibbona/exercises/Set1_annotated.pdf](<../Bibbona/exercises/Set1_annotated.pdf>) | 10 | Annotation/supplement/class note: every PDF page indexed in section 3 |
| [Bibbona/exercises/Set3.pdf](<../Bibbona/exercises/Set3.pdf>) | 5 | Annotation/supplement/class note: every PDF page indexed in section 3 |
| [Bibbona/exercises/Set4.pdf](<../Bibbona/exercises/Set4.pdf>) | 11 | Annotation/supplement/class note: every PDF page indexed in section 3 |
| [Bibbona/exercises/algebra_not_sigma_algebra.pdf](<../Bibbona/exercises/algebra_not_sigma_algebra.pdf>) | 3 | Annotation/supplement/class note: every PDF page indexed in section 3 |
| [Bibbona/exercises/exercises_continuous_rv_text.pdf](<../Bibbona/exercises/exercises_continuous_rv_text.pdf>) | 4 | New exercise catalogue, section 5; question pages linked individually |
| [Mastrantonio/classes/october 9.pdf](<../Mastrantonio/classes/october 9.pdf>) | 7 | Annotation/supplement/class note: every PDF page indexed in section 3 |
| [Mastrantonio/exercises/bias MSE Cramer-Rao - exercises.pdf](<../Mastrantonio/exercises/bias MSE Cramer-Rao - exercises.pdf>) | 7 | New exercise catalogue, section 5; question pages linked individually |
| [Mastrantonio/exercises/exercises 1/Class exercises.pdf](<../Mastrantonio/exercises/exercises 1/Class exercises.pdf>) | 19 | New exercise catalogue, section 5; question pages linked individually |
| [Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf](<../Mastrantonio/exercises/exercises 1/Solutions class exercises.pdf>) | 32 | Questions/selected solution companion: full page index in section 6 |
| [Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf](<../Mastrantonio/exercises/exercises 2/Exercises with some solutions.pdf>) | 25 | New exercise catalogue, section 5; question pages linked individually; question/solution page index in section 6 |
| [Mastrantonio/exercises/hypothesis testing - exercises.pdf](<../Mastrantonio/exercises/hypothesis testing - exercises.pdf>) | 9 | New exercise catalogue, section 5; question pages linked individually |
| [Mastrantonio/slides/Distributions.pdf](<../Mastrantonio/slides/Distributions.pdf>) | 36 | Lecture: every PDF page indexed in section 2 |
| [Mastrantonio/slides/Point Estimate.pdf](<../Mastrantonio/slides/Point Estimate.pdf>) | 53 | Lecture: every PDF page indexed in section 2 |
| [Mastrantonio/slides/Sample statistics.pdf](<../Mastrantonio/slides/Sample statistics.pdf>) | 19 | Lecture: every PDF page indexed in section 2 |
| [Mastrantonio/slides/hypothesis testing.pdf](<../Mastrantonio/slides/hypothesis testing.pdf>) | 68 | Lecture: every PDF page indexed in section 2 |
| [Mastrantonio/slides/monte carlo short.pdf](<../Mastrantonio/slides/monte carlo short.pdf>) | 33 | Lecture: every PDF page indexed in section 2 |
| [Mastrantonio/tables/001 Binomial cdf.pdf](<../Mastrantonio/tables/001 Binomial cdf.pdf>) | 5 | Numerical lookup tables: every PDF page indexed in section 7 |
| [Mastrantonio/tables/002 Poisson cdf.pdf](<../Mastrantonio/tables/002 Poisson cdf.pdf>) | 4 | Numerical lookup tables: every PDF page indexed in section 7 |
| [Mastrantonio/tables/003 Standard Normal cdf.pdf](<../Mastrantonio/tables/003 Standard Normal cdf.pdf>) | 3 | Numerical lookup tables: every PDF page indexed in section 7 |
| [Mastrantonio/tables/004 Student cdf.pdf](<../Mastrantonio/tables/004 Student cdf.pdf>) | 1 | Numerical lookup tables: every PDF page indexed in section 7 |
| [Mastrantonio/tables/005 Chi-square quantiles.pdf](<../Mastrantonio/tables/005 Chi-square quantiles.pdf>) | 1 | Numerical lookup tables: every PDF page indexed in section 7 |
| [Mastrantonio/tables/006 Quantiles for the K-S test.pdf](<../Mastrantonio/tables/006 Quantiles for the K-S test.pdf>) | 1 | Numerical lookup tables: every PDF page indexed in section 7 |
| [Annotated slides/Nota 9 ott 2025.pdf](<../Annotated slides/Nota 9 ott 2025.pdf>) | 1 | Annotation/supplement/class note: every PDF page indexed in section 3 |
| [Annotated slides/Set1.pdf](<../Annotated slides/Set1.pdf>) | 10 | Annotation/supplement/class note: every PDF page indexed in section 3 |
| [Annotated slides/Set2 2.pdf](<../Annotated slides/Set2 2.pdf>) | 6 | Annotation/supplement/class note: every PDF page indexed in section 3 |
| [Annotated slides/Set3.pdf](<../Annotated slides/Set3.pdf>) | 8 | Annotation/supplement/class note: every PDF page indexed in section 3 |
| [Exercises/250207_part2.pdf](<../Exercises/250207_part2.pdf>) | 3 | Original exercise/quiz catalogue, section 4; all labelled questions retained |
| [Exercises/250220_part2.pdf](<../Exercises/250220_part2.pdf>) | 3 | Original exercise/quiz catalogue, section 4; all labelled questions retained |
| [Exercises/250901_quiz.pdf](<../Exercises/250901_quiz.pdf>) | 1 | Original exercise/quiz catalogue, section 4; all labelled questions retained |
| [Exercises/June23 (1)/03 - June/Exercises - Fontana.pdf](<../Exercises/June23 (1)/03 - June/Exercises - Fontana.pdf>) | 4 | Original exercise/quiz catalogue, section 4; all labelled questions retained |
| [Exercises/June23 (1)/03 - June/Exercises_-_Mastrantonio.pdf](<../Exercises/June23 (1)/03 - June/Exercises_-_Mastrantonio.pdf>) | 3 | Original exercise/quiz catalogue, section 4; all labelled questions retained |
| [Exercises/June23 (1)/03 - June/Quiz - Fontana.pdf](<../Exercises/June23 (1)/03 - June/Quiz - Fontana.pdf>) | 4 | Two quiz versions on pp.1,3; pp.2,4 blank; section 4 |
| [Exercises/June23 (1)/03 - June/Quiz Mastrantonio.pdf](<../Exercises/June23 (1)/03 - June/Quiz Mastrantonio.pdf>) | 1 | Original exercise/quiz catalogue, section 4; all labelled questions retained |
| [Exercises/June23 (1)/03 - June/Scores - Quizzes and Exercises.pdf](<../Exercises/June23 (1)/03 - June/Scores - Quizzes and Exercises.pdf>) | 1 | One-page student-result table: no questions or lecture topics; excluded from study-question counts |
| [Exercises/Set1.pdf](<../Exercises/Set1.pdf>) | 7 | Original exercise/quiz catalogue, section 4; all labelled questions retained |
| [Exercises/Set1_solutions_selected_exercises.pdf](<../Exercises/Set1_solutions_selected_exercises.pdf>) | 24 | Questions/selected solution companion: full page index in section 6 |
| [Exercises/Set2.pdf](<../Exercises/Set2.pdf>) | 5 | Original exercise/quiz catalogue, section 4; all labelled questions retained |
| [Exercises/Set2_solutions_selected_exercises.pdf](<../Exercises/Set2_solutions_selected_exercises.pdf>) | 13 | Questions/selected solution companion: full page index in section 6 |
| [Exercises/Set3.pdf](<../Exercises/Set3.pdf>) | 5 | Original exercise/quiz catalogue, section 4; all labelled questions retained |
| [Exercises/tests_en.pdf](<../Exercises/tests_en.pdf>) | 6 | Original exercise/quiz catalogue, section 4; all labelled questions retained |
| [Slides/Set3_solutions_selected_exercises.pdf](<../Slides/Set3_solutions_selected_exercises.pdf>) | 11 | Annotation/supplement/class note: every PDF page indexed in section 3 |
| [Slides/Set4.pdf](<../Slides/Set4.pdf>) | 5 | Annotation/supplement/class note: every PDF page indexed in section 3 |
| [Slides/algebra_not_sigma_algebra.pdf](<../Slides/algebra_not_sigma_algebra.pdf>) | 3 | Annotation/supplement/class note: every PDF page indexed in section 3 |

### Repeated source files and overlapping versions

- Identical file contents: [Bibbona/exercises/Set1.pdf](<../Bibbona/exercises/Set1.pdf>); [Annotated slides/Set1.pdf](<../Annotated slides/Set1.pdf>). Indexed as source occurrences; do not study/count them twice.

- Identical file contents: [Bibbona/exercises/Set3.pdf](<../Bibbona/exercises/Set3.pdf>); [Exercises/Set3.pdf](<../Exercises/Set3.pdf>). Indexed as source occurrences; do not study/count them twice.

- Identical file contents: [Bibbona/exercises/algebra_not_sigma_algebra.pdf](<../Bibbona/exercises/algebra_not_sigma_algebra.pdf>); [Slides/algebra_not_sigma_algebra.pdf](<../Slides/algebra_not_sigma_algebra.pdf>). Indexed as source occurrences; do not study/count them twice.

- Bibbona/exercises/Set1_annotated.pdf is another annotated version of Set1; it is not assumed byte-identical to the other annotated copies.
- Bibbona/exercises/Set4.pdf repeats the 22-question plain Set4 with inserted working. The clean sheet remains Slides/Set4.pdf.
- The Standard Normal table PDF also bundles chi-square and Student-t pages, repeated as standalone table files.
- Archived older MMCS/annotation variants remain in `Removed_Duplicate_Slides_2026-12-05` for recovery. They are excluded from the current 55-PDF inventory and are not needed to follow the current lecture references.

### Non-study files and archives

The six `.ipynb` files and one `.R` file are listed in section 7. `Exercises/June23 (1).zip` contains the already extracted June papers; it adds no separate study questions. `.DS_Store` and `__MACOSX/._...` files are metadata, not unread slides. Sources were read only during this update; no slide, exercise, notebook or archive was changed.

## 10. Formula cautions and source limitations

- **M7 p.4:** the order-statistic formula is a density, despite an uppercase-F label.
- **M8 pp.29–30:** signed correlation lies in [−1,1]. An absolute-value bound does not make the signed coefficient nonnegative. Cov(X,X)=Var(X); Corr(X,X)=1 when the variance is positive.
- **M9 pp.3–4:** positive integer raw moments of Bernoulli(p) equal p; the CDF must include mass at zero and one with the correct endpoint conventions.
- **M9 pp.18,22:** MGF second derivatives give a raw second moment; subtract the square of the mean to obtain variance.
- **M10 p.16:** when normal notation uses a standard deviation, scaling requires its absolute value; variance scales by the square. For exponential survival on p.18, survival equals 1 for a negative time, not 0. Read rate/scale and normal variance/SD conventions carefully.
- **M11 pp.2,11–12:** a continuous CDF need not be strictly increasing; use the generalized quantile where needed. Distributional convergence is required only at continuity points of the limit CDF, so convergence at the jump of a constant limit is not required.
- **M11 p.25:** the intended sufficient criterion is E[Xn]→c and Var(Xn)→0. A sound proof bounds E[(Xn−c)²]=Var(Xn)+(E[Xn]−c)²; the displayed centered Chebyshev argument and powers in the source contain slips.
- **M11 p.32:** sample-mean variance is sigma²/n. **p.36:** standardized iid variables have mean 0 and variance 1 but need not be normal. The MGF-based CLT proof requires an MGF neighborhood/justification beyond the finite-variance statement.
- **PE pp.45–48:** support independence is not by itself a complete regularity condition; derivative/integral interchange and information assumptions matter. Uniform endpoint models can violate the usual regular Cramer–Rao hypotheses. Asymptotic MLE efficiency statements require regularity too.
- **HT p.20:** distinguish size (supremum rejection probability under the null) from level (an upper bound). Discreteness can prevent attaining a particular nominal level but does not mean exact equality is universally impossible. “Accept” in the source should be read as fail to reject, not proof the null is true.
- **HT proportion formulas:** finite-sample studentized Bernoulli statistics are approximately normal, not exactly pivotal; tail conventions and null/plug-in standard errors matter.
- **Set1 13:** use the stated seating-neighbor equivalence convention; **Set2 29:** conditional independence does not imply unconditional independence; **Set2 30(b):** the printed joint/posterior wording and answers disagree.
- **tests_en 8:** source truncated; no missing question invented. **June Mastrantonio exercise 2:** “credible” intervals are requested without a prior; classical confidence methods appear intended.
- **Class 12:** printed exponential/gamma density exponents have typographical problems; preserve the intended lifetime model and check the statement. **Class 32:** the raw uniform maximum is biased, despite its statement calling it unbiased; it is nevertheless consistent.
- **Class 66/68:** printed sample sizes and category counts disagree; 66 and 68 also differ in a cell, so they are not merged. **Class 65/67:** standard-deviation versus adjusted-variance wording differs. **Class 89:** printed frequencies sum to 90 rather than the claimed 100; do not silently invent the missing ten.
- **Small-sample GOF:** expected-count and parameter-estimation adjustments matter; ordinary K-S tables are not automatically valid for a fitted normal null. Practice sheets and their answers do not replace these missing lecture conditions.
- Handwritten working identifies methods but is not certified as a correct solution to every exercise. No external syllabus or exam-eligibility assumptions were added.

### Verification completed

All **55 current PDFs / 722 pages** are inventoried. All **441 pages of 16 lecture decks** have a topic/blank-page entry. Supplemental/annotated PDFs have individual page entries; solution companions and tables have page indexes. All **169 earlier** and **184 newly catalogued** labelled exercise/quiz entries are present, including the incomplete test item and the class numbering gap. Local links, PDF page bounds, catalogue numbering and input-file hashes were checked. The previous guide is preserved under `document_backups` before this replacement.
