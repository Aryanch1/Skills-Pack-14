---
name: Invoice Pdf Extraction Review Planner
description: "Plans extracting invoice PDFs into accounting with a human review screen for amounts, tax, and duplicates. Trigger with /invoice-pdf-extraction-review-planner, or in plain words such as use Invoice Pdf Extraction Review Planner for this. Help trigger: /invoice-pdf-extraction-review-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Invoice Pdf Extraction Review Planner

Author: Aryanmouli Cherupalli

Theme: Small Business WhatsApp and Plan First Automation

Plans extracting invoice PDFs into accounting with a human review screen for amounts, tax, and duplicates.

## How to trigger this skill

**Command style**

- `/invoice-pdf-extraction-review-planner`
- `/invoice-pdf-extraction-review-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Invoice Pdf Extraction Review Planner for this"
- "Plans extracting invoice PDFs into accounting with a human review screen for amounts, tax, and duplicates."
- "Run /invoice-pdf-extraction-review-planner on my details"

**Help style** - hear what this skill does without running it:

- `/invoice-pdf-extraction-review-planner help`
- "What does /invoice-pdf-extraction-review-planner do?"
- "What does this skill do?"
- "Explain the Invoice Pdf Extraction Review Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. invoice volume and formats
2. accounting fields required
3. who reviews exceptions

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Extract vendor, date, amount, tax, and invoice number per PDF.
2. Flag low confidence fields and possible duplicates for review.
3. Show the PDF beside extracted values on one screen.
4. Post to accounting only after review approval, with an audit trail.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
INVOICE PDF EXTRACTION REVIEW PLANNER RESULT
Extracted fields: <...>
Exception flags: <...>
Review screen: <...>
Posting rule: <...>
```

## Honesty rules

- Never auto post an invoice whose total does not match its line items.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agency receives 120 supplier invoice PDFs a month in mixed formats.

Output:

```
INVOICE PDF EXTRACTION REVIEW PLANNER RESULT
Extracted fields: Fields: vendor, invoice number, date, subtotal, tax, total.
Exception flags: Flags: duplicate invoice numbers and totals mismatching line sums.
Review screen: Review screen pairs each PDF page with its extracted row.
Posting rule: Approved batches post with reviewer name and timestamp kept.
```
