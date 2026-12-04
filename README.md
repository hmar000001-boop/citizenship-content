# Canadian Citizenship Knowledge Base — Release 3 Final Generation Archive

Release date: 2026-12-04
Source: Release 2.1 dated 2026-12-02
Approved structure: 11 chapters, 72 lesson units (LU-001–LU-072). There is no approved CH-12 or LU-073 in the source lesson map; pages 52–67 are supplementary sections rather than a new chapter.

## Final generation totals

- English questions: 820
- French questions: 797
- Total learner questions: 1,617
- Eligible fact IDs represented: 1,730 / 1,730 (100%)
- Question-generated fact records: 1,724
- Already-represented fact records: 6
- Manual editorial review only: 244
- Other unresolved documented reason codes: 0

The cumulative bank includes all approved chapter batches CH-01 through CH-11, prior pilot items, cumulative answer keys, learner exports and evidence/coverage ledgers.

## Final fact-coverage reconciliation

- Eight previously uncovered CH-05 museum/national-historic-sites callout facts received questions (four EN, four FR).
- Eighty-nine rows marked not-yet-authored were reconciled to exact existing TESTED links and matching question source_fact_ids. These are metadata corrections, not additional learner questions.
- One additional French LU-009 fact about the three groups named in the 2021 guide was visually re-linked to the correct opening sentence on printed page 11, questioned as FR-R3-Q0797, and paired with the existing EN-R3-Q0113. Its learner-facing English item was not changed.
- One French LU-013 caption transcription was corrected to read “États-Unis”; the “abolished in 1863” statement remains held out of scoring because 1863 did not mark nationwide abolition.

Historical sources: The U.S. National Archives explains the Emancipation Proclamation's limited scope and the 13th Amendment's nationwide abolition in 1865. Canada.ca states that the Slavery Abolition Act took effect across the British Empire in 1834.

## Important review limitation

This is the final cumulative **generation archive**. Independent critic review, blind-solve, semantic distractor plausibility/collision review, and human editorial review remain deferred/not performed. Study prompts and practice exams are also not included. Do not interpret this archive as independently human-approved or production-certified.
## Phase 1 technical cleanup — 2026-12-04

The only authoritative cumulative question banks are:
- `cumulative_master/master_question_bank_en.jsonl`
- `cumulative_master/master_question_bank_fr.jsonl`

Each is a one-question-per-line JSONL file. Chapter/batch folders contain `batch_question_bank_en.jsonl` and `batch_question_bank_fr.jsonl` scoped extracts only; they are not authoritative cumulative banks. See `QUESTION_BANK_AUTHORITY.md` for the complete file-layout rules.

All eight previously blank lesson IDs were assigned to LU-035 using the approved page-27 lesson mapping. Their source blocks remain marked as a distinct chapter-level museum/national-historic-sites callout. The 96 source-page PNG images are intentionally excluded; the regenerated top-level manifest lists only files physically present.

