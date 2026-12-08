# Statistics: complete slide topics and exercise-to-concept map

Prepared from the supplied local PDFs on 5 December 2026. This is a topic and revision index, not a worked-solutions document.

## How to use this document

Start with the page-by-page slide index, then look up an exercise by its original set and number. Each exercise has a descriptive name, the concepts it uses, and the lecture pages to read first. Descriptive exercise names below are assigned for navigation; the original question numbers are retained.

**Page numbers always mean physical PDF pages, starting at 1.** Some decks contain repeated presentation builds, and some printed slide counters are wrong. `M1`–`M9` mean `Slides/MMCS1.pdf`–`Slides/MMCS9.pdf`. `Set1`–`Set3` normally mean the clean files in `Exercises`; `Set4` is in `Slides`. “Annotated Set4” means `Annotated slides/Set4 2.pdf`. Source links use relative paths from this Markdown file.

**Coverage:** 32 PDFs / 307 physical pages: 13 PDFs / 191 pages in `Slides`, 5 PDFs / 36 pages in `Annotated slides`, and 14 PDFs / 80 pages in `Exercises`. All 18 PDFs in the two slide folders are indexed page by page, including title/closing pages, duplicate slides, supplements, and annotated exercise pages. The exercise catalogue contains 169 numbered items, including the incomplete item 8 in `tests_en.pdf`; repeated versions and worked solutions are cross-referenced rather than counted as new exercises.

**Important file distinctions:** `MMCS4 (1).pdf` is byte-for-byte identical to `MMCS4.pdf`. The “Annotated slides” sets are annotated exercise sheets, not extra lecture decks. `Slides/Set4.pdf` is a continuous-variable exercise set; `Slides/Set3_solutions_selected_exercises.pdf` is a worked-solution collection. Score sheets and macOS metadata do not add study questions.

## 1. Topic index and coverage boundaries

| ID | Topic | Where it is taught | What to be able to do |
| --- | --- | --- | --- |
| T01 | Sample spaces, events, algebras, σ-algebras | M1 pp.5–11,14; Algebra supplement pp.1–3 | Define outcomes/events; use set operations; distinguish finite and countable closure. |
| T02 | Probability axioms, complements, unions, inclusion–exclusion | M1 pp.12–15 | Use additivity and complements; avoid double counting. Three-event inclusion–exclusion is developed in Set1 examples. |
| T03 | Equal-likelihood counting, permutations, combinations | M2 pp.2–11 | Choose an ordered/unordered sample space; decide whether repetition is allowed; count favorable outcomes. |
| T04 | Joint event probability, conditioning, chain rule | M3 pp.2–6,22 | Restrict to the conditioning event; multiply sequential conditional probabilities. |
| T05 | Total probability and Bayes | M3 pp.7–14,19,21 | Partition by a hidden source; calculate a mixture; infer a source from an observed result. |
| T06 | Independent events and repeated trials | M3 pp.15–17,20,22 | Use product probabilities only when justified; distinguish independence, mutual independence, and disjointness. |
| T07 | Random variables, PMFs, PDFs, CDFs, support, survival | M4 pp.2–13 | Normalize distributions; sum/integrate over events; distinguish point masses from continuous density. |
| T08 | Joint, marginal, conditional laws; independent random variables | M5 pp.3–14 | Read joint tables; sum out variables; condition by dividing by a marginal; check factorization. |
| T09 | Transformations of random variables | M6 pp.2–9 | Map support; use preimages/CDFs; handle increasing, decreasing, and multiple-branch transformations. |
| T10 | Minima, maxima, order statistics | M7 pp.2–4 | Use products of CDFs for maxima and survival functions for minima; understand order-statistic densities. |
| T11 | Expectation, functions, raw moments, linearity | M8 pp.3–11,23 | Calculate moments from a distribution or directly from a transformed function; use linearity without requiring independence. |
| T12 | Variance, standard deviation, Chebyshev | M8 pp.12–21,24–25 | Use the second-moment identity; scale variance correctly; bound deviations; include covariance when needed. |
| T13 | Covariance, correlation, dependence | M8 pp.23–36 | Recover E[XY]; expand covariance of sums; distinguish uncorrelatedness from independence. |
| T14 | Moment generating functions | M8 pp.37–38; M9 pp.4,13–14,17–18,20–22 | Extract raw moments by derivatives; identify distributions; multiply MGFs for independent sums. |
| T15 | Bernoulli and binomial distributions | M9 pp.3–14 | Recognize iid success trials; count successes; use PMF/tails/mean/variance; add same-p binomials. |
| T16 | Geometric waiting time | M9 pp.5,15–18 | Model the trial number of the first success; use support starting at 1; compute waiting probabilities and mean. |
| T17 | Poisson counts | M9 pp.19–22 | Model unbounded nonnegative counts; use PMF/tails; rescale time exposure; add independent counts. |
| T18 | Hypergeometric sampling | M9 p.23; M2 p.7 | Count successes in a fixed sample without replacement; distinguish this from independent binomial trials. |

### Concepts used in exercises without a full supplied lecture treatment

The following are explicitly marked **E01–E09** in the mappings. A reference to an exercise is evidence that the concept is needed or illustrated there; it does not mean a missing lecture was supplied.

| ID | Additional concept | Evidence in supplied material | Coverage limit |
| --- | --- | --- | --- |
| E01 | Extended combinatorics | Set1 6,13,46–50; selected Set1 solutions pp.1,3,20–23 | Repeated-object permutations, circular/reflection-equivalent seating, multinomial allocation, stars-and-bars; M2 provides the foundation but does not teach all these methods explicitly. |
| E02 | Continuous uniform distribution | Set4 1–2,12,18; Annotated Set4 pp.1,8–9 | Uniform PDF, mean, variance, and MGF occur in exercises/working; no dedicated uniform-family lecture deck was supplied. |
| E03 | Normal distribution, standardization, quantiles | Set4 3–9,17,19; Annotated Set4 pp.2–5,9 | The normal is mentioned in M8 p.19, but its full PDF/CDF, quantile calculations, and normal-sum laws are not taught in a supplied lecture deck. |
| E04 | Exponential distribution and memorylessness | Set4 2,10–11,13–15; Annotated Set4 pp.6–7,10 | M6 p.5 supplies an exponential density in an example. Dedicated exponential-family formulas and memorylessness appear through exercises/annotations rather than a full lecture treatment. |
| E05 | Mixtures, conditional expectation, total expectation | Annotated Set3 pp.5,7–8; Set3 19–20 | Mixture probabilities follow from T05; the explicit conditional-expectation/tower calculation is added in the annotations, not developed in M1–M9. |
| E06 | Convergence, law of large numbers, central limit theorem | 250207 exercise 1(8); 250901 quiz 4; tests_en 4,9,13,17,21; Mastrantonio quiz 1 | Needed in these questions. M8 provides means/variances and Chebyshev foundations, but no dedicated definitions/LLN/CLT lecture is present. |
| E07 | Likelihood, bias, unbiasedness, MSE | June Mastrantonio exercise 1; Mastrantonio quiz 3 | Statistical-estimation concepts required by the papers; not taught explicitly in the supplied lecture decks. Expectation/variance calculations connect to M8. |
| E08 | Confidence intervals, tests, p-values, sample size | June Mastrantonio exercise 2; Mastrantonio quiz 4 | Requires normal/Student-t/chi-square sampling-distribution and inference material not supplied here. The exercise calls its intervals “credible”; no prior is specified, so terminology is ambiguous. |
| E09 | Derived count/waiting/sum models | Set3 3(b); 250220 exercises 1(6),2(5); Fontana exercise 1 | Two-success waiting/negative-binomial-type reasoning, convolution of uniform variables, Poisson thinning, and stopping-time counts are applications/extensions; the needed general foundations are in M3, M5–M6, M8–M9. |

## 2. Topics in every file and every page of the slide folders

### [Slides/MMCS1.pdf](<../Slides/MMCS1.pdf>) — 16 pages

Foundation: outcomes → events → event collections → probability axioms and elementary rules.

| PDF page | Topic / content |
| --- | --- |
| 1 | Title: Probability and Its Axioms. |
| 2 | Course overview: probability, introductory statistics, and engineering/data-science applications. |
| 3 | Textbook: Ross; role of the reference text. |
| 4 | How to read chapter/section/subsection references in the slides. |
| 5 | Sample space: outcomes of an experiment; notation S and Ω. |
| 6 | Sample-space examples: a die, two devices, and a continuous power measurement. |
| 7 | Events as subsets of the sample space; die/device/power examples. |
| 8 | Set operations and Venn diagrams; associativity, distributivity, and De Morgan's laws. |
| 9 | Intersections, unions, complements, and closure of event collections. |
| 10 | Algebras versus σ-algebras; finite versus countable closure; power set as event space. |
| 11 | Eight embedded exercises: closure under intersections; power sets; checking candidate algebras; σ-algebra implies algebra; finite versus countable unions. |
| 12 | Probability axioms: non-negativity, normalization, and countable additivity for disjoint events. |
| 13 | Complement rule and two-event inclusion–exclusion, with proofs. |
| 14 | Probability space as the triple (S, A, P). |
| 15 | Worked smoking example: union, overlap, and complement of two events. |
| 16 | Closing page; no additional topic. |

### [Slides/MMCS2.pdf](<../Slides/MMCS2.pdf>) — 12 pages

Counting foundation: equal-likelihood sample spaces; product principle; ordered versus unordered choices; complement counting.

| PDF page | Topic / content |
| --- | --- |
| 1 | Title: Sample Spaces Having Equally Likely Outcomes. |
| 2 | Finite cardinality; equally likely elementary outcomes; probability as favorable/possible outcomes. |
| 3 | Product/counting principle; canteen meal choices. |
| 4 | Urn example: ordered draws without replacement and counting favorable color sequences. |
| 5 | Generalized counting principle; permutations n!; ordered selections n!/(n−k)!. |
| 6 | Books grouped by subject: arrange blocks, then permute within each block. |
| 7 | Combinations and binomial coefficients; removing order from ordered selections. |
| 8 | Committee-selection example: choose three men and two women; question. |
| 9 | Committee-selection example: worked combination ratio. |
| 10 | Birthday problem: at least one shared birthday; question. |
| 11 | Birthday problem: complement of all-distinct birthdays; worked counting formula. |
| 12 | Closing page; no additional topic. |

### [Slides/MMCS3.pdf](<../Slides/MMCS3.pdf>) — 23 pages

Conditional reasoning: joint events, conditional probabilities, source mixtures, Bayes, and independence.

| PDF page | Topic / content |
| --- | --- |
| 1 | Title: Conditional Probability. |
| 2 | Joint probability of events as probability of their intersection. |
| 3 | Two-urn motivation for conditioning on extra information. |
| 4 | Conditional probability P(E given F); restricted sample space; area interpretation. |
| 5 | Transistor-quality example: conditional probability; question. |
| 6 | Transistor-quality example: worked conditional probability. |
| 7 | Partitions and law of total probability; accident-prone versus other customers. |
| 8 | Proof of the law of total probability using disjoint event decomposition. |
| 9 | Insurance example: probability of an accident in a mixed population; question. |
| 10 | Insurance example: worked weighted sum of conditional probabilities. |
| 11 | Bayes' theorem and proof by expressing a joint probability in two ways. |
| 12 | Diagnostic-test example: sensitivity, false positives, prevalence, and posterior probability; question. |
| 13 | Diagnostic-test example: interpretation and base-rate effect. |
| 14 | Diagnostic-test example: worked total probability and Bayes calculation. |
| 15 | Independent events: conditioning does not change probability; product criterion. |
| 16 | Independence versus disjointness; positive-probability disjoint events cannot be independent. |
| 17 | Independent colored dice: simplifying a conditional probability. |
| 18 | Textbook exercise guidance; no new theorem. |
| 19 | Insurance-risk exercise: three-class mixture; total probability; Bayes after no accident. |
| 20 | Genetics exercise: independent gene contributions; genotype versus phenotype; unions of outcomes. |
| 21 | Three-prisoners information puzzle: conditioning depends on the information-selection mechanism. |
| 22 | Chain rule for intersections of many events; definition of mutual independence. |
| 23 | Closing page; no additional topic. |

### [Slides/MMCS4 (1).pdf](<../Slides/MMCS4 (1).pdf>) — 14 pages

Exact duplicate of MMCS4.pdf. All 14 physical pages are accounted for below; studying both is unnecessary.

| PDF page | Topic / content |
| --- | --- |
| 1 | Title: Random Variables (Variabili aleatorie). |
| 2 | Intuition: random numerical output and its probability law. |
| 3 | Random variable as a measurable function of sample-space outcomes. |
| 4 | Sum of two colored dice: induced probabilities; most likely sum; cumulative event. |
| 5 | CDF definition F_X(x)=P(X≤x); preimages as events. |
| 6 | CDF properties: monotonicity and limits at minus/plus infinity. |
| 7 | Discrete random variables; finite/countable support; PMF; CDF as a sum of masses. |
| 8 | Discrete tails, survival function, interval probabilities, and point masses. |
| 9 | Plotting PMF/CDF: sum of dice and points from a soccer computer game. |
| 10 | Continuous random variables; density; CDF as an integral; density normalization. |
| 11 | Continuous survival function and interval probabilities as density integrals/CDF differences. |
| 12 | Point probabilities are zero in the continuous case; PDF versus probability; derivative of CDF. |
| 13 | Density-building exercises: increasing linear density on (0,2); parabolic density on (−1,1). |
| 14 | Closing page; no additional topic. |

### [Slides/MMCS4.pdf](<../Slides/MMCS4.pdf>) — 14 pages

One-variable distributions: support, PMF/PDF, CDF, survival, interval probabilities, and normalization.

| PDF page | Topic / content |
| --- | --- |
| 1 | Title: Random Variables (Variabili aleatorie). |
| 2 | Intuition: random numerical output and its probability law. |
| 3 | Random variable as a measurable function of sample-space outcomes. |
| 4 | Sum of two colored dice: induced probabilities; most likely sum; cumulative event. |
| 5 | CDF definition F_X(x)=P(X≤x); preimages as events. |
| 6 | CDF properties: monotonicity and limits at minus/plus infinity. |
| 7 | Discrete random variables; finite/countable support; PMF; CDF as a sum of masses. |
| 8 | Discrete tails, survival function, interval probabilities, and point masses. |
| 9 | Plotting PMF/CDF: sum of dice and points from a soccer computer game. |
| 10 | Continuous random variables; density; CDF as an integral; density normalization. |
| 11 | Continuous survival function and interval probabilities as density integrals/CDF differences. |
| 12 | Point probabilities are zero in the continuous case; PDF versus probability; derivative of CDF. |
| 13 | Density-building exercises: increasing linear density on (0,2); parabolic density on (−1,1). |
| 14 | Closing page; no additional topic. |

### [Slides/MMCS5.pdf](<../Slides/MMCS5.pdf>) — 15 pages

Several variables: joint distributions, marginals, conditional laws, and variable independence.

| PDF page | Topic / content |
| --- | --- |
| 1 | Title: Random Vectors. |
| 2 | Why joint modeling is needed: bankruptcy cascades and dependent network failures. |
| 3 | Joint CDF of two random variables; basic boundary/normalization properties. |
| 4 | Marginal CDFs obtained from the joint CDF. |
| 5 | Joint PMF for discrete random variables; joint CDF by double summation; table representation. |
| 6 | Battery-selection example: joint probabilities from combinations of new/used/defective batteries. |
| 7 | Battery-selection example: full joint PMF table. |
| 8 | Marginal PMFs as row/column sums of a joint table. |
| 9 | Battery-selection example: table completed with marginal probabilities. |
| 10 | Event probabilities by summing selected joint-PMF cells. |
| 11 | Children-in-a-family exercise: construct a joint PMF and find probability of a daughter. |
| 12 | Joint continuous density; joint CDF and region probabilities by double integration; introductory treatment only. |
| 13 | Conditional PMF/PDF as joint density divided by the conditioning marginal; battery example. |
| 14 | Independent random variables: factorization of joint CDF/PMF/PDF; unchanged conditional laws. |
| 15 | Closing page; no additional topic. |

### [Slides/MMCS6.pdf](<../Slides/MMCS6.pdf>) — 10 pages

Changing variables: support/preimage method and density transformations.

| PDF page | Topic / content |
| --- | --- |
| 1 | Title: Transforming Random Variables. |
| 2 | Discrete transformations: one-to-one mappings and sums over all preimages. |
| 3 | Embedded exercise: Y=2X² for a three-point discrete distribution; PMF and CDF. |
| 4 | Increasing continuous transformations: inverse-image CDF method; density change of variables. |
| 5 | Embedded exercise: square-root transformation of a variable with exponential density. |
| 6 | Decreasing continuous transformations: survival/CDF conversion and negative derivative sign. |
| 7 | Embedded exercise: Y=−X²/2 for a linear density on (0,1]. |
| 8 | General continuous transformations: monotone branches and sum of inverse-derivative terms; brief vector extension mention. |
| 9 | Embedded exercise: Y=X³+X for density \|x\| on (−1,1]; transformed CDF/PDF. |
| 10 | Closing page; no additional topic. |

### [Slides/MMCS7.pdf](<../Slides/MMCS7.pdf>) — 5 pages

Extremes and rankings: minimum, maximum, and order-statistic distributions.

| PDF page | Topic / content |
| --- | --- |
| 1 | Title: Maximum, Minimum, Order Statistics. |
| 2 | Minimum of independent random variables: multiply survival functions; convert to a CDF. |
| 3 | Maximum of independent random variables: product of individual CDFs. |
| 4 | Order statistics for iid variables; density of the i-th smallest; combinatorial factor. |
| 5 | Closing page; no additional topic. |

### [Slides/MMCS8.pdf](<../Slides/MMCS8.pdf>) — 39 pages

Numerical summaries and transforms: expectation, moments, variance, concentration, covariance, correlation, and MGFs.

| PDF page | Topic / content |
| --- | --- |
| 1 | Title: Expectation, Variance. |
| 2 | Why distribution summaries are useful: mean, variance, and covariance. |
| 3 | Discrete expected value; weighted average; die, dice-sum, and battery examples. |
| 4 | Expected value of a function of a discrete variable; squared-die exercise. |
| 5 | Raw moments of a discrete distribution; third moment of a die. |
| 6 | Continuous expected value; density integral; triangular-density example. |
| 7 | Raw moments of a continuous distribution; third-moment exercise. |
| 8 | Interpreting the mean as a center of probability mass. |
| 9 | Expected value of g(X), discrete and continuous: sum/integral against the original distribution. |
| 10 | Expected value of g(X,Y) from a joint distribution, discrete and continuous. |
| 11 | Linearity of expectation and proof; independence is not required. |
| 12 | Motivation for variance: same mean, very different dispersion. |
| 13 | Variance definition and identity Var(X)=E(X²)−E(X)². |
| 14 | Worked variance exercise for degenerate and symmetric two-point variables. |
| 15 | Worked die variance using the definition and the second-moment identity. |
| 16 | Worked continuous variance for a triangular density. |
| 17 | Variance properties: constants; zero variance; scaling by a². |
| 18 | Standard deviation and its interpretation in the original measurement units. |
| 19 | Chebyshev's inequality; distribution-free probability bounds around the mean. |
| 20 | Graphical interpretation of Chebyshev's inequality. |
| 21 | Embedded exercises: verify Chebyshev's inequality for die/continuous examples. |
| 22 | Higher central moments: asymmetry/skewness and tail weight/kurtosis; explicitly excluded from the exam in this slide. |
| 23 | Expectation of a product of independent random variables; factorization proof. |
| 24 | Variance of the sum of independent random variables. |
| 25 | Variance of a sum in the dependent case; covariance correction term. |
| 26 | Covariance definition and interpretation of its sign. |
| 27 | Covariance bound and special dependence cases; see correction note below. |
| 28 | Correlation as standardized covariance; see correction note below for the valid range. |
| 29 | Zero correlation need not imply independence; deterministic nonlinear dependence may have low correlation. |
| 30 | Worked counterexample: Y=X² is dependent on symmetric X but has zero covariance. |
| 31 | Family-size exercise: joint PMF, independence, predicted covariance sign, and covariance calculation. |
| 32 | Family-size exercise: worked joint PMF and marginals. |
| 33 | Family-size exercise: independence check and covariance calculation. |
| 34 | Covariance properties: bilinearity, symmetry, and Cov(X,X)=Var(X). |
| 35 | Repeated covariance-properties page; same topic as PDF page 34. |
| 36 | Embedded exercise/proof: X+Y and X−Y are uncorrelated when X,Y have the same finite variance. |
| 37 | Moment generating function: definition, uniqueness, moment derivatives, and products for independent sums. |
| 38 | Proofs of MGF moment differentiation and independent-sum product rule; brief vector-MGF mention. |
| 39 | Closing page; no additional topic. |

### [Slides/MMCS9.pdf](<../Slides/MMCS9.pdf>) — 24 pages

Named discrete models: Bernoulli, binomial, geometric, Poisson, and hypergeometric.

| PDF page | Topic / content |
| --- | --- |
| 1 | Title: Special Discrete Random Variables. |
| 2 | Overview of named discrete families; Bernoulli, binomial, Poisson listed. |
| 3 | Bernoulli PMF, mean, higher moments, variance; CDF/MGF exercise. |
| 4 | Bernoulli CDF and MGF; see correction note below for the CDF. |
| 5 | Independent Bernoulli trials; binomial success count; geometric waiting time. |
| 6 | Deriving the binomial PMF from probabilities of success/failure sequences. |
| 7 | Counting equal-probability sequences with a fixed number of successes. |
| 8 | Binomial coefficient in the PMF; CDF as a finite sum. |
| 9 | Binomial PMF and CDF plots for n=5 and p=1/3. |
| 10 | Binomial mean and variance from independent Bernoulli indicators. |
| 11 | Binomial theorem: powers of x+y and combinatorial coefficients. |
| 12 | Pascal recurrence and induction proof idea; proof explicitly not required for the exam. |
| 13 | Binomial MGF. |
| 14 | Sums of independent binomials with the same success probability; interpretation and MGF proof. |
| 15 | Geometric PMF and CDF; trial index of the first success, with support 1,2,…. |
| 16 | Geometric-series derivation of the geometric CDF. |
| 17 | Geometric MGF and its domain of existence. |
| 18 | Geometric mean and variance using MGF differentiation; see correction note below. |
| 19 | Poisson PMF and count-model examples: particles, calls, arrivals. |
| 20 | Poisson MGF. |
| 21 | Poisson mean and variance; see correction note below for the MGF notation. |
| 22 | Sums of independent Poisson variables; MGF proof exercise. |
| 23 | Hypergeometric PMF, mean, variance; sampling without replacement. |
| 24 | Closing page; no additional topic. |

### [Slides/Set3_solutions_selected_exercises.pdf](<../Slides/Set3_solutions_selected_exercises.pdf>) — 11 pages

Handwritten selected solutions. The actual page order differs from the list on the first page; indexed below.

| PDF page | Topic / content |
| --- | --- |
| 1 | Selected-exercise list; worked Set3 exercise 12: binomial bonus count, reward intervals, and cumulative probabilities. |
| 2 | Set3 exercise 2(a,b): random-walk PMF; Bernoulli step indicators; binomial representation; parity constraint. |
| 3 | Set3 exercise 2(c): conditional path probability; exercise 4: lotto success probability and geometric mean waiting time. |
| 4 | Set3 exercise 9: binomial damaged-glass counts; total probability; Bayes for the factory. |
| 5 | Set3 exercise 5: blood-group Bernoulli indicators; binomial probability, mean, variance, and standard deviation. |
| 6 | Set3 exercise 8: binomial compliant-ECU counts and a second binomial model for defect-free weeks. |
| 7 | Set3 exercise 10: nested binomial models for defective items, affected packages, and batch acceptance. |
| 8 | Set3 exercise 13: k-out-of-n reliability, conditional independence, expected failures; exercise 14(a,b): binomial replacement rule. |
| 9 | Set3 exercise 14(c,d): geometric waiting time to the first replaced package. |
| 10 | Set3 exercise 19: fair/biased die mixture; PMF/CDF; expectation and variance. |
| 11 | Set3 exercise 22: distinguish physical balls with equal labels; equiprobable sample space; sum PMF; moments and interval events. |

### [Slides/Set4.pdf](<../Slides/Set4.pdf>) — 5 pages

Exercise sheet, not a lecture deck. Detailed mappings for all 22 exercises are in section 3.4.

| PDF page | Topic / content |
| --- | --- |
| 1 | Continuous-variable exercises 1–5: uniform waiting; exponential comparison; nonlinear Gaussian power; normal measurement error; normal supplier mixture. |
| 2 | Exercises 6–10, beginning: normal tolerances/conditional probabilities/quantiles; binomial counts of Gaussian outliers; exponential lifetimes. |
| 3 | Exercise 10 conclusion and exercises 11–16: exponential memorylessness; geometric repeat time; expected diode current; lifetime mixtures; power-law density. |
| 4 | Exercises 17–21, beginning: recovering Gaussian parameters; uniform/normal production mixture; binomial counts; piecewise/polynomial density and moments. |
| 5 | Exercise 21 conclusion and exercise 22: affine mean/variance transformation; normalize a density by finding a support endpoint. |

### [Slides/algebra_not_sigma_algebra.pdf](<../Slides/algebra_not_sigma_algebra.pdf>) — 3 pages

Supplement to M1 p.11, exercise 8: finite-operation closure does not imply countable-operation closure.

| PDF page | Topic / content |
| --- | --- |
| 1 | Exercise statement and start of proof: algebra generated by half-open intervals; R, empty set, and finite unions. |
| 2 | Complements, De Morgan's laws, finite intersections; start of a countable-union counterexample. |
| 3 | Union of shrinking-right-endpoint intervals gives an open interval; failure of countable closure; algebra/σ-algebra summary. |

### [Annotated slides/Nota 9 ott 2025.pdf](<../Annotated slides/Nota 9 ott 2025.pdf>) — 1 pages

One handwritten note developing dice PMFs and expectation.

| PDF page | Topic / content |
| --- | --- |
| 1 | Handwritten dice note: one-die PMF; two-dice-sum PMF; expectations 3.5 and 7; PMF plot. Connects MMCS4 p.4 and MMCS8 pp.3,11. |

### [Annotated slides/Set1.pdf](<../Annotated slides/Set1.pdf>) — 10 pages

The same 50 Set1 questions, with inserted working especially for invitation constraints, paths, and rooks. See section 3.1 for each question.

| PDF page | Topic / content |
| --- | --- |
| 1 | Set1 exercises 1–7: product rule; permutations; constrained assignments; distinct/identical objects; repeated arrangements. |
| 2 | Exercises 8–16, beginning: combinations; committees; seating; password constraints; unions/complements of events. |
| 3 | Inserted handwritten solution to exercise 12: subtract forbidden invitation groups; split the together-or-neither cases. |
| 4 | Exercise 16 conclusion and exercises 17–24: independent dice colors; urns; tagging; sampled exam questions; hotels; balanced groups; three-event inclusion–exclusion. |
| 5 | Exercises 25–31: polygon vertices; birthdays; special ball; urn colors; Braille; shoe pairs; dice sums. |
| 6 | Exercises 32–39: committee complement; card unions; languages; nonuniform die; lottery events; disjointness; dice sums; increasing codes. |
| 7 | Exercises 40–45: Venn regions; occupancy; ordered sampling; grid paths; nonattacking rooks; minimum of dice. |
| 8 | Inserted handwritten solution to exercise 43: encode paths as up/right strings; binomial coefficients and symmetry. |
| 9 | Inserted handwritten solution to exercise 44: row/column restrictions and sequential counts for rooks. |
| 10 | Exercises 46–50: bridge deals; multinomial group allocation; distinguishable versus identical objects; stars-and-bars. Marked program-dependent in the source. |

### [Annotated slides/Set2 2.pdf](<../Annotated slides/Set2 2.pdf>) — 6 pages

The same 30 Set2 questions, with inserted Bayes/total-probability solutions. See section 3.2.

| PDF page | Topic / content |
| --- | --- |
| 1 | Set2 exercises 1–6, beginning: independent-system reliability; repeated dice; manufacturer mixture; coin Bayes; without-replacement draws; contracts. |
| 2 | Inserted worked solutions to exercises 3–4: total probability and Bayes for manufacturers and coin types. |
| 3 | Exercise 6 conclusion and exercises 7–12: contract conditioning; Monty Hall; urn transfer; guessed quiz; key searches; system reliability. |
| 4 | Exercises 13–19: transmission errors; card dealing; inverse Bayes; urn transfer; independent shots; admissions; sequential escape paths. |
| 5 | Exercises 20–26, beginning: supplier Bayes; births; diagnostic test; replacement versus no replacement; latent urn; aces; training course. |
| 6 | Exercise 26 conclusion and exercises 27–30: changing-urn chain rule; insurance mixtures; conditional independence of quality tests; urn mixtures with/without replacement. |

### [Annotated slides/Set3.pdf](<../Annotated slides/Set3.pdf>) — 8 pages

The same 22 Set3 questions, with distribution labels, worked mixtures, and an explicit conditional-expectation derivation. See section 3.3.

| PDF page | Topic / content |
| --- | --- |
| 1 | Set3 exercises 1–6, beginning: binomial quiz; random walk; geometric/two-success waiting; lotto; inheritance; hypergeometric versus binomial cards. Handwritten model labels added. |
| 2 | Exercise 6 conclusion and exercises 7–9: binomial survey; limiting dispersion as p approaches endpoints; ECU quality; factory mixture. |
| 3 | Exercises 9 conclusion and 10–14: nested binomial sampling; two-part reliability; rewards; k-out-of-n system; screw-package replacement. |
| 4 | Exercises 14 conclusion and 15–20, beginning: weighted factory mixture; geometric waiting; hypergeometric survey; Poisson counts; mixed dice; Poisson mixture. |
| 5 | Inserted handwritten solution to exercise 19: fair/biased die mixture; PMF; expectation and second-moment method. |
| 6 | Exercise 20 conclusion and exercises 21–22: Poisson mixture; mobile-phone replacement binomial; sum of draws without replacement. Handwritten sample-space/PMF work added. |
| 7 | Inserted handwritten solution to exercise 20: condition a Poisson count on its random rate; marginalize; begin expectation calculation. |
| 8 | Exercise 20 continuation: conditional expectations and total expectation E[X]=E[E[X given rate]]. |

### [Annotated slides/Set4 2.pdf](<../Annotated slides/Set4 2.pdf>) — 11 pages

The same 22 Set4 questions, with normal/exponential/uniform calculations, R calls, and piecewise-density working. See section 3.4.

| PDF page | Topic / content |
| --- | --- |
| 1 | Set4 exercises 1–5: uniform/exponential waiting; nonlinear normal power; normal measurement errors; normal supplier mixture. |
| 2 | Inserted solution to exercise 3: E[V²] from variance; transform a power threshold; standardize a normal; R pnorm calls. |
| 3 | Inserted solution to exercise 4(a): normal symmetry; tail quantiles; R qnorm; determining the error scale. |
| 4 | Exercises 5 conclusion and 6–10: normal quality tolerances; conditional probabilities; outlier counts; parameter recovery; exponential lifetimes. |
| 5 | Inserted solution to exercise 7: two normal tails; binomial count of spokes outside two standard deviations. |
| 6 | Exercise 10 conclusion and exercises 11–16: exponential memorylessness; repeat waiting; nonlinear uniform expectation; website arrivals; battery mixtures; power-law density. |
| 7 | Inserted solution to exercise 10: exponential survival and memorylessness; binomial survivor count. |
| 8 | Inserted solution to exercise 12: expectation of a nonlinear function of uniform voltage; direct integration and uniform MGF. |
| 9 | Exercises 17–21, beginning: Gaussian parameter recovery; uniform/normal supplier mixture; valve counts; piecewise/polynomial density. |
| 10 | Inserted solution to exercise 15: exponential interval likelihoods; total probability; Bayes for battery brand. |
| 11 | Exercise 21 conclusion and exercise 22; appended exercise 20 working: affine moment transformation; density support; geometric normalization and piecewise moment integration. |

### Reading notes for formulas and ambiguous source wording

This index names the intended concepts rather than reproducing every printed formula. A few source mistakes matter when revising:

- **M7 p.4:** the displayed order-statistic expression is a **density**, although labeled with an uppercase F.
- **M8 pp.27–28:** correlation ranges from −1 to 1; Cov(X,X)=Var(X), whereas Corr(X,X)=1 when the variance is positive.
- **M9 pp.3–4:** positive integer raw moments of a Bernoulli(p) variable equal p, not zero; its CDF is 0 for x<0, 1−p for 0≤x<1, and 1 for x≥1.
- **M9 pp.18,21:** MGF second derivatives give E[X²]; variance requires subtracting E[X]². The printed geometric and Poisson variance values are the intended variance formulas, not the raw second derivatives.
- **M8 p.19:** keep inside-interval and tail probabilities separate when interpreting Chebyshev versus normal probabilities.
- **Set1 exercise 13:** seating arrangements are identified using the source’s neighbor-equivalence convention, including reversal; the selected solution discusses this.
- **Set2 exercise 29:** use the explicitly stated independence *conditional on item quality*; it does not automatically imply unconditional independence.
- **June Mastrantonio exercise 2:** the source says “credible interval” but gives no prior; the likely intended methods are classical confidence intervals. The mapping retains this ambiguity.

## 3. Exercise names and the slide concepts used

A reference such as **M3 pp.7–14** points to the exact lecture pages in section 2. **E01–E09** mark an extension or missing lecture treatment, as defined in section 1. “Derived” means the exercise combines supplied foundations into a model not separately taught in the decks. These tables identify methods, not numerical solutions.

### 3.1 Set1 — elementary probability and combinatorics

Source: [Exercises/Set1.pdf](<../Exercises/Set1.pdf>).

Annotated counterpart: [Set1.pdf](<../Annotated slides/Set1.pdf>). Questions 46–50 carry the source’s program-dependent marker; this document includes them without claiming they are examinable.

| Exercise | PDF page(s) | Descriptive name | Concepts used / role in the question | Read first |
| --- | --- | --- | --- | --- |
| 1 | 1 | Licence plates, with and without repeated characters | Product rule; independent position choices; ordered selections without repetition. | M2 pp.3,5 |
| 2 | 1 | Four die-roll outcome sequences | Product rule; ordered outcomes with repetition; distinguish sequences from sums. | M2 pp.2–3 |
| 3 | 1 | Assign twenty workers to twenty jobs | One-to-one assignments; permutations of distinguishable objects. | M2 p.5 |
| 4 | 1 | Four musicians and four instruments | Permutations; constraints on allowed assignments; count restricted cases. | M2 pp.3,5 |
| 5 | 1 | Distribute four different books to seven children | Functions/assignments with repetition versus injective ordered assignments. | M2 pp.3,5 |
| 6 | 1 | Arrange colored wooden blocks | Repeated-object permutations; divide by factorials for indistinguishable colors (E01). | M2 pp.5,7; selected Set1 solutions p.1 |
| 7 | 1 | Present five distinct awards to students | Product rule versus ordered selections; whether multiple awards may go to one person. | M2 pp.3,5 |
| 8 | 2 | Handshakes among twenty people | Unordered pairs; combinations; avoid counting each pair twice. | M2 p.7 |
| 9 | 2 | Select and pair dancers | Choose two subsets, then count bijections between the chosen groups. | M2 pp.3,5,7 |
| 10 | 2 | Seven gifts with at most one per child | Ordered selection/injective assignment of distinct gifts to children. | M2 p.5 |
| 11 | 2 | Committee with political-party quotas | Product of combinations for disjoint categories. | M2 pp.7–9 |
| 12 | 2 | Invite enemies or friends who attend together | Restricted combinations; subtract forbidden groups; split together-or-neither cases. | M2 p.7; Annotated Set1 p.3 |
| 13 | 2 | Carlo and Francesca: bar and round-table seating | Linear/circular arrangements; adjacency probability; rotational/reflection equivalence specified by source (E01). | M2 pp.5–6; selected Set1 solutions pp.22–23 |
| 14 | 2 | Passwords with minimum digits and letters | Choose characters by category; sum over allowed digit counts; permute selected characters. | M2 pp.3,5,7; selected Set1 solutions pp.3–4 |
| 15 | 2 | Rings and necklaces | Union, intersection, complement, and two-event inclusion–exclusion. | M1 pp.8–9,13 |
| 16 | 2–3 | Cigarette and cigar smokers | Complement of a union; one event excluding its intersection with another. | M1 pp.13,15 |
| 17 | 3 | Two colored dice match | Disjoint color cases; product probabilities for independent dice; unequal color probabilities. | M1 p.12; M3 pp.15–17; selected Set1 solutions p.24 |
| 18 | 3 | Three balls with the same or different colors | Sampling without replacement; combinations by category; disjoint-case sum; hypergeometric-style counting. | M2 pp.4,7–9; M9 p.23 |
| 19 | 3 | Recapture tagged elks | Hypergeometric model for tagged animals in a fixed sample without replacement. | M9 p.23; M2 p.7 |
| 20 | 3 | Exam samples from prepared problems | Hypergeometric count of familiar questions; exact/all and at-least thresholds. | M9 p.23; selected Set1 solutions p.7 |
| 21 | 3 | Infer the drawer size from red-sock probability | Combination ratio; unordered pair sampling without replacement; solve a probability equation. | M2 pp.2,7; M9 p.23 |
| 22 | 3 | Three guests choose different hotels | Equiprobable ordered assignments; product rule; count injective assignments. | M2 pp.2–5 |
| 23 | 3 | Split men and women into balanced groups | Combination ratio for a group sample; hypergeometric balance constraint. | M2 pp.7–9; M9 p.23 |
| 24 | 3–4 | Read zero, one, or several newspapers | Three-event inclusion–exclusion; Venn regions; exactly-one counts; complement. | M1 pp.8,13; selected Set1 solutions p.5 develops the three-event extension |
| 25 | 4 | Choose nonconsecutive polygon vertices | Unordered pairs; count/subtract adjacent pairs; symmetry. | M2 pp.2,7; selected Set1 solutions p.13 |
| 26 | 4 | Shared birthdays | Complement of all-distinct outcomes; product rule with/without repeated birthday values. | M2 pp.10–11 |
| 27 | 4 | Include a special ball in a sample | Symmetry or combinations; sampling without replacement; union over possible draw positions. | M2 pp.2,5,7; selected Set1 solutions p.11 |
| 28 | 4 | One white and two black balls | Hypergeometric probability; product of category combinations over total combinations. | M2 pp.7–9; M9 p.23 |
| 29 | 4 | Braille patterns and rectangular dot sets | Binary choices; exclude empty pattern; choose four positions; count geometric subsets. | M2 pp.2–3,7 |
| 30 | 4 | Complete pairs among four selected shoes | Constrained combination counting; distinguish complete pairs from single shoes; complement for at least one pair. | M2 pp.3,7; M1 p.13; selected Set1 solutions p.14 |
| 31 | 4 | Two- and three-dice sums | Ordered equiprobable outcomes; enumerate favorable tuples; induced distribution of a sum. | M2 pp.2–3; M4 pp.4,9 |
| 32 | 5 | Committee containing a mathematician | Combination ratio; at-least-one event by complement; hypergeometric interpretation. | M1 p.13; M2 pp.7–9; M9 p.23 |
| 33 | 5 | Club face card versus club or face card | Intersection versus union; count overlap once; inclusion–exclusion. | M1 pp.7–9,13; M2 p.2 |
| 34 | 5 | Speak neither English nor Spanish | Complement of a union and inclusion–exclusion. | M1 pp.13,15 |
| 35 | 5 | A nonuniform die | Normalize unequal elementary probabilities; probability space; sum masses over events. | M1 pp.12–14; M4 pp.7–8 |
| 36 | 5 | Lottery prize liked by Laura or Mark | Exactly one versus at least one versus neither; set differences and overlaps. | M1 pp.8–9,13 |
| 37 | 5 | Probability bound for disjoint events | Set inclusion A⊆B-complement; monotonicity of probability; disjointness. | M1 pp.8–9,12–13; M3 p.16 |
| 38 | 5 | Soft four in a dice game | Translate a verbal condition into ordered outcomes; compare event subsets. | M2 pp.2–3; M4 p.4 |
| 39 | 5 | Distinct and increasing safe-code digits | Ordered selections for distinct digits; combinations for strictly increasing digits; equal-likelihood ratio. | M2 pp.2,5,7 |
| 40 | 6 | Instrument, sport, and language activities | Three-event Venn regions; subtract overlaps; add the triple intersection where needed. | M1 pp.8,13; Set1 24 as a three-event worked model |
| 41 | 6 | Occupied cells include a designated subset | Unordered subset sample space; force specified occupied cells, choose remaining cells freely. | M2 pp.2,7; selected Set1 solutions p.18 |
| 42 | 6 | Red draws at specified positions | Ordered sampling without replacement; sample-space size; symmetry; joint probabilities; distinguish i=j from i≠j. | M2 p.5; M3 pp.2,22; selected Set1 solutions pp.16–17 |
| 43 | 6 | Monotone grid paths through a point | Encode paths as up/right strings; choose step positions; multiply counts for the two path segments. | M2 pp.3,7; Annotated Set1 p.8; selected Set1 solutions p.19 |
| 44 | 6 | Place eight nonattacking rooks | Restricted row/column assignments; ordered versus unordered placements; matching permutations. | M2 pp.2–5,7; Annotated Set1 p.9; selected Set1 solutions p.15 |
| 45 | 6 | Minimum of three dice | Minimum survival event requires every die above a threshold; independence; complements. | M7 p.2; M3 p.22; M4 p.8 |
| 46 | 7 | Deal a bridge hand to four players | Multinomial allocation of distinguishable cards to labeled groups of fixed sizes (E01). | M2 pp.5,7; Set1 p.7 |
| 47 | 7 | Split people into committees of sizes 3, 4, 5 | Multinomial coefficient; successive combinations; group labels/sizes (E01). | M2 pp.5,7; selected Set1 solutions p.3 |
| 48 | 7 | Assign eight teachers to four schools | Product rule with unrestricted counts; multinomial coefficient for equal-sized allocations (E01). | M2 pp.3,5,7; Set1 p.7 |
| 49 | 7 | Distribute identical blackboards | Stars-and-bars; weak versus positive integer compositions; minimum-one constraints (E01). | selected Set1 solutions p.20; M2 provides counting foundations |
| 50 | 7 | Counts of fish by species | Stars-and-bars; fix or lower-bound one species count; distinguish count vectors from ordered catches (E01). | selected Set1 solutions p.21; M2 provides counting foundations |

### 3.2 Set2 — conditional probability and independence

Source: [Exercises/Set2.pdf](<../Exercises/Set2.pdf>).

Annotated counterpart: [Set2 2.pdf](<../Annotated slides/Set2 2.pdf>). The same numbered questions occur there, with an extra worked page for questions 3–4.

| Exercise | PDF page(s) | Descriptive name | Concepts used / role in the question | Read first |
| --- | --- | --- | --- | --- |
| 1 | 1 | Parallel relay network with a series branch | Series intersections; parallel union via complement; independent component events. | M1 p.13; M3 pp.15–17,22 |
| 2 | 1 | Obtain dice sum five before sum seven | Independent repeated trials; first decisive outcome; sum disjoint stopping-time cases; geometric series. | M3 pp.15,22; M9 pp.15–16 |
| 3 | 1 | Infer the manufacturer of a defective item | Partition by manufacturer; total defect probability; Bayes posterior. | M3 pp.7–14; Annotated Set2 p.2 |
| 4 | 1 | Fair, two-headed, or two-tailed coin | Mixture probability of heads; Bayes update on coin identity. | M3 pp.7–14; Annotated Set2 p.2 |
| 5 | 1 | Three white draws and the third ball's color | Chain rule without replacement; marginal symmetry of an individual draw. | M2 pp.4,7; M3 p.22 |
| 6 | 1–2 | Furniture and computer contracts | Joint/conditional probabilities; partition by furniture sale; total probability; exactly one; Bayes. | M1 p.13; M3 pp.2–14 |
| 7 | 2 | Monty Hall: switch or stay | Conditional probability with an informed host; distinguish observed information from random elimination. | M3 pp.4,11,21 |
| 8 | 2 | Transfer a ball, then observe white | Condition on transferred color; total probability in the updated urn; Bayes. | M3 pp.7–14,22 |
| 9 | 2 | Guess five multiple-choice questions | Independent success/failure sequences; binomial tail; complement for none/at least one correct. | M3 p.22; M9 pp.5–10 |
| 10 | 2 | Find a key while discarding tested keys | Chain rule without replacement; symmetry of the successful key's position; not geometric. | M2 p.5; M3 p.22 |
| 11 | 2 | Find a key with versus without replacement | Changing conditional probabilities versus iid trials; geometric model only with replacement. | M3 pp.15,22; M9 pp.15–18 |
| 12 | 2 | Series of two parallel subsystems | Independent reliability events; condition on failed component; reverse conditioning by Bayes. | M1 p.13; M3 pp.4,11,15,22 |
| 13 | 3 | Binary-channel transmission errors | Sent/received joint events; total probability; inverse conditional errors; Bayes. | M3 pp.2–14 |
| 14 | 3 | Deal one ace to each bridge player | Conditional sequential placement or favorable-deal counting; without replacement. | M2 pp.5,7; M3 p.22 |
| 15 | 3 | Recover a company's defect rate from a posterior | Rearrange Bayes/total-probability equations; prior source probabilities versus posterior probabilities. | M3 pp.7–14 |
| 16 | 3 | Randomly choose an urn, then transfer a ball | Multi-stage event tree; condition on initial urn; changing composition; sum disjoint paths. | M3 pp.7–8,22 |
| 17 | 3 | At least one target hit in two shots | Independent repetitions; complement of both misses. | M1 p.13; M3 pp.15,22 |
| 18 | 3 | Admissions to Oxford and Stanford | Inclusion–exclusion and complement; conditional probability from a known intersection. | M1 p.13; M3 pp.2,4 |
| 19 | 3 | Escape through three doors within four hours | Dice-sum probabilities; partition by first door; conditional remaining-door choices; admissible path enumeration. | M2 pp.2–3; M3 pp.7–8,22; M4 p.4 |
| 20 | 4 | Infer a failed transistor's supplier | Total probability of failure; Bayes posterior on supplier. | M3 pp.7–14 |
| 21 | 4 | Survival with versus without Cesarean delivery | Total-probability equation; recover an unknown conditional probability. | M3 pp.7–8 |
| 22 | 4 | Recover diagnostic-test sensitivity | Bayes reversed; distinguish positivity, disease prevalence, and disease-given-positive. | M3 pp.11–14 |
| 23 | 4 | Defective batteries with/without replacement | Hypergeometric/conditional sampling without replacement; independent trials with replacement; complement. | M2 p.7; M3 pp.15,22; M9 pp.5–8,23 |
| 24 | 4 | A latent urn selected by a biased coin | Mixture probabilities; draws conditionally independent given the urn; posterior predictive probability; Bayes after two white draws. | M3 pp.7–15,22; selected Set2 solutions p.5 |
| 25 | 4 | Two aces and the second-card marginal | Joint probability; conditional probability without replacement; symmetry/marginalization. | M3 pp.2,4,7,22 |
| 26 | 4–5 | Training course and later income increase | Total probability over course attendance; Bayes after observed improvement. | M3 pp.7–14 |
| 27 | 5 | Reinforced urn sequence BWWB | Chain rule with changing urn counts; conditional probabilities at each stage; no iid assumption. | M3 p.22; selected Set2 solutions p.2 |
| 28 | 5 | New versus old policyholders | Mixture of risk classes; independence within a fixed class across years; Bayes by class. | M3 pp.7–15,19,22 |
| 29 | 5 | Two quality tests conditional on true quality | Conditional independence; false rejection by union/complement; false acceptance by intersection. | M1 p.13; M3 pp.15,22; selected Set2 solutions p.6 |
| 30 | 5 | Pick an urn and draw two colors | Total probability across urns; within-urn ordered events; with/without replacement. The wording of part (b) and printed answers do not agree; check whether joint or posterior probability is intended. | M2 pp.4,7; M3 pp.2–14,22 |

### 3.3 Set3 — discrete random variables

Source: [Exercises/Set3.pdf](<../Exercises/Set3.pdf>).

Annotated counterpart: [Set3.pdf](<../Annotated slides/Set3.pdf>). Selected worked solutions are stored in [Set3_solutions_selected_exercises.pdf](<../Slides/Set3_solutions_selected_exercises.pdf>), despite being in the Slides folder.

| Exercise | PDF page(s) | Descriptive name | Concepts used / role in the question | Read first |
| --- | --- | --- | --- | --- |
| 1 | 1 | Correct answers from random guessing | Binomial count; at-least-four tail; binomial mean and variance. | M9 pp.5–10; M4 p.8 |
| 2 | 1 | Symmetric random walk | Sum/transform of Bernoulli steps; binomial forward-step count; parity support; conditional path probability. | M4 p.7; M6 p.2; M9 pp.5–10; M3 p.4 |
| 3 | 1 | Search for one or two correct keys with replacement | Geometric first-success time; waiting for two distinct required successes; partition by which success occurs first (E09). | M9 pp.15–18; M3 p.22 |
| 4 | 1 | Bet on an overdue lotto number | Independence across weeks; fixed one-week success probability; geometric mean waiting time; avoid gambler's fallacy. | M2 p.7; M3 p.15; M9 pp.15–18 |
| 5 | 1 | Children with blood group O | Bernoulli inheritance indicators; binomial count; PMF, mean, standard deviation. | M9 pp.3–10; M8 p.18 |
| 6 | 1–2 | Red cards with versus without replacement | Hypergeometric count without replacement; binomial count after replacing/shuffling; independence criterion. | M9 pp.5–10,23; M3 p.15 |
| 7 | 2 | Completed telephone questionnaires | Binomial PMF/CDF; expectation; standard deviation; dispersion as success probability tends to 0 or 1. | M9 pp.8–10; M8 p.18 |
| 8 | 2 | Noncompliant ECUs across shipments | Binomial defect count; complements/tails; independent weeks; second Bernoulli/binomial model for defect-free shipments. | M9 pp.5–10; M1 p.13; M3 p.22 |
| 9 | 2–3 | Damaged glasses from two factories | Conditional binomial counts; total probability of any damage; Bayes for factory identity. | M9 pp.5–10; M3 pp.7–14 |
| 10 | 3 | Accept or reject packages and batches | Nested binomials: defects within one box; number of affected boxes; total defects in 100 items. | M9 pp.5–10,14; selected Set3 solutions p.7 |
| 11 | 3 | Devices needing both components | Independent series-system reliability; binomial count of working devices; tail as a finite sum. | M3 pp.15,22; M9 pp.5–10 |
| 12 | 3 | Bonus stickers and free potato chips | Binomial bonus count; PMF; translate rewards into integer intervals and CDF events. | M9 pp.5–10; M4 p.8 |
| 13 | 3 | Six-out-of-ten system | Binomial reliability threshold; conditional independence of a component and other components; expected failures. | M9 pp.5–10; M3 pp.15,22; M8 p.11 |
| 14 | 3–4 | Replace screw packages and wait for the first replacement | Binomial defect threshold becomes a package-level Bernoulli probability; geometric waiting time and mean. | M9 pp.5–10,15–18 |
| 15 | 4 | Two machines with different defect rates | Production-rate-weighted source probabilities; total probability; Bayes; geometric wait to a defect. | M3 pp.7–14; M9 pp.15–18 |
| 16 | 4 | Roll a die until the first six | Geometric PMF, survival probability, and expectation; support counts the successful trial. | M9 pp.15–18 |
| 17 | 4 | Sample houses below the poverty line | Hypergeometric exact/at-most/at-least probabilities; complement. | M9 p.23; M4 p.8 |
| 18 | 4 | Daily and weekly murder counts | Poisson model; time-rate scaling; zero and upper-tail probabilities; independent count addition. | M9 pp.19–22 |
| 19 | 4 | Mixture of fair and biased dice | Total probability for a mixture PMF; expectation and second moment; variance. | M3 pp.7–8; M4 p.7; M8 pp.3–5,13; Annotated Set3 p.5 |
| 20 | 4–5 | Poisson variable with a random two-point rate | Conditional Poisson PMFs; marginal mixture; conditional expectation and tower property (E05). | M9 pp.19–21; M3 pp.7–8; Annotated Set3 pp.7–8 |
| 21 | 5 | Phones that must be replaced | Compose conditional event probabilities to obtain replacement success probability; binomial count across phones. | M3 pp.4,22; M9 pp.5–10 |
| 22 | 5 | Sum of two drawn ball labels, including repeated fours | Choose physical-ball sample space; induced sum PMF; non-equiprobable label outcomes; interval probabilities. | M2 pp.2,7; M4 pp.4,7–8; M6 p.2 |

### 3.4 Set4 — continuous random variables, stored in the Slides folder

Source: [Slides/Set4.pdf](<../Slides/Set4.pdf>).

Annotated counterpart: [Set4 2.pdf](<../Annotated slides/Set4 2.pdf>). Named uniform, normal, and exponential formulas are illustrated here; these are not additional MMCS lecture decks.

| Exercise | PDF page(s) | Descriptive name | Concepts used / role in the question | Read first |
| --- | --- | --- | --- | --- |
| 1 | 1 | Scheduled bus and a uniformly arriving passenger | Uniform arrival time (E02); waiting time as a piecewise function; interval lengths; union of arrival windows. | M4 pp.10–11; M6 pp.4,8; Set4 1 |
| 2 | 1 | Uniform versus exponential bus waiting | Infer uniform support from its mean (E02); conditional survival; exponential model and memorylessness (E04). | M3 p.4; M4 p.11; Set4 2 and Annotated Set4 pp.1,7 |
| 3 | 1 | Resistor power from normal voltage | Nonlinear transformation W=V²/R; E[V²] from mean/variance; two normal tails (E03). | M6 p.8; M8 pp.9,13; Annotated Set4 p.2 |
| 4 | 1 | Normal measurement errors and outlier counts | Normal symmetry/quantiles (E03); solve for error scale; binomial number of measurements outside tolerance. | M4 p.11; M9 pp.5–10; Annotated Set4 p.3 |
| 5 | 1–2 | Nonconforming goods from two normal suppliers | Normal interval probabilities (E03); weighted total probability by supplier. | M3 pp.7–8; M4 p.11; Set4 5 |
| 6 | 2 | Tomato-can weight tolerances | Normal tails, quantiles, and scale (E03); conditional probability restricted to conforming cans. | M3 p.4; M4 p.11; Set4 6 |
| 7 | 2 | Wheel spokes beyond two standard deviations | Normal standardization and symmetric tails (E03); binomial outlier count in 100 items. | M9 pp.5–10; M4 p.11; Annotated Set4 p.5 |
| 8 | 2 | Infer girls' height distribution | Recover normal parameters from CDF values/quantiles (E03); upper-tail conditional probability. | M3 p.4; M4 pp.5–6,11; Set4 8 |
| 9 | 2 | Valve diameters conditional on meeting standards | Normal interval probabilities (E03); condition on a tolerance interval. | M3 p.4; M4 p.11; Set4 9 |
| 10 | 2–3 | Exponential component lifetimes and survivors | Exponential survival/memorylessness (E04); binomial number lasting beyond a threshold. | M4 p.11; M9 pp.5–10; Annotated Set4 p.7 |
| 11 | 3 | Chemical reactions and first repeat | Exponential tail/conditional duration (E04); convert an insufficient reaction into a Bernoulli event; geometric mean wait. | M3 p.4; M9 pp.15–18; Set4 11 |
| 12 | 3 | Expected diode current from uniform voltage | Expectation of a nonlinear function; integrate against uniform density (E02); uniform MGF route. | M8 pp.9,37; Annotated Set4 p.8 |
| 13 | 3 | Time between website visits | Exponential waiting and memorylessness (E04); survival/arrival complements; check that λ is a rate. | M3 p.4; M4 p.11; Set4 13 |
| 14 | 3 | Count components exceeding three hours | Exponential tail (E04) produces a success probability; binomial count of long-lived components. | M9 pp.5–10; M4 p.11; Set4 14 |
| 15 | 3 | Infer a battery brand from lifetime interval | Exponential CDF differences (E04); total probability and Bayes using interval evidence. | M3 pp.7–14; M4 p.11; Annotated Set4 p.10 |
| 16 | 3 | Normalize a power-law flashlight lifetime | Density normalization; piecewise CDF; continuous expectation; survival probability. | M4 pp.10–13; M8 p.6 |
| 17 | 4 | Washer diameters and unknown Gaussian parameters | Normal interval probability and inverse-quantile equations (E03). | M4 p.11; Set4 17; normal-method examples in Annotated Set4 pp.2–3 |
| 18 | 4 | Detergent from uniform and normal production lines | Uniform/normal component models (E02/E03); mixture tail; Bayes by line; binomial count of small fills. | M3 pp.7–14; M9 pp.5–10; Set4 18 |
| 19 | 4 | Valve parameter recovery and purchase counts | Infer Gaussian scale from a tail (E03); conditional intervals; binomial count in a purchase. | M3 p.4; M4 p.11; M9 pp.5–10; Set4 19 |
| 20 | 4 | Piecewise linear density | Integrate each support piece; find a normalization constant; compute first/second moments and variance. | M4 pp.10–13; M8 pp.6–7,13; Annotated Set4 p.11 |
| 21 | 4–5 | Symmetric quadratic density and affine transformation | Normalize a polynomial PDF; symmetry for mean; variance by second moment; E[2X+3] and Var(2X+3). | M4 p.10; M8 pp.6–7,11,13,17 |
| 22 | 5 | Find the endpoint of a quadratic density's support | Normalize by integrating over unknown support; first and second moments; variance. | M4 pp.10–13; M8 pp.6–7,13 |

### 3.5 Probability exam — 250207_part2.pdf

Source: [Exercises/250207_part2.pdf](<../Exercises/250207_part2.pdf>).

PDF pages 2–3 are blank answer space; both questions are on page 1. The source says 1≤x≤A in exercise 1; retain that support when consulting other versions.

| Exercise | PDF page(s) | Descriptive name | Concepts used / role in the question | Read first |
| --- | --- | --- | --- | --- |
| 1 | 1 | Linear density, logarithmic transform, and a limiting sequence | (1–2) normalize support and integrate CDF; (3–4) moments/variance; (5–7) increasing log transformation; (8) X_n=1+X/n and convergence (E06). | M4 pp.10–13; M6 p.4; M8 pp.6–7,13; limiting-sequence theory not explicitly supplied |
| 2 | 1 | Telephone calls received by two clerks | (1) choose Poisson count models; (2–3) PMF and tails at given means; (4) maximum of two counts. Product-of-CDF calculation needs an independence assumption not stated in the question. | M9 pp.19–21; M4 p.8; M7 p.3 |

### 3.6 Probability exam — 250220_part2.pdf

Source: [Exercises/250220_part2.pdf](<../Exercises/250220_part2.pdf>).

PDF pages 2–3 are blank answer space. In exercise 2(5), the number typed is random; replacing it by its mean is not the same model.

| Exercise | PDF page(s) | Descriptive name | Concepts used / role in the question | Read first |
| --- | --- | --- | --- | --- |
| 1 | 1 | Sum, minimum, and conditioning for two uniforms | (1) independent events; (2) minimum CDF/PDF; (3–4) moments and covariance of a sum; (5) conditional shifted-uniform density; (6) triangular sum density via convolution, derived (E09); (7) product of uniform MGFs (E02). | M3 p.15; M5 pp.12–14; M6 p.4; M7 p.2; M8 pp.9–13,24,34,37–38; Annotated Set4 p.8 |
| 2 | 1 | Typing counts and rare errors | (1–3) Poisson model/moments/tails; (4) binomial error count for eight characters; (5) condition on a Poisson character count and sum zero-error probabilities: Poisson thinning (E09), or equivalent expectation calculation. | M9 pp.5–10,19–22; M3 pp.7–8; M8 p.9; conditional-count foundation M5 p.13 |

### 3.7 Probability quiz — 250901_quiz.pdf

Source: [Exercises/250901_quiz.pdf](<../Exercises/250901_quiz.pdf>).

| Exercise | PDF page(s) | Descriptive name | Concepts used / role in the question | Read first |
| --- | --- | --- | --- | --- |
| 1 | 1 | Product expectation of geometric variables | Recover E[XY] from covariance and geometric means; independence is not assumed. | M8 p.26; M9 pp.15–18 |
| 2 | 1 | Uniform duration given elapsed time | Conditional survival as ratio of interval probabilities; uniform model (E02), which is not memoryless. | M3 p.4; M4 p.11; Set4 1–2 |
| 3 | 1 | A two-by-two joint distribution | Fill remaining joint mass; marginals; conditional law; independence check. | M5 pp.5,8,13–14; M8 p.3 |
| 4 | 1 | Center and scale the sample mean of job durations | CLT for √n times a centered mean (E06); mean/variance scaling and required sampling assumptions. | M8 pp.11,17,24; dedicated CLT theory not supplied |

### 3.8 June collection — Fontana exercises

Source: [Exercises/June23 (1)/03 - June/Exercises - Fontana.pdf](<../Exercises/June23 (1)/03 - June/Exercises - Fontana.pdf>).

Although the enclosing directory says “June23”, the printed date on this paper is **28 June 2024**. Pages 2 and 4 contain handwritten working for exercises 1 and 2, respectively.

| Exercise | PDF page(s) | Descriptive name | Concepts used / role in the question | Read first |
| --- | --- | --- | --- | --- |
| 1 | 1–2 | First player to ten wins | Count paths ending in the decisive win; binomial coefficients; stopping-time/negative-binomial-type reasoning (E09); support with draws; P(X≥20) from the first 19 outcomes. Draw-count cases require multinomial-style counting (E01). | M2 pp.3,5,7; M3 p.22; M4 pp.7–8; M9 pp.5–8; Set1 46–48 for multinomial counting |
| 2 | 3–4 | Young versus senior daily cyclists | (1) total probability by age; (2) Bayes given cycling; (3) joint probability of young and cyclist. | M3 pp.2,4,7–14 |

### 3.9 June collection — Mastrantonio exercises

Source: [Exercises/June23 (1)/03 - June/Exercises_-_Mastrantonio.pdf](<../Exercises/June23 (1)/03 - June/Exercises_-_Mastrantonio.pdf>).

Pages 2–3 are blank. This sheet requires statistics topics beyond the probability lecture decks supplied in the three folders.

| Exercise | PDF page(s) | Descriptive name | Concepts used / role in the question | Read first |
| --- | --- | --- | --- | --- |
| 1 | 1 | Estimate a uniform upper endpoint | Likelihood with parameter-dependent support; bias of 2×sample mean and sample mean; range of estimator; MSE via variance plus squared bias (E02/E07). Probability/moment foundations are supplied, estimation definitions are not. | M4 p.10; M5 p.14; M8 pp.6–7,11,13,17,24; additional likelihood/bias/MSE lecture needed |
| 2 | 1 | Intervals for normal mean and variance; sample-size design | Unknown-variance mean interval (Student t); variance interval (chi-square); known-variance mean interval width and minimum n (E03/E08). Source says “credible” but supplies no Bayesian prior. | M8 pp.11,17–18,24 for moment foundations; dedicated sampling-distribution and inference theory not supplied |

### 3.10 June collection — Fontana quiz, both versions inside one PDF

Source: [Quiz - Fontana.pdf](<../Exercises/June23 (1)/03 - June/Quiz - Fontana.pdf>). PDF page 1 is Version A, dated 28 June 2024, with worked answer annotations. PDF page 3 is an additional Version B, dated 21 February 2022. Pages 2 and 4 are blank; neither version is omitted.

| Quiz | PDF page | Descriptive name | Concepts used | Read first |
| --- | --- | --- | --- | --- |
| A 1.1 | 1 | Union from conditional overlap | Recover an intersection from P(B given A), then inclusion–exclusion. | M1 p.13; M3 pp.2,4 |
| A 1.2 | 1 | Conditional law from a joint table | Normalize one row by its marginal; distinguish joint and conditional masses. | M5 pp.5,8,13 |
| A 1.3 | 1 | Standard deviation of a linear combination of uniforms | Uniform variances (E02); squared coefficients; independent variance addition; square root for standard deviation. | M8 pp.17–18,24; Set4 uniform examples |
| A 1.4 | 1 | Normal left-tail probability | Normal standardization and CDF symmetry (E03). | M4 p.11; Annotated Set4 pp.2–3 |
| B 1.1 | 3 | Disjoint outcomes of one die | Mutual exclusion versus independence of positive-probability events. | M1 pp.7–9; M3 p.16 |
| B 1.2 | 3 | Assign nine dogs to nine people | Bijections/permutations, exactly one dog per person. | M2 p.5 |
| B 1.3 | 3 | Absolute difference of iid normal variables | Mean/variance of a difference; normal-sum/difference law and standardization (E03). | M8 pp.11,17,24; normal-family extension E03 |
| B 1.4 | 3 | Exponential correlation converted to covariance | Correlation definition; exponential variance from its mean (E04). | M8 pp.26–28; Set4 exponential examples |

### 3.11 June collection — Mastrantonio quiz

Source: [Exercises/June23 (1)/03 - June/Quiz Mastrantonio.pdf](<../Exercises/June23 (1)/03 - June/Quiz Mastrantonio.pdf>).

| Exercise | PDF page(s) | Descriptive name | Concepts used / role in the question | Read first |
| --- | --- | --- | --- | --- |
| 1 | 1 | Means converge and variances vanish | Convergence in probability from mean-square control/Chebyshev; distinguish convergence modes (E06). | M8 pp.13,19–21; convergence definitions not explicitly supplied |
| 2 | 1 | Rescale a normal variable by three | Mean scales linearly; variance scales by the square; normal assumption not needed for those identities. | M8 pp.11,17 |
| 3 | 1 | Definition of an unbiased estimator | Zero bias means expected estimator equals the parameter (E07); expectation foundation. | M8 pp.3,6,11; bias definition required beyond supplied lectures |
| 4 | 1 | Two-sided normal-test p-value | Standardized sample mean; two tails under the null; p-value definition (E03/E08). | M4 p.11; M8 pp.17,24 for foundations; hypothesis-testing theory not supplied |

### 3.12 tests_en.pdf — mixed revision quiz

Source: [Exercises/tests_en.pdf](<../Exercises/tests_en.pdf>).

Question 8 is incomplete in the PDF itself. Questions 14 and 18 use figures; these were visually checked rather than inferred from text extraction alone.

| Exercise | PDF page(s) | Descriptive name | Concepts used / role in the question | Read first |
| --- | --- | --- | --- | --- |
| 1 | 1 | Expected square of a linear combination | Expand the square; use second moments and covariance with zero means/unit variances. | M8 pp.9–13,25–26 |
| 2 | 1 | Expected end time of maintenance | Uniform means (E02); linearity of expectation for start plus duration. | M8 pp.6,11; Set4 uniform examples |
| 3 | 1 | Condition a two-variable table on Y=2 | Recover missing mass; sum the conditioning marginal; divide the relevant joint mass. | M5 pp.5,8,13 |
| 4 | 1 | Limit of a mean of quality-control indicators | Bernoulli model and sample-mean moments; law of large numbers/convergence in probability (E06). | M9 pp.3,10; M8 pp.11,17,24; LLN theory not supplied |
| 5 | 1–2 | Covariance of overlapping sums | Covariance bilinearity; shared-variable variance; independence removes other terms; uniform variance (E02). | M8 pp.24,26,34–36; Set4 uniform examples |
| 6 | 2 | Normal work duration after 57 elapsed days | Conditional residual-time probability as a CDF difference divided by survival; normal model (E03), not exponential memorylessness. | M3 p.4; M4 p.11; Set4 normal examples |
| 7 | 2 | Symbolic two-by-two joint table | Joint/marginal/conditional laws; distinguish independence conditions from symmetry of cells. | M5 pp.5,8,13–14 |
| 8 | 2 | Incomplete large-sample measurement question | The statement ends after “same distribution,” with no requested quantity or answer choices. Topic cannot be determined more precisely; do not infer missing wording. | Incomplete source; retained in coverage count |
| 9 | 2 | Mean of centered measurements | Linearity and variance of a sample mean; law of large numbers for a centered average (E06). | M8 pp.11,17,24; LLN theory not supplied |
| 10 | 2–3 | Exponential gap after a quiet year | Exponential rate from mean; memorylessness and survival over two additional years (E04). | M3 p.4; M4 p.11; Annotated Set4 p.7 |
| 11 | 3 | Unknown cheap or expensive battery type | Exponential survival by type (E04); total probability with sales proportions. | M3 pp.7–8; M4 p.11; Set4 15 |
| 12 | 3 | Variance of errors in 3000 transmitted bits | Independent Bernoulli errors; binomial variance. | M9 pp.3,5,10 |
| 13 | 3 | CLT for centered battery-lifetime average | √n scaling; asymptotic normal with variance equal to individual variance; CLT (E06). | M8 pp.11,17,24; CLT theory not supplied |
| 14 | 3–4 | Read a discrete CDF plot | Recover masses from jumps; evaluate CDF; compute expectation and standard deviation. Figure is on PDF p.4. | M4 pp.5–9; M8 pp.3,13,18 |
| 15 | 4 | Overload/failure causes of a network interruption | Joint cause/outcome probabilities; union of interruption causes; independence assumption; small-probability approximation only if justified. | M1 p.13; M3 pp.4,7–8,15 |
| 16 | 4–5 | Events and dependence in a joint table | Missing joint mass; marginal/event sums; covariance sign; conditional probability; independence. | M5 pp.5,8,13–14; M8 pp.10,26 |
| 17 | 5 | Average air-conditioner power consumption | iid sample mean; LLN and correct mean/variance scaling; distinguish sum from average (E06). | M8 pp.11,17,24; LLN theory not supplied |
| 18 | 5 | Recognize a distribution from an S-shaped CDF | CDF shape and location/scale; normal versus uniform/exponential/discrete models (E02–E04). | M4 pp.5–6,10–12; Set4 normal examples |
| 19 | 6 | Total calls and complaint calls | Marginal Poisson total; binomial complaints conditional on that total; dependent count pair. Derived hierarchical model. | M5 pp.13–14; M9 pp.5–10,19–21 |
| 20 | 6 | Marginal probability in a two-by-two table | Recover remaining mass; row/column sums; conditional probability and covariance alternatives. | M5 pp.5,8,13; M8 p.26 |
| 21 | 6 | Uncentered sum divided by square root of n | Mean grows like √n; variance stays constant; CLT with its moving mean, not a centered limit (E06). | M8 pp.11,17,24; CLT theory not supplied |

## 4. Where the selected worked solutions are located

These are solution pages for existing questions, not additional exercises. Handwritten page contents were visually inspected because their PDF text layers are largely empty. Printed exercise numbers are occasionally inconsistent, so the matching question text is used below.

### [Exercises/Set1_solutions_selected_exercises.pdf](<../Exercises/Set1_solutions_selected_exercises.pdf>) — 24 pages

| PDF page | Original exercise(s) and concepts |
| --- | --- |
| 1 | Set1 1–2 and 6: product rule; ordered selections without repetition; repeated-object permutations. The colored-block question is printed as (4) here, but matches original Set1 exercise 6. |
| 2 | Set1 3: worker-job permutations; extension to more workers than jobs using ordered selections. |
| 3 | Set1 10–11,14,47: gift assignments; quota committees; constrained password setup; multinomial allocation. |
| 4 | Set1 14 continuation: choose digit/letter subsets, permute, and sum over admissible digit counts. |
| 5 | Set1 24: three-newspaper Venn diagram and exact-region probabilities. |
| 6 | Set1 28: combination ratio for one white/two black balls. |
| 7 | Set1 20: hypergeometric probability for prepared exam questions; all versus at least four. |
| 8 | Set1 32: at least one mathematician by complement of an all-physicist committee. |
| 9 | Set1 35: normalize a nonuniform die; sum elementary probabilities. |
| 10 | Set1 37: probability monotonicity from disjointness and inclusion in a complement. |
| 11 | Set1 27: special-ball inclusion by combinations, draw-position cases, and symmetry. |
| 12 | Set1 34: language union/intersection and complement. |
| 13 | Set1 25: nonconsecutive polygon vertices by symmetry/counting. |
| 14 | Set1 30: shoes with no/at-least-one/exactly-one complete pair; constrained combinations. |
| 15 | Set1 44: nonattacking rooks; ordered/unordered sample spaces and row-column constraints. |
| 16 | Set1 39 and 42(a): safe-code digits; ordered without-replacement sample space. |
| 17 | Set1 42(b,c): marginal color at a position; joint color probabilities for equal/distinct positions. |
| 18 | Set1 41: count occupied subsets containing a designated collection of cells. |
| 19 | Set1 43: grid-path strings; binomial coefficients; factor path counts through an intermediate point. |
| 20 | Set1 49: identical blackboards; weak/positive integer compositions; stars-and-bars. |
| 21 | Set1 50: fish-species count vectors; fixed and lower-bounded trout counts; stars-and-bars. |
| 22 | Set1 13(a,b): linear/circular seating under reversal/rotation equivalence. |
| 23 | Set1 13(c): adjacency probabilities at a bar and round table. |
| 24 | Set1 17: independent colored dice; sum disjoint same-color events. |

### [Exercises/Set2_solutions_selected_exercises.pdf](<../Exercises/Set2_solutions_selected_exercises.pdf>) — 13 pages

| PDF page | Original exercise(s) and concepts |
| --- | --- |
| 1 | Set2 9: independent guessed answers; binomial tail; complement for none/at least one correct. |
| 2 | Set2 27: evolving urn composition; conditional chain rule for BWWB. |
| 3 | Set2 4: total probability and Bayes for fair/two-headed/two-tailed coins. |
| 4 | Set2 16: partition by the first chosen urn; conditional ball-transfer paths. |
| 5 | Set2 24: urn chosen once; conditional versus unconditional independence; posterior predictive calculation; Bayes. |
| 6 | Set2 29: condition on true item quality; products/complements for two tests; numerical false-rejection/acceptance examples. |
| 7 | Set2 5: successive white draws; without-replacement conditional probabilities; third-position symmetry. |
| 8 | Set2 10: key search without replacement; telescoping product of conditional probabilities. |
| 9 | Set2 3: manufacturer partition; total defect probability; Bayes. |
| 10 | Set2 11: key search with versus without replacement; independent trials only after replacement. |
| 11 | Set2 13: sent/received signal table; total error probability; Bayes after a received symbol. |
| 12 | Set2 15: infer an unknown company's defect rate by rearranging Bayes. |
| 13 | Set2 23: defective batteries with/without replacement; combination ratios; complements. |

The 11 pages of [Set3_solutions_selected_exercises.pdf](<../Slides/Set3_solutions_selected_exercises.pdf>) are already indexed in section 2. They cover Set3 **2,4,5,8,9,10,12,13,14,19,22**, in the page order recorded there. The 24-page Set1 solutions cover 27 distinct original questions; the 13-page Set2 solutions cover 13 original questions.

## 5. Find exercises by concept

This reverse lookup is a compact starting point. The individual tables above contain the subpart details and exact references.

| Concept | Main lecture reference | Practice locations |
| --- | --- | --- |
| Events, complements, union/intersection | M1 pp.7–15 | Set1 15–16,24,33–38,40; Set2 6,17–18; Fontana quiz A1.1 and B1.1 |
| Algebras versus σ-algebras | M1 pp.10–11; Algebra supplement pp.1–3 | Eight embedded items on M1 p.11; algebra_not_sigma_algebra.pdf |
| Product rule, permutations, combinations | M2 pp.2–9 | Set1 1–14,18–23,25–32,39,41–44; Set2 14; Fontana quiz B1.2 |
| Birthday/complement counting | M2 pp.10–11 | Set1 26; related distinct-choice tasks Set1 22,39 |
| Total probability and Bayes | M3 pp.7–14 | Set2 3–4,6,8,13,15–16,20–22,24,26,28,30; Set3 9,15,19–20; Set4 5,15,18; Fontana exercise 2 |
| Independence and reliability | M3 pp.15–17,22 | Set2 1,12,17,24,28–29; Set3 11,13; tests 15,19 |
| PMF/CDF, support, normalization | M4 pp.4–13 | Set1 35; Set3 19,22; Set4 16,20–22; 250207 exercise 1; tests 14,18 |
| Joint tables, marginals, conditioning | M5 pp.5–14 | 250901 quiz 3; Fontana quiz A1.2; tests 3,7,16,19–20; embedded battery/family examples |
| Transformations and sums | M6 pp.2–9 | 250207 exercise 1(5–7); 250220 exercise 1(5–6); Set3 2,22; Set4 1,3,12,21 |
| Minima, maxima, order statistics | M7 pp.2–4 | Set1 45; 250207 exercise 2(4); 250220 exercise 1(2); M7 p.4 has the general order-statistic formula |
| Expectation and moments | M8 pp.3–11 | Set3 1,5,7,13,19–20; Set4 3,12,16,20–22; tests 1–2,14 |
| Variance, standard deviation, Chebyshev | M8 pp.12–21,24–25 | Set3 1,5,7,19; Set4 20–22; Fontana quiz A1.3; Mastrantonio quiz 1–2; embedded M8 pp.14–16,21 |
| Covariance/correlation | M8 pp.25–36 | 250220 exercise 1(4); 250901 quiz 1; tests 1,5,16; Fontana quiz B1.4; embedded M8 family/nonlinear-dependence examples |
| MGFs and independent sums | M8 pp.37–38; M9 family pages | 250220 exercise 1(7); Annotated Set4 p.8; M9 p.22 proof exercise |
| Bernoulli/binomial | M9 pp.3–14 | Set2 9,17,23; Set3 1–2,5–14,21; Set4 4,7,10,14,18–19; tests 4,12,19; 250220 exercise 2(4) |
| Geometric waiting | M9 pp.15–18 | Set2 2,11; Set3 3–4,14–16; Set4 11; 250901 quiz 1 |
| Poisson counts | M9 pp.19–22 | Set3 18,20; 250207 exercise 2; 250220 exercise 2; tests 19 |
| Hypergeometric counts | M9 p.23 | Set1 19–20,28; Set2 23; Set3 6,17 |
| Uniform/normal/exponential families: exercise-based coverage | E02–E04; Set4 and annotations | All Set4 questions as applicable; 250220 exercise 1; tests 2,5–6,10–11,18; Fontana quiz A1.3–A1.4,B1.3–B1.4 |
| Large-sample limits and CLT: missing full lecture treatment | E06; M8 moments/Chebyshev as prerequisites | 250207 exercise 1(8); 250901 quiz 4; tests 4,9,13,17,21; Mastrantonio quiz 1 |
| Likelihood, bias, MSE, inference: missing full lecture treatment | E07–E08; M8 moment foundations | Mastrantonio exercises 1–2 and quiz 3–4 |

## 6. Source inventory and completeness check

### Every PDF accounted for

| File | Physical pages | Role / coverage |
| --- | --- | --- |
| [Slides/MMCS1.pdf](<../Slides/MMCS1.pdf>) | 16 | Lecture deck, full page index in section 2 |
| [Slides/MMCS2.pdf](<../Slides/MMCS2.pdf>) | 12 | Lecture deck, full page index in section 2 |
| [Slides/MMCS3.pdf](<../Slides/MMCS3.pdf>) | 23 | Lecture deck, full page index in section 2 |
| [Slides/MMCS4 (1).pdf](<../Slides/MMCS4 (1).pdf>) | 14 | Exact duplicate lecture deck; indexed fully |
| [Slides/MMCS4.pdf](<../Slides/MMCS4.pdf>) | 14 | Lecture deck, full page index in section 2 |
| [Slides/MMCS5.pdf](<../Slides/MMCS5.pdf>) | 15 | Lecture deck, full page index in section 2 |
| [Slides/MMCS6.pdf](<../Slides/MMCS6.pdf>) | 10 | Lecture deck, full page index in section 2 |
| [Slides/MMCS7.pdf](<../Slides/MMCS7.pdf>) | 5 | Lecture deck, full page index in section 2 |
| [Slides/MMCS8.pdf](<../Slides/MMCS8.pdf>) | 39 | Lecture deck, full page index in section 2 |
| [Slides/MMCS9.pdf](<../Slides/MMCS9.pdf>) | 24 | Lecture deck, full page index in section 2 |
| [Slides/Set3_solutions_selected_exercises.pdf](<../Slides/Set3_solutions_selected_exercises.pdf>) | 11 | Selected solutions, indexed in section 2 |
| [Slides/Set4.pdf](<../Slides/Set4.pdf>) | 5 | 22-question exercise sheet, indexed in sections 2 and 3.4 |
| [Slides/algebra_not_sigma_algebra.pdf](<../Slides/algebra_not_sigma_algebra.pdf>) | 3 | Algebra/σ-algebra supplement, indexed in section 2 |
| [Annotated slides/Nota 9 ott 2025.pdf](<../Annotated slides/Nota 9 ott 2025.pdf>) | 1 | Handwritten dice note, indexed in section 2 |
| [Annotated slides/Set1.pdf](<../Annotated slides/Set1.pdf>) | 10 | Annotated exercise set, full page index in section 2 and question mapping in section 3 |
| [Annotated slides/Set2 2.pdf](<../Annotated slides/Set2 2.pdf>) | 6 | Annotated exercise set, full page index in section 2 and question mapping in section 3 |
| [Annotated slides/Set3.pdf](<../Annotated slides/Set3.pdf>) | 8 | Annotated exercise set, full page index in section 2 and question mapping in section 3 |
| [Annotated slides/Set4 2.pdf](<../Annotated slides/Set4 2.pdf>) | 11 | Annotated exercise set, full page index in section 2 and question mapping in section 3 |
| [Exercises/250207_part2.pdf](<../Exercises/250207_part2.pdf>) | 3 | 2 questions on p.1; pp.2–3 blank; section 3.5 |
| [Exercises/250220_part2.pdf](<../Exercises/250220_part2.pdf>) | 3 | 2 questions on p.1; pp.2–3 blank; section 3.6 |
| [Exercises/250901_quiz.pdf](<../Exercises/250901_quiz.pdf>) | 1 | 4 quiz mappings, section 3.7 |
| [Exercises/June23 (1)/03 - June/Exercises - Fontana.pdf](<../Exercises/June23 (1)/03 - June/Exercises - Fontana.pdf>) | 4 | 2 exercises plus working; section 3.8 |
| [Exercises/June23 (1)/03 - June/Exercises_-_Mastrantonio.pdf](<../Exercises/June23 (1)/03 - June/Exercises_-_Mastrantonio.pdf>) | 3 | 2 questions on p.1; pp.2–3 blank; section 3.9 |
| [Exercises/June23 (1)/03 - June/Quiz - Fontana.pdf](<../Exercises/June23 (1)/03 - June/Quiz - Fontana.pdf>) | 4 | 8 quizzes across two versions on pp.1,3; pp.2,4 blank; section 3.10 |
| [Exercises/June23 (1)/03 - June/Quiz Mastrantonio.pdf](<../Exercises/June23 (1)/03 - June/Quiz Mastrantonio.pdf>) | 1 | 4 quiz mappings, section 3.11 |
| [Exercises/June23 (1)/03 - June/Scores - Quizzes and Exercises.pdf](<../Exercises/June23 (1)/03 - June/Scores - Quizzes and Exercises.pdf>) | 1 | Student-result table; no questions; not used as topic evidence |
| [Exercises/Set1.pdf](<../Exercises/Set1.pdf>) | 7 | 50 exercise mappings, section 3.1 |
| [Exercises/Set1_solutions_selected_exercises.pdf](<../Exercises/Set1_solutions_selected_exercises.pdf>) | 24 | Selected solutions, 24-page index in section 4 |
| [Exercises/Set2.pdf](<../Exercises/Set2.pdf>) | 5 | 30 exercise mappings, section 3.2 |
| [Exercises/Set2_solutions_selected_exercises.pdf](<../Exercises/Set2_solutions_selected_exercises.pdf>) | 13 | Selected solutions, 13-page index in section 4 |
| [Exercises/Set3.pdf](<../Exercises/Set3.pdf>) | 5 | 22 exercise mappings, section 3.3 |
| [Exercises/tests_en.pdf](<../Exercises/tests_en.pdf>) | 6 | 21 numbered items; item 8 incomplete; section 3.12 |

### Archive and non-study files

`Exercises/June23 (1).zip` contains the same five study/result PDFs already extracted under `Exercises/June23 (1)/03 - June/`; archive bytes were compared with the extracted PDFs, so it contributes no additional paper. `.DS_Store` and the `__MACOSX/._...` files are metadata, not missing slides or exercises. No source file was renamed, moved, or edited for this document.

### Limits and source issues retained

- **Completeness is for the three supplied folders.** No additional lecture files have been assumed to exist, and the previously organized past-exam collection has not been silently added.
- **The main lectures supplied stop at special discrete distributions.** Set4 and its annotations supply practice/working on continuous named families; statistical inference and limit theorems appear in questions without corresponding full lecture decks.
- **Handwriting is used for topic identification, not certified as correct working.** Some calculations/labels contain slips. The document maps methods and does not validate every supplied solution.
- **The June collection has mixed dates.** Its directory name is not a reliable paper date; the Fontana quiz includes both a June 2024 version and an older February 2022 version.
- **Incomplete or ambiguous questions remain marked.** In particular, tests_en question 8 is truncated, Set2 question 30(b) has a joint-versus-posterior wording/answer mismatch, and the Mastrantonio interval wording is ambiguous.
- **Independence and iid assumptions matter.** Product CDFs for maxima, binomial counts, and standard LLN/CLT methods need the relevant assumptions; where an exam question omits them, the map names the intended method without asserting the assumption was explicitly stated.
