# Cross-System GL ↔ AP Reconciliation Toolkit — Documentation

> **This repository is documentation only.** The toolkit itself (`reconcile.py`, the 28-test
> automated suite, SOP, and support) is a paid, one-time download —
> **[get it on Gumroad, USD 19](https://kriskh.gumroad.com/l/gl-ap-reconciliation-toolkit?utm_source=github_repo&utm_medium=readme&utm_campaign=docs_repo)**.
> No source code for the tool is published here.

## Free resources (no purchase required)
- **[CHECKLIST.md](CHECKLIST.md)** — a standalone month-end GL↔AP reconciliation checklist.
  Useful with or without this toolkit.
- **[RECONCILIATION_EXCEPTIONS.md](RECONCILIATION_EXCEPTIONS.md)** — the six most common
  causes of GL/AP mismatches after an ERP migration or in a disconnected-systems setup, and how
  to diagnose them.

## The problem
If your General Ledger and Accounts Payable data live in the **same** accounting system,
reconciliation is mostly solved already — Xero's own bank-feed reconciliation handles that
case well. The gap shows up when they don't: a bookkeeper running several clients on different
platforms, a multi-entity business with centralized AP but separate per-entity ledgers, or a
business mid-migration between ERPs with GL in the new system and AP still trailing in the old
one. In those cases there's no single system to reconcile *within* — you're comparing two
exports that were never designed to talk to each other.

## Who it's for
Bookkeepers and accountants doing that specific cross-system reconciliation — not a general
"replace your accounting software" pitch, and not aimed at teams whose actual problem is
**volume** (thousands of transactions, multiple approval layers, a full finance team) rather
than **fragmentation**. If that's you, a platform like BlackLine or FloQast is the right call,
not this.

## What the toolkit does (conceptually — see `METHODOLOGY.md` for detail)
1. Matches GL and AP rows by an exact reference number first, globally across the whole file —
   never in file order, which matters (see below).
2. Falls back to matching by amount + a configurable date window for anything left over.
3. Refuses to guess: a reference duplicated on either side, or two different references that
   happen to share an amount and date, are reported for manual review rather than silently
   resolved.
4. Recognizes transaction status (posted/cleared/pending vs. void/voided/cancelled/canceled)
   and excludes voided transactions from matching entirely.
5. Uses exact decimal arithmetic throughout — never floating-point for money.

## See it work
`examples/` contains synthetic (fictional) GL and AP CSVs and the report they produce
(`EXAMPLE_WALKTHROUGH.md` explains each row), so you can see the input/output shape before
buying — no real financial data, no download required.

![Terminal run](screenshots/01_terminal_run.png)
![Report output](screenshots/02_reconciliation_report.png)

## Why this exists as a public repo
Two independent reviews found real defects in earlier versions before this shipped — see the
numbered list in `METHODOLOGY.md`. Writing that down publicly, including what was wrong and
why, is the actual trust signal here, more than marketing copy would be.

## Get the toolkit
**[kriskh.gumroad.com/l/gl-ap-reconciliation-toolkit](https://kriskh.gumroad.com/l/gl-ap-reconciliation-toolkit?utm_source=github_repo&utm_medium=readme&utm_campaign=docs_repo)**
— USD 19, one-time, not a subscription. Includes the script, SOP, sample data, the full
automated test suite, and a changelog. 14-day no-questions refund.

## Other things I've made
- **[Spreadsheet Model Risk Linter](https://gum.co/u/ynwzup5n)** — scans .xlsx workbooks for
  hardcoded values inside formula regions, inconsistent formulas, circular references, and
  external links. Same spreadsheet-risk territory as this toolkit, different check.
- **[The CLI Developer's Quick-Reference Pack](https://gum.co/u/syaicwcg)** — a
  7-page PDF covering the git, `gh`, pytest, regex, and shell commands you actually reach for,
  organized by task.
- **[Freelance Client Communication Prompt Pack](https://gum.co/u/wemmmrhv)** — 45
  AI prompts for the client messages freelancers write over and over (proposals, invoicing,
  scope creep, difficult conversations).

## License for *this* repository
This documentation (README, methodology notes, example CSVs) is provided for informational
purposes to accompany the paid product. It is not a license to the toolkit's source code,
which is not included here.
