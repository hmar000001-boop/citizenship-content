# CH-04-B — LU-021 to LU-025

**Status:** completed generation draft; independent critic, blind-solve and human editorial review deferred/not performed.

## Batch counts

| Measure | English | French |
|---|---:|---:|
| Verified fact records | 90 | 93 |
| Eligible fact IDs | 87 | 85 |
| Previously represented fact IDs retained | 12 | 12 |
| Newly represented fact IDs | 75 | 73 |
| New questions | 72 | 70 |
| MCQ | 50 | 48 |
| True/False | 22 | 22 |
| T/F keys | 11 true / 11 false | 11 true / 11 false |
| Manual-review-only facts excluded | 3 | 8 |

FR contains 1 list-only fact; it is represented by an MCQ. All caption-only facts are also MCQ-only.

## Bilingual alignment

66 EN/FR question pairs have an explicit equivalent-proposition alignment. 6 English items and 4 French items are marked `NOT_DIRECTLY_PARALLEL`; no forced one-to-one mapping was added where the current eligible fact mapping does not establish a counterpart. These unmatched pairs can be revisited during the later alignment review.

Unpaired English IDs: EN-R3-Q0203, EN-R3-Q0209, EN-R3-Q0210, EN-R3-Q0213, EN-R3-Q0214, EN-R3-Q0265.

Unpaired French IDs: FR-R3-Q0198, FR-R3-Q0199, FR-R3-Q0228, FR-R3-Q0254.

## Multi-fact shared items

The new bank covers 75 English and 73 French fact IDs, while adding 72 and 70 questions. This distinction is intentional: repeated/reconstructed source records for the same proposition are linked to a single item rather than generating duplicate learner questions.

- Dominion date and caption records: three fact IDs linked to one MCQ per language.
- Macdonald first-Prime-Minister text/caption pair: two fact IDs linked to one MCQ per language.

## Cumulative question-bank metrics

| Measure | English | French |
|---|---:|---:|
| Cumulative questions | 274 | 263 |
| MCQ / T-F | 195 / 79 | 186 / 77 |
| MCQ / T-F ratio | 71.17% / 28.83% | 70.72% / 29.28% |
| T/F answer balance | 39 / 40 | 39 / 38 |
| MCQ key positions A/B/C/D | 52/50/47/46 | 48/46/46/46 |

Cumulative represented fact IDs: 278 English and 268 French, for 546 / 1,641 (33.27%).

## Source verification and limitations

The 2021 English and French source PDFs and their SHA-256 hashes were checked against the Release 2.1 manifest. Physical PDF pages 17–19 were rendered at 250 dpi. Page 19 is pixel-identical to page 18 in these PDFs and is recorded as a duplicate scan, not as independent visual evidence. Printed pages 17–19 were inspected for the text and captions used in this batch.

The question records are drafts. Independent critic, blind-solve, semantic collision/plausibility review, and human editorial review were not performed in this generation phase. Study prompts, practice exams and final global allocation remain pending.

## Automated checks

26/26 checks passed. See `batch_validation_report.json` for the machine-readable check details.
