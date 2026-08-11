This work list was generated on 2026-08-07 from the operator test (GeoDMS-Test t010): it compares the operator groups that DocData() reports for GeoDMS 20.8.0 with the operators linked from the `*-functions.md` category pages of this wiki. Regenerate via `batch/make_operator_coverage_targets.py` plus the per-version `t010_operator_coverage.txt` files of a test run.

Notes:
- the `for_each_*` suffix family (1632 registered letter combinations of one metascript construct) is collapsed; document them on the [[for_each]] page only.
- typed suffix variants (`sum_uint32`, `argmax_uint8`, `select_uint16_*`, ...) are best documented as variant lists on their base page rather than as separate pages.

## A. Tested operators with an existing page that is not linked from any category page (0)

Adding the category link is enough to make these count as documented:


## B. Tested operators without a wiki page (0)

These are verified working by the operator test; a page still needs to be written:


## C. Registered operator groups that are neither tested nor documented (0)

Triage: test and document, or mark as internal in the test exclusion list (batch/generic/operator_coverage_exclusions.txt in GeoDMS-Test):

