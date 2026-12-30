# Matching Methodology

This describes *what* the toolkit does and *why*, at a conceptual level — not the
implementation. The source code is part of the paid download, not this repository.

## Two-phase matching, in order

**Phase 1 — exact reference matching, globally.** The tool looks at every GL row and every AP
row's reference number across the *entire* file before matching anything, and only auto-matches
a reference that appears exactly once on each side. This matters: an earlier, naive design
processed rows one at a time in file order, which meant an early row's "best guess" match could
consume a record that a later row actually needed for an exact match. Scanning globally first
removes that class of bug entirely — the order rows appear in the file can no longer change the
result.

**Phase 2 — amount + date fallback, for whatever's left.** Rows with no reference match (or a
blank reference) are matched by amount and date proximity instead, but only when each candidate
is the *other's only* possible match (mutual uniqueness). If a row has more than one equally
valid candidate, it's reported for manual review rather than guessed.

## What gets flagged instead of auto-resolved
- **Duplicate references** — on either side, even if the other side has zero occurrences of
  that reference at all.
- **Coincidental matches** — two rows with *different*, non-blank reference numbers that happen
  to share an amount and date. This is weaker evidence than an actual reference match, so it's
  reported as a suggestion, not a confirmed match.
- **Ambiguous amount/date candidates** — more than one row on the other side within tolerance.

## Transaction status
A defined vocabulary: `posted`/`cleared`/`pending` are active and included in matching;
`void`/`voided`/`cancelled`/`canceled` are excluded from matching and reported separately.
Anything else is rejected rather than silently treated as active.

## Arithmetic
All amounts are compared as exact decimal values — never floating-point, which is well known to
produce results like `0.1 + 0.2 != 0.3` in binary representation.

## Track record
Two independent review rounds found and fixed real defects before this shipped:
- **Round 1 (5 defects):** order-dependent matching, blank-reference false matches, swapped
  output values between the two sides, floating-point arithmetic, silent duplicate resolution.
- **Round 2 (8 defects):** one-sided duplicate references still reaching fallback matching,
  coincidental-match false confidence, ignored transaction status, NaN/Infinity acceptance, a
  malformed-CSV crash, missing BOM handling, an output-path overwrite risk, and CSV
  formula-injection exposure.

All 28 regression tests from both rounds ship with the paid download, along with the full
changelog — not just asserted here, actually included so a buyer can run them.
