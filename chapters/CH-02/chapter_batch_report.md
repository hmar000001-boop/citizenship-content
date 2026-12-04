# CH-02 — Chapter batch report

Status: `DRAFT_REQUIRES_NEXT_REVIEW`

## Source basis

- Input archive SHA-256: `02aed6084732de9bf4d69a097e140ba119ad1233f022ceb15781c9f6770a9e40`
- English source: `SRC-EN-2021-01` (`b4ab29dd766a22f709bbaa02e008c053e1636b8e459b02bd8a186bd546f1057d`)
- French source: `SRC-FR-2021-01` (`e5fe314a8e01c26b5c653ec3d161a540ffb42e300a877e5cc0ae0654acb9769d`)
- English and French printed pages 8–9 were rendered at 250 dpi and inspected. PDF physical pages 8 and 9 both display the same spread; stored provenance pairs were retained, not recomputed.

## Inventory and generation

| Measure | English | French | Total |
|---|---:|---:|---:|
| Verified fact records | 25 | 29 | 54 |
| Eligible facts | 24 | 23 | 47 |
| Manual-review-only facts | 1 | 6 | 7 |
| Questions generated | 24 | 23 | 47 |
| MCQ | 17 | 16 | 33 |
| True/false | 7 | 7 | 14 |

The five existing CH-02 pilot T/F questions per language were retained by ID, integrated into this chapter batch and normalized. Prior question wording is preserved in `revision_history.jsonl`.

## T/F balance

- English: 3 True / 4 False after the cumulative balance revision recorded below.
- French: 3 Vrai / 4 Faux.

## Source-version differences

The French eligibility-eligible equality list explicitly includes polygamy; the English list does not. The paired MCQs are marked `PARTIALLY_EQUIVALENT`, and each version uses only its own PDF evidence.

Two French exact evidence excerpts are incomplete compared with the visible same-page passage: freedom of thought/expression (LU-005-0004) and the heading linking rights/responsibilities (LU-007-0001). Their complete wording was checked on the 250 dpi French rendering and is documented on the question records.

## Validation

Automated checks passed for source hashes, inventory, fact IDs, eligibility, manual exclusions, option structure, answer mapping, explanation presence, page provenance, option evidence records, learner whitelist, learner answer-leak scan, candidate-facing attribution/layout-reference scans and complete fact dispositions.

Semantic critic, blind solve and human language review are deferred/not performed, as instructed. This batch is a draft, not scored-ready.


## Cumulative balance adjustment

`EN-R3-Q0003` was revised to a controlled false year statement (1216; corrected year 1215) to balance the cumulative English true/false bank. The source fact, ID and page provenance are unchanged. The CH-02 English T/F split is now 3 True / 4 False. This revision is recorded as version 2 in `revision_history.jsonl`.
