# Month-End GL ↔ AP Reconciliation Checklist (Free)

A standalone checklist for reconciling General Ledger and Accounts Payable — useful whether or
not your GL and AP live in the same system, and whether or not you use any particular tool.
Nothing below requires the paid toolkit in this repo.

## 1. Before you start
- [ ] Confirm the period you're closing and freeze which transactions count ("as of" date for
      both GL and AP exports — a mismatch here causes false discrepancies later).
- [ ] Export GL and AP for the same date range, in the same currency (convert first if they're
      not — mixed-currency reconciliation numbers are meaningless).
- [ ] Confirm you're reconciling one legal entity at a time if you handle more than one —
      don't blend entities into a single file.

## 2. Match the obvious cases first
- [ ] Match by invoice/reference number wherever both sides have one. Do this **before**
      anything fuzzier — exact matches are ground truth, not a guess.
- [ ] For anything with the same reference number but a different amount, flag it as a
      **discrepancy**, not a match. Example: GL shows `INV-4410` at $220.00, AP shows the same
      reference at $225.00 — that's a real $5 gap to explain (rounding? partial payment?
      data-entry error?), not something to average away.

## 3. Handle what's left without guessing
- [ ] For rows with no reference match, try amount + a reasonable date window (a few days
      either side) — but only treat it as a match if it's the *only* plausible candidate on
      both sides. If two different transactions could both plausibly match, that's an
      **ambiguous case for a human**, not something to pick between.
- [ ] If a reference number appears more than once on either side, don't auto-resolve it —
      duplicate references are exactly where automated and manual reconciliation both tend to
      silently get it wrong.
- [ ] Exclude voided/cancelled transactions from matching and from your unexplained-balance
      total entirely — a cancelled $500 bill isn't "unmatched," it's irrelevant.

## 4. Quantify what's left
- [ ] Sum the unexplained balance (GL total − AP total, active transactions only). A real
      month-end close explains *why* that number is what it is — "it's close to zero" without
      explained line items is not a close, it's two numbers that happen to be near each other.
- [ ] For every remaining discrepancy, write down the actual cause, not just "investigating" —
      common real causes: a manual journal entry posted directly to the control account, a
      transaction posted to a different period in GL vs. AP, a foreign-currency revaluation
      applied on one side but not the other, an invoice posted to the wrong control account
      when multiple AP accounts exist, or a partially failed system-to-system interface batch.

## 5. If you're mid-ERP-migration
- [ ] Reconcile the *old* subledger to the *old* GL **before** you extract data for migration —
      if they didn't agree pre-migration, that gap will show up in the new system looking like
      a migration error, when it's actually a pre-existing unreconciled difference.
- [ ] Scope your migration reconciliation explicitly: open AP/AR documents, in-flight payments,
      and any accrual/GRNI entries are the categories most likely to get missed or duplicated.

## 6. Sign-off
- [ ] Every row in your working file should end in one of: matched, explained discrepancy,
      or explained exception — not blank.
- [ ] A second person (even briefly) reviews anything flagged as ambiguous before the period
      closes. This checklist doesn't replace a human review step; it structures what that
      review should actually check.

---

### If you'd rather this ran automatically
The steps in sections 2–4 above are exactly what the
[Cross-System GL↔AP Reconciliation Toolkit](https://kriskh.gumroad.com/l/gl-ap-reconciliation-toolkit?utm_source=github_pages&utm_medium=content&utm_campaign=lead_magnet_checklist)
automates (USD 19, one-time, runs locally) — see `README.md` and `METHODOLOGY.md` in this repo
for exactly how. This checklist is free and stands on its own either way.
