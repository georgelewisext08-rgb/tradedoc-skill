# tradedoc-skill

An installable **agent skill** that lets any AI agent cross-check
international trade documents and audit **UCP600 letter-of-credit
presentations** using the free [TradeDoc](https://tradedoc.georgelewis-ext08.workers.dev) API.

## What it does

- **Trade payment set (default, 39 rules)**: invoice, contract, bill of
  lading, packing list, customs declaration, statement, clearance documents,
  goods receipt, SPPB and payment waybills — amount chains, identifier
  consistency, weights, date logic, stamps/signatures.
- **L/C presentation (`ruleset: lc-presentation`, 19 rules)**: letter of
  credit (MT700) + commercial invoice + B/L + insurance + draft + packing
  list + certificate of origin, checked against UCP600 — invoice over-drawing
  (Art.18b), late shipment (44C), stale presentation (Art.14c), on-board
  notation (Art.20), insurance 110% / dating (Art.28), clean B/L (Art.27),
  quantity tolerance (Art.30b), name consistency (Art.18a).

Every verdict comes from a deterministic rule engine — AI is used only for
field extraction, and low-confidence extractions are escalated to human
review instead of silently trusted. Returns verdict + per-rule findings +
downloadable PDF/Excel audit reports, typically in 1-3 minutes.

## Install

```bash
npx skills add github:georgelewisext08-rgb/tradedoc-skill
```

Or just fetch the skill file directly — it contains the full API walkthrough:

- https://tradedoc.georgelewis-ext08.workers.dev/skill/SKILL.md

## Machine-readable references

- OpenAPI: https://tradedoc.georgelewis-ext08.workers.dev/openapi.json
- llms.txt: https://tradedoc.georgelewis-ext08.workers.dev/llms.txt
- Docs: https://tradedoc.georgelewis-ext08.workers.dev/docs.html

Free to use during the validation phase. No API key required.
