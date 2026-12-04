# Release 3 Question Bank Authority and File Layout

## Authoritative cumulative banks

There are exactly two authoritative cumulative question-bank files in this release:

- `cumulative_master/master_question_bank_en.jsonl` — all English question records.
- `cumulative_master/master_question_bank_fr.jsonl` — all French question records.

Each file is JSON Lines (JSONL): one complete question JSON object per line. Question IDs are unique within each language bank. These are the source-of-truth authoring banks for integrations, imports, analytics, and future releases.

## Batch-scoped extracts

Each `chapters/<batch-id>/batch_question_bank_en.jsonl` and `batch_question_bank_fr.jsonl` file is a non-authoritative extract of the two cumulative banks, filtered by that batch's lesson scope. They are provided for convenient chapter/batch review and packaging only. They must not be merged back into the cumulative banks or treated as separate authorities. The `batch_manifest.json` in each batch folder records the extract scope and points to the canonical cumulative banks.

## Other files are not question-bank authorities

- `learner_export_*.jsonl` contains learner-safe display fields and intentionally excludes answers and explanations.
- `answer_key_*.jsonl` contains scoring and explanation fields, not complete question records.
- `new_questions_*.jsonl` files in correction/supplement folders record additions made by that specific batch.
- CSV ledgers record coverage, alignment, evidence, review, and allocation metadata.

## Lesson assignment for the CH-05 page-27 callout

Eight questions had blank `lesson_id` values. The approved lesson map assigns printed page 27 to `LU-035` (Great Canadian Discoveries and Inventions). Their `lesson_id` is now `LU-035` as a page-ownership mapping. Their `source_block` and review notes continue to identify the museum/national-historic-sites material as a distinct chapter-level callout; the mapping does not claim that the callout is semantically part of the inventions list.

## PNG-free packaging

The 96 source-page PNG renders are intentionally excluded from this distribution archive. Source PDFs, page numbers, source excerpts, inspection registers, and historical batch evidence metadata remain. The top-level `00_checkpoint_manifest.json` has been regenerated to list only files physically present in this ZIP.
