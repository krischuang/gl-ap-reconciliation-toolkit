# Why GL and AP Stop Agreeing After an ERP Migration (and How to Diagnose It)

Targets a specific, recurring problem rather than reconciliation in general: GL and AP agreed
before a migration, and now they don't — or a "disconnected systems" setup (AP in one platform,
GL in another) throws exceptions nobody can explain quickly.

## The six most common real causes
Research and practitioner write-ups on AP-subledger-to-GL mismatches converge on the same short
list, again and again:

1. **A manual journal entry posted directly to the AP control account.** Subledger-driven
   systems assume nothing touches the control account except through AP — one manual JE breaks
   that assumption silently.
2. **A transaction posted to a different period in one system than the other.** Common right
   after a migration cutover, when old-system entries trail in after the new system has already
   started posting for the next period.
3. **Foreign-currency revaluation applied inconsistently** — run in the GL but not reflected
   back to the AP subledger, or vice versa.
4. **An invoice posted to the wrong control account**, when more than one AP control account
   exists (common in multi-entity or multi-currency setups).
5. **An incomplete or partially failed system-to-system interface batch.** This one is sneaky:
   two systems can show the *same total* while holding *different transaction populations* —
   the totals "match" by coincidence while individual items don't.
6. **GRNI/accrual entries hitting the AP control account** instead of a separate accrual
   account they were supposed to use.

## Why "the totals match" doesn't mean you're reconciled
Cause #5 above is worth dwelling on: if a batch interface fails for 3 of 50 transactions, and
those 3 happen to roughly offset in value, your GL and AP *totals* can land within a few dollars
of each other while being reconciled on a completely different set of underlying transactions.
A reconciliation process that only checks the total, not line-by-line matching, will miss this
every time. This is the actual argument for row-level matching over "does the total look right"
— not a preference, a specific, named failure mode it's designed to catch.

## ERP migration-specific diagnostic order
If GL and AP disagree specifically since a migration, check in this order (cheapest checks
first):
1. Did the old subledger agree with the old GL **before** the migration? If not, that
   pre-existing gap is now showing up in the new system, mislabeled as a "migration error."
2. Are open AP documents, in-flight payments, and accrual/GRNI entries all accounted for in the
   migration scope? These three categories are the most commonly missed or duplicated.
3. Is there a period-boundary mismatch — old-system entries posted after cutover, overlapping
   with new-system entries for the same period?
4. Only after 1–3 are ruled out: treat remaining differences as genuine new discrepancies and
   work them individually (see the general checklist: `CHECKLIST.md` in this repo).

## Tooling note
Nothing above requires a specific tool — it's a diagnostic order, not a product pitch. If your
actual blocker is that GL and AP live in different systems that were never designed to compare
against each other (not a migration, just an ongoing structural split), that's the specific,
narrower case the
[Cross-System GL↔AP Reconciliation Toolkit](https://kriskh.gumroad.com/l/gl-ap-reconciliation-toolkit?utm_source=github_pages&utm_medium=content&utm_campaign=search_intent_article)
in this repo was built for — see `METHODOLOGY.md` for exactly how it handles the "totals match,
line items don't" problem described above.
