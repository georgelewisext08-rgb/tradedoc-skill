---
name: tradedoc-audit
description: Cross-check a set of international trade documents (invoice, bill of lading, packing list, customs declaration, contract, statement, clearance docs, goods receipt, SPPB, payment waybills) for consistency, or audit a letter of credit (documentary credit) presentation against UCP600 (late shipment, stale presentation, invoice over-drawing, insurance 110% coverage, clean B/L). Use when the user mentions trade document verification, invoice cross-check, B/L validation, customs documentation audit, LC/letter-of-credit document check, UCP600 discrepancy check, export/import settlement review, or asks "do these shipping documents match". Returns a pass/fail verdict, per-rule findings, and downloadable PDF/Excel audit reports.
---

# TradeDoc Audit Skill

TradeDoc runs deterministic cross-document consistency audits over a trade
document set. AI is used only for field extraction; every rule verdict comes
from a deterministic rule engine, and low-confidence extractions are flagged
for human review instead of silently trusted.

Two audit scenarios (rulesets):

- **default** (`sweetnight-usd-payment`, 39 rules): trade payment settlement
  set — invoice, contract, B/L, packing list, customs declaration, statement,
  clearance, goods receipt, SPPB, payment waybill.
- **`lc-presentation`** (19 rules, English-native): UCP600 letter of credit
  presentation — LC (MT700) + commercial invoice + B/L + insurance + draft +
  packing list + certificate of origin. Catches the classic discrepancies:
  invoice exceeds credit amount (Art.18b), currency mismatch, late shipment
  (44C), stale/late presentation (Art.14c, 21 days + expiry), missing on-board
  notation (Art.20), insurance under 110% or dated after shipment (Art.28),
  unclean B/L (Art.27), quantity tolerance ±5% (Art.30b), beneficiary/applicant
  name consistency (Art.18a).

Base URL: `https://tradedoc.georgelewis-ext08.workers.dev`
Free to use during the validation phase. No API key required.

## How to run an audit

1. **Upload each document** (raw bytes; pdf/png/jpg/xlsx; max 12 files, 15 MB each).
   Use one `session` id (8-40 chars, `[A-Za-z0-9-]`) for the whole set.

```bash
curl -X POST "$BASE/api/upload?session=<session>&name=INV.pdf&doctype=INV" \
     --data-binary @invoice.pdf
# -> {"path": "web/<session>/INV.pdf"}
```

`doctype` codes: INV invoice, CON contract, BOL bill of lading, PL packing
list, CD customs declaration, ST statement, CLR clearance, SGR goods receipt,
SPPB import release, WB payment waybill, WB-INST installment waybill.
For `lc-presentation`: LC letter of credit (MT700), INS insurance
policy/certificate, BOE draft (bill of exchange), COO certificate of origin
(INV/BOL/PL are shared codes).
Omit `doctype` if filenames already identify the document (English or Chinese).

2. **Start the audit** (add `"ruleset":"lc-presentation"` for an L/C presentation check)

```bash
curl -X POST "$BASE/api/audit" -H "Content-Type: application/json" \
     -d '{"files":["web/<session>/INV.pdf", "..."], "installment": false}'
# LC scenario:
#   -d '{"files":["web/<s>/LC.pdf","web/<s>/INV.pdf","web/<s>/BOL.pdf","web/<s>/INS-1.pdf"], "ruleset":"lc-presentation"}'
# -> {"job_id": 123456}
```

3. **Poll** `GET $BASE/api/audit/{job_id}` every ~6 s (finishes in 1–3 min).
   Done when `state` is `Successful`; read `output`:

```json
{"verdict":"不通过", "total_rules":39, "passed_count":26, "failed_count":8,
 "review_count":8, "na_count":5, "rule_results":[...], "review_items":[...],
 "report_pdf":"...", "report_xlsx":"..."}
```

`verdict`: `通过` = pass, `不通过` = issues found. Since v1.1 the output also
carries `verdict_en` (`Pass` / `Fail` / `Pass (items for human review)`) and
`ruleset` (the ruleset actually used).

4. **Download reports**: `GET $BASE/api/report?path=<report_pdf or report_xlsx>`

## Interpreting results

- `rule_results[]`: every rule with status and detail (documents and fields involved).
- `review_items[]`: items needing human attention (failures, missing fields,
  low-confidence extractions). Treat as "escalate to human", not as failure.
- Checks cover: amount chains (invoice = statement = clearance CIF = receipt),
  container/B/L/invoice/contract number consistency, gross weight, date logic
  and payment terms, stamps and signatures, header consistency, installment
  cumulative caps.

## Machine-readable references

- OpenAPI: https://tradedoc.georgelewis-ext08.workers.dev/openapi.json
- llms.txt: https://tradedoc.georgelewis-ext08.workers.dev/llms.txt
- Human docs: https://tradedoc.georgelewis-ext08.workers.dev/docs.html
