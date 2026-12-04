# E325 — WITHDRAWN BEFORE PUBLICATION

E325 (an independent top-stack normalizer keyed by snapshot `generated_at`) was frozen and run, and its
bundle was sealed as OMEGA-000000288, but it was **not published**: no page, claim, homepage block or
llms/index entry exists.

Reason: a concurrent session shipped the canonical top-stack fix before this run — commit `71be40c11`,
`scripts/cain42_site/normalize_top_stack.py`, keyed by the **highest OMEGA seal number** from the signed
seal index. E325's generated_at key conflicted with that canonical invariant and reordered blocks the
canonical checker treats differently. Publishing it would have claimed a fix that was already shipped and
would have left the surface failing the canonical `--check`.

The specific defect E323 found is fixed by the canonical normalizer: E306 precedes E307. E325's evidence
bundle is retained (evidence is never deleted) but is **not cited**. Use the canonical normalizer.
