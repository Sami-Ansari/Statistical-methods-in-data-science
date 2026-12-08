# Duplicate and overlapping slide files

Compared all **39 PDFs (783 PDF pages)** in the five requested folders. Files were hashed with SHA-256, extracted page text was compared, and selected annotated/revised pages were visually inspected. PDF page counts include title pages and inserted handwritten pages.

## 1. Confirmed identical files

- [Slides/MMCS4.pdf](/home/sami/Study/1st%20Semester/Stats/Slides/MMCS4.pdf)
- [Slides/MMCS4 (1).pdf](/home/sami/Study/1st%20Semester/Stats/Slides/MMCS4%20%281%29.pdf)

These two files have identical SHA-256 hashes and identical contents. Keeping one preserves everything in the other. This is the only byte-for-byte duplicate group among the 39 PDFs.

## 2. Same lecture decks in different versions

These are repeated lecture families, **not identical files**. Numbers below are PDF page counts. Same page counts do not guarantee the same content.

| Lecture | Slides | Bibbona/empty slides | Bibbona/annotated slides | Differences that matter |
|---|---:|---:|---:|---|
| MMCS1 | 16 | 16 | 16 | Same probability-and-axioms lecture; minor wording/layout changes and an annotated counterpart. |
| MMCS2 | 12 | 12 | 12 | Same counting/combinatorics lecture; formatting changes and handwritten explanations in the annotated version. |
| MMCS3 | 23 | 22 | 24 | Same conditional-probability lecture. Slides has a dice example absent from the empty version (PDF p17); the annotated version includes that example and an additional note page (p21). Some wording differs. |
| MMCS4 | 14 | 17 | 19 | Same random-variable lecture. Empty version adds discrete and continuous PDF/CDF plotting examples (pp9,14–15); annotated version adds handwritten pages (pp5–6), with printed examples shifted to pp11,16–17. The two files inside Slides are identical to each other. |
| MMCS5 | 15 | 15 | — | Same random-vector lecture, with minor revisions. No annotated MMCS5 in the requested folders. |
| MMCS6 | 10 | 11 | — | Same transformations lecture; empty version revises p2 and adds a general discrete-transformation explanation on p3. |
| MMCS7 | 5 | 5 | — | Same maxima/minima and order-statistics lecture; minor text/layout revisions. |
| MMCS8 | 39 | 42 | — | Same expectation/variance lecture. Empty version contains a weighted-average example (p3), revised Chebyshev/covariance material (pp21,27), an alternative sum-distribution method (p40), and conditional expectation (p41). |
| MMCS9 | 24 | 25 | — | Same discrete-distribution lecture. Empty version adds a geometric memorylessness slide (p19); some formulas and wording are revised. |
| MMCS11 | — | 38 | 44 | Same quantile/convergence lecture. All 38 printed-page texts match their counterparts in the annotated deck; it adds six handwritten pages (pp15,28,31,35,37–38). |

Here “empty slides” means the unannotated lecture version, not an empty PDF. Annotation pages can have little or no searchable text; they are still content.

## 3. Repeated exercise sheet with annotations

| Plain sheet | Annotated version | Relationship |
|---|---|---|
| [Slides/Set4.pdf](/home/sami/Study/1st%20Semester/Stats/Slides/Set4.pdf) — 5 pages | [Annotated slides/Set4 2.pdf](/home/sami/Study/1st%20Semester/Stats/Annotated%20slides/Set4%202.pdf) — 11 pages | Same Set 4 continuous-random-variable exercise sheet, with handwriting and inserted worked pages. |

The original five sheet pages correspond to annotated PDF pages **1, 4, 6, 9, 11**. This is an annotated counterpart, not an identical PDF.

## 4. Material without a duplicate deck in these five folders

- **Bibbona/empty slides/MMCS10.pdf:** continuous random variables; no MMCS10 counterpart in the other four folders.
- **Mastrantonio/slides:** all five files are separate decks: Distributions.pdf, Sample statistics.pdf, Point Estimate.pdf, hypothesis testing.pdf, monte carlo short.pdf. Some probability/distribution topics overlap with Bibbona, but these are not duplicate lecture files.
- **Annotated slides/Set1.pdf, Set2 2.pdf, Set3.pdf:** distinct annotated exercise sets, without their plain counterparts in the five requested folders.
- **Annotated slides/Nota 9 ott 2025.pdf:** a one-page handwritten dice/sums note.
- **Slides/Set3_solutions_selected_exercises.pdf:** selected solutions, distinct from the annotated Set3 exercise sheet.
- **Slides/algebra_not_sigma_algebra.pdf:** a separate supplementary note.

## 5. What to keep

- The confirmed redundant copy is **Slides/MMCS4 (1).pdf**; its contents are fully preserved by Slides/MMCS4.pdf.
- Keep the annotated decks: their handwritten work is additional material.
- Keep both versions of decks with revised or extra content, especially MMCS3, MMCS4, MMCS6, MMCS8 and MMCS9, unless you first merge their unique pages.
- Keep MMCS10, MMCS11 and all five Mastrantonio decks: the original Slides folder does not contain these full decks.

**No source files were moved, changed, or deleted.** “Additional” is established by content comparison; no chronological ordering is inferred from folder names.

## 6. Complete file inventory

| File | PDF pages | SHA-256 |
|---|---:|---|
| [Slides/MMCS1.pdf](/home/sami/Study/1st%20Semester/Stats/Slides/MMCS1.pdf) | 16 | `40de8f1d509d79fa6468430e5eb8ed3d7c5a4a11be07eef3da0191d75997b16b` |
| [Slides/MMCS2.pdf](/home/sami/Study/1st%20Semester/Stats/Slides/MMCS2.pdf) | 12 | `b24eee56c2a718dffd3c5f7b6e1634140602eb748d4251fcaf39fc5f2eb16d0c` |
| [Slides/MMCS3.pdf](/home/sami/Study/1st%20Semester/Stats/Slides/MMCS3.pdf) | 23 | `48088f554844903bb14d73ac82c54b0863b6c6140bd342dc5b2210eb1858d473` |
| [Slides/MMCS4 (1).pdf](/home/sami/Study/1st%20Semester/Stats/Slides/MMCS4%20%281%29.pdf) | 14 | `ca9d453ea45b606a06533e0788f79783480d6b6e26e67ece6d552301f5b3b1da` |
| [Slides/MMCS4.pdf](/home/sami/Study/1st%20Semester/Stats/Slides/MMCS4.pdf) | 14 | `ca9d453ea45b606a06533e0788f79783480d6b6e26e67ece6d552301f5b3b1da` |
| [Slides/MMCS5.pdf](/home/sami/Study/1st%20Semester/Stats/Slides/MMCS5.pdf) | 15 | `7c9908f0c758e954201689e4ec93d49437ccfb17127a62d9040530206d9933ce` |
| [Slides/MMCS6.pdf](/home/sami/Study/1st%20Semester/Stats/Slides/MMCS6.pdf) | 10 | `3ae21ed6b484a4125edcd714e0c51f8e4ae5bd06655fa0e26d28bb20868f869f` |
| [Slides/MMCS7.pdf](/home/sami/Study/1st%20Semester/Stats/Slides/MMCS7.pdf) | 5 | `7ddbbcdb02f5fe81c3dc035c8c68f4fe17df0419cab29fa79c17e0151aab415c` |
| [Slides/MMCS8.pdf](/home/sami/Study/1st%20Semester/Stats/Slides/MMCS8.pdf) | 39 | `e3c3399724f9204e1ae8d7a7d4bd869246306cc1193e8754f6c6345fdfbc696d` |
| [Slides/MMCS9.pdf](/home/sami/Study/1st%20Semester/Stats/Slides/MMCS9.pdf) | 24 | `181de3c5c3bb46d7abaeb0ab9d3cc95aa135847740ae6e4bacbad085de4ef5d9` |
| [Slides/Set3_solutions_selected_exercises.pdf](/home/sami/Study/1st%20Semester/Stats/Slides/Set3_solutions_selected_exercises.pdf) | 11 | `475cf237b458cf88542a4f7eb124841d4bc618feeeb7800acedbc310fcb35571` |
| [Slides/Set4.pdf](/home/sami/Study/1st%20Semester/Stats/Slides/Set4.pdf) | 5 | `b6932f97b36c9db1bcfea5c297756c0c099200871ef3d16142fe33c4623fdc22` |
| [Slides/algebra_not_sigma_algebra.pdf](/home/sami/Study/1st%20Semester/Stats/Slides/algebra_not_sigma_algebra.pdf) | 3 | `338e1451ad15f8547d6a8ede914d33ee40a2badaddc4406536dac1597765982d` |
| [Bibbona/empty slides/MMCS1.pdf](/home/sami/Study/1st%20Semester/Stats/Bibbona/empty%20slides/MMCS1.pdf) | 16 | `ba0600c6d0f5375d0c2cd181001e4d71f7ef1307c8ed53ac0ef4eabdcc56ea13` |
| [Bibbona/empty slides/MMCS10.pdf](/home/sami/Study/1st%20Semester/Stats/Bibbona/empty%20slides/MMCS10.pdf) | 29 | `636052e984758c6ba2bf7f464aa8a4668ae57fd6b77fff274e60568f40966cbe` |
| [Bibbona/empty slides/MMCS11.pdf](/home/sami/Study/1st%20Semester/Stats/Bibbona/empty%20slides/MMCS11.pdf) | 38 | `34c069cfe487cef9e36e650ec1929d83a0159b33fab8fa936b3eb83b5421b28f` |
| [Bibbona/empty slides/MMCS2.pdf](/home/sami/Study/1st%20Semester/Stats/Bibbona/empty%20slides/MMCS2.pdf) | 12 | `1b59d40b0750148600c5c9b930f0e888aa5427270821f38554528b72df3e7ef6` |
| [Bibbona/empty slides/MMCS3.pdf](/home/sami/Study/1st%20Semester/Stats/Bibbona/empty%20slides/MMCS3.pdf) | 22 | `0abae450e4b26b08884c5a377da8cd91d8b9b3f42ab7ea26d91970ec9f0e134e` |
| [Bibbona/empty slides/MMCS4.pdf](/home/sami/Study/1st%20Semester/Stats/Bibbona/empty%20slides/MMCS4.pdf) | 17 | `2a3bf26858302bb4f573cfcca115836a832b66d45b9778e0d00196119aedaf7c` |
| [Bibbona/empty slides/MMCS5.pdf](/home/sami/Study/1st%20Semester/Stats/Bibbona/empty%20slides/MMCS5.pdf) | 15 | `822b4253ecf1010f985b29e67918895ebe7d2cf5dd5dbc04b998612e3cd96ed8` |
| [Bibbona/empty slides/MMCS6.pdf](/home/sami/Study/1st%20Semester/Stats/Bibbona/empty%20slides/MMCS6.pdf) | 11 | `204adb38cf48b6130b747c19219186f9d139e6ca7b77a32e0847a752cca99c5e` |
| [Bibbona/empty slides/MMCS7.pdf](/home/sami/Study/1st%20Semester/Stats/Bibbona/empty%20slides/MMCS7.pdf) | 5 | `0abbe30b3767a8fbe0616872d51d9f9cf60277beb48e47a1d383123a393b3507` |
| [Bibbona/empty slides/MMCS8.pdf](/home/sami/Study/1st%20Semester/Stats/Bibbona/empty%20slides/MMCS8.pdf) | 42 | `f0d2159bccebd9dcbf525eb0192e3c1521517f1fd1901bbc4c0091f5beb12d1b` |
| [Bibbona/empty slides/MMCS9.pdf](/home/sami/Study/1st%20Semester/Stats/Bibbona/empty%20slides/MMCS9.pdf) | 25 | `f50557ceb3a9750e372d8299a4561a343127cf85a718786413fdcc0308da0d82` |
| [Bibbona/annotated slides/MMCS1.pdf](/home/sami/Study/1st%20Semester/Stats/Bibbona/annotated%20slides/MMCS1.pdf) | 16 | `4f249900762e1a80d90393987d041abb4ec495b3f892edb41413a60379ce91ba` |
| [Bibbona/annotated slides/MMCS11.pdf](/home/sami/Study/1st%20Semester/Stats/Bibbona/annotated%20slides/MMCS11.pdf) | 44 | `41e5cad2a48731e1271c8b55257c160d418ad9425b4045cf7a5ea309e2371b8e` |
| [Bibbona/annotated slides/MMCS2.pdf](/home/sami/Study/1st%20Semester/Stats/Bibbona/annotated%20slides/MMCS2.pdf) | 12 | `be59c0edd211eb3e19ee98e4ec9a5b0a6bdbb23f57ece4c58fe66ad481e896e0` |
| [Bibbona/annotated slides/MMCS3.pdf](/home/sami/Study/1st%20Semester/Stats/Bibbona/annotated%20slides/MMCS3.pdf) | 24 | `2a1597ff675f39266260fbee651fa41b39b57df2d47ae1603729e068283e4c13` |
| [Bibbona/annotated slides/MMCS4.pdf](/home/sami/Study/1st%20Semester/Stats/Bibbona/annotated%20slides/MMCS4.pdf) | 19 | `94c471ffd0eba0b9d2bdf61e9f6e6a4d7db12edbe0eb6209e0b50adf596a9c69` |
| [Annotated slides/Nota 9 ott 2025.pdf](/home/sami/Study/1st%20Semester/Stats/Annotated%20slides/Nota%209%20ott%202025.pdf) | 1 | `4f611bc953361d6f57f078ddd2743e485f1d66b3199b3dfd24ae3eff01ed4bab` |
| [Annotated slides/Set1.pdf](/home/sami/Study/1st%20Semester/Stats/Annotated%20slides/Set1.pdf) | 10 | `68d6159f5c99dc8fb7cfa0b77ce261b99b228b336f7d379c6a7205c4cb1b4f8a` |
| [Annotated slides/Set2 2.pdf](/home/sami/Study/1st%20Semester/Stats/Annotated%20slides/Set2%202.pdf) | 6 | `7971118ff38fbe50a3b4cebc924bc387ef68a99d537d0b20487f8a8f53d845aa` |
| [Annotated slides/Set3.pdf](/home/sami/Study/1st%20Semester/Stats/Annotated%20slides/Set3.pdf) | 8 | `b84bee3c4243508b6b0c24642c0c5fe53e7218bb1501daf891c2af962d9b6985` |
| [Annotated slides/Set4 2.pdf](/home/sami/Study/1st%20Semester/Stats/Annotated%20slides/Set4%202.pdf) | 11 | `6897a88c7e0f96df3537e079e8534710978b8b19e23b2a07c9d949a1be44aeed` |
| [Mastrantonio/slides/Distributions.pdf](/home/sami/Study/1st%20Semester/Stats/Mastrantonio/slides/Distributions.pdf) | 36 | `905ef883a767f3f5e78932b7d4c0109c4aff7902bd808d62446baddc9f0e0679` |
| [Mastrantonio/slides/Point Estimate.pdf](/home/sami/Study/1st%20Semester/Stats/Mastrantonio/slides/Point%20Estimate.pdf) | 53 | `169284f053688640e6571072f4cb938477efc0f8aa1a09f0d60a2fae33caf5b2` |
| [Mastrantonio/slides/Sample statistics.pdf](/home/sami/Study/1st%20Semester/Stats/Mastrantonio/slides/Sample%20statistics.pdf) | 19 | `b54083aabaa630541b6448ec3077890c3ec63bdd5b3ea8faf50f1f8862becaf8` |
| [Mastrantonio/slides/hypothesis testing.pdf](/home/sami/Study/1st%20Semester/Stats/Mastrantonio/slides/hypothesis%20testing.pdf) | 68 | `8f2418cbaea6685a645aeddcf94c99b57f272ec8099730478322c407e353a01a` |
| [Mastrantonio/slides/monte carlo short.pdf](/home/sami/Study/1st%20Semester/Stats/Mastrantonio/slides/monte%20carlo%20short.pdf) | 33 | `68b3203da8a7be64e0ec5ce1f1ab4a2c6d2937a612d3a621f201999260383cd0` |
