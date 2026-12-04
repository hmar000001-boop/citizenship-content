# Phase 1 Technical Cleanup Report

Date: 2026-12-04
Input: Release 3 PNG-free generation archive

## Completed

1. Repaired eight blank `lesson_id` fields in the cumulative EN/FR banks and all associated metadata records. All eight are assigned to `LU-035` based on the approved lesson map's printed-page-27 ownership. The question `source_block` continues to identify the content as a chapter-level museum/national-historic-sites callout.
2. Normalized bank naming. Exactly two files are named `master_question_bank_*.jsonl`, both under `cumulative_master/` and designated authoritative.
3. Replaced the inconsistent chapter-folder `master_question_bank` snapshots with `batch_question_bank_en.jsonl` and `batch_question_bank_fr.jsonl` extracts in all 20 lesson batches. The CH-06-A and CH-06-B cumulative snapshots were corrected to contain only their own lesson scopes.
4. Updated all chapter/batch `batch_manifest.json` file lists and hashes to reflect the files physically present in each folder. PNG paths removed from the distribution are no longer listed in those manifests.
5. Regenerated `00_checkpoint_manifest.json` using the exact PNG-free archive contents.
6. Added `QUESTION_BANK_AUTHORITY.md`, documenting the two canonical cumulative banks and the non-authoritative batch extracts.

## Validation summary

- English question records: 820
- French question records: 797
- Total question records: 1,617
- Unique question IDs: 1,617
- Missing or invalid lesson IDs: 0
- Canonical cumulative master banks: exactly 2 (one per language)
- Batch scopes: 20
- Batch extract files: 40
- Batch extract records: exactly reconcile to cumulative banks (820 EN, 797 FR)
- Source-page PNG files in the ZIP: 0
- Top-level manifest: freshly regenerated from actual files in this archive

## Important limitation

This phase is technical cleanup only. It does not perform the previously deferred independent critic review, blind-solve, semantic distractor plausibility/collision review, or human editorial review. The archive remains a generation draft, not an editorially approved or production-certified release.
