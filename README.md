# Supplier Data Mapping and Validation Pipeline

Turns messy XML or JSON supplier order files into one clean schema using n8n and Gemini, with rule-based checks and human review.

> **Status:** tested with the 3-row XML sample in `data/`. Accuracy and latency benchmark pending. All data is synthetic.

## Problem
Suppliers use different field names, put units inside values, mix currency formats and leave fields blank. Downstream systems need one shape, and bad rows must not get in silently.

## Architecture
```mermaid
flowchart TD
  A[Receive Supplier File] --> B{Route by Format}
  B -- XML --> C[Convert XML and set rows]
  B -- JSON --> D[Set rows]
  B -- Rejected --> R[Rejection reply]
  C --> E[Split into order lines]
  D --> E
  E --> F[Map fields with Gemini]
  F --> G{Validation Gate}
  G -- Pass --> H[Log approved row]
  G -- Fail --> I[Log review row with reason]
  H --> J[Combine and count]
  I --> J
  J --> K{Any rows flagged?}
  K -- Yes --> L[Email review alert] --> M[Summary reply]
  K -- No --> M
```

## Screenshots
![Full n8n workflow canvas](screenshots/01-canvas.png)
![Validation gate conditions](screenshots/02-validation-gate.png)
![Three-row test run](screenshots/03-test-run.png)
![Gmail review alert](screenshots/04-email-alert.png)

## Data schema
| Field | Type | If unknown |
|---|---|---|
| PartNo, Desc, Vendor | string | `"missing"` |
| Qty, UnitCost | number | `null` |
| QtyUnit, Currency, OrderDate | string | `null` |
| Confidence_Score | number, 0 to 1 | required |

## Guardrails
- Declared format must match the content.
- Structured output with required fields and no extra properties.
- A row is approved only if the part number is present, quantity is above 0, unit cost is present, currency is INR, USD or EUR, and confidence is at least 0.8.
- Currencies are labelled, never converted.
- The original row is kept beside each mapped row.

## Test result
Input: `data/sample_input_3rows_xml.json`. Reply: `data/sample_output.json` (3 rows, 2 flagged: one missing part number, one missing unit cost).

## Setup
1. Import `workflows/supplier-pipeline.json` into n8n.
2. Add your Gemini, Google Sheets and Gmail credentials.
3. Create a sheet with these headers: `Status, Review_Reason, PartNo, Desc, Qty, QtyUnit, UnitCost, Currency, Vendor, OrderDate, Confidence_Score, Raw_Row`
4. Select it in both Sheets nodes and set your address in the Gmail node.
5. Click Execute workflow and POST the sample to the test URL.

## Limitations
- The webhook has no authentication. Add it before any real use.
- No retries or duplicate detection, and no approve or reject step.
- One model call per row, so large files will hit rate limits.
