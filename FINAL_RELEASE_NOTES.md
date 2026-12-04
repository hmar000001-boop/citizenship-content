# Release 3 final generation notes

- 11 approved chapters; 72 lesson units; no approved CH-12.
- 820 EN + 797 FR questions (1,617 total).
- 1,730/1,730 eligible fact IDs represented (100%).
- Eight CH-05 museum callout gaps received new questions.
- Eighty-nine inherited coverage rows were reconciled to exact matching existing TESTED links and question source_fact_ids; these required no new questions.
- One additional French LU-009 source-block mismatch was visually corrected; FR-R3-Q0797 added and paired with existing EN-R3-Q0113.
- One French LU-013 caption was visually re-transcribed: “États-Unis” is the correct transcription. Its historical claim that slavery was not abolished until 1863 remains held for editorial correction. The Emancipation Proclamation did not abolish slavery nationwide; the 13th Amendment did so in 1865.
- The British Empire's Slavery Abolition Act took effect in 1834, as noted by Canada.ca.
- Critic, blind-solve, semantic collision/plausibility and human editorial review remain pending. Study prompts and practice exams are not included.

## Phase 1 technical cleanup

- Repaired 8 blank lesson IDs: all 8 CH-05 page-27 callout questions are now mapped to LU-035 according to the approved lesson page map; callout identity remains explicit in source metadata.
- Normalized bank filenames: the only authoritative cumulative banks are the EN/FR JSONL files under `cumulative_master/`.
- Replaced chapter/batch `master_question_bank` copies with lesson-scoped `batch_question_bank` extracts across 20 batches (40 files total).
- Regenerated every batch manifest and the PNG-free top-level archive manifest.
- Added `QUESTION_BANK_AUTHORITY.md` and `TECHNICAL_CLEANUP_PHASE1_REPORT.md`.

