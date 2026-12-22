<p align="center"><img src="invoicebridge-banner.png" width="100%" alt="InvoiceBridge by MN8 AI"></p>

# InvoiceBridge | Product specification & first-run guide

[← Product overview](README.md) · [Community testing notes](TESTING.md) · [Product website](https://mn8-ai.com.au/products/invoicebridge) · [Browser demo](https://mn8-ai.com.au/products/invoicebridge#interactive-demo) · [Windows walkthrough](https://www.youtube.com/watch?v=00fiIvw8WgU)

> [!IMPORTANT]
> InvoiceBridge is in early access; production environment validation is ongoing. Use Review mode, synthetic data and an isolated MYOB test company file for these exercises. Do not post fixtures to production.

## 1. What it does

InvoiceBridge bridges supplier documents and stock-item purchases in MYOB AccountRight. It is designed for purchasing teams and bookkeepers who repeatedly enter stock quantities, prices and codes.

<img src="product-overview.png" width="100%" alt="Product website screenshot showing InvoiceBridge's intended workflow">

*Screenshot of the product website, not a live transaction or actual app session.*

| Specification | Detail |
| --- | --- |
| Vendor | MN8 AI, Bundaberg, Australia |
| Platform | Windows desktop |
| Input | PDF, images/photos, CSV and Excel supplier invoices |
| Integration | MYOB AccountRight, item purchase bills |
| Extraction | Local document extraction of supplier, invoice details, SKU, quantities, price, GST and totals |
| Review | Every invoice waits for approval; inspect proposed matches and item/total exceptions |
| Automate (Trust mode) | Eligible recognised suppliers and exact item matches can post automatically when checks pass; exceptions go to Review |
| Mapping | Remember approved supplier-item matches |
| Commercial offer | 7 days free (card required), then A$49/month (GST inclusive) unless cancelled |
| Included allowance | 50 successful MYOB postings per month, then A$0.75 (GST inclusive) per additional successful posting |
| Status | Early access; live validation ongoing |

Exact controls and capabilities may vary by build. The public repository is the evaluation kit, not the commercial installation package.

## 2. Getting ready

For a quick look before installing, the browser demo is an interactive simulation with sample data. The Windows walkthrough shows the actual desktop interface with sample data. Neither is a live posting test.

1. Obtain the current build from the [official InvoiceBridge product page](https://mn8-ai.com.au/products/invoicebridge) through its early-access flow.
2. Follow the included installation and configuration instructions on a Windows PC.
3. If connecting to MYOB, choose a **separate test company file** and verify that it is selected. If a demo mode is available in your build, begin there. Never enter credentials into this repository.
4. Download [IB-DEMO-001.png](fixtures/IB-DEMO-001.png), the [reference CSV](fixtures/IB-DEMO-001.csv) and the [expected results](fixtures/expected-results.md).

## 3. Step-by-step: prepare a supplier invoice for review

### A · Import one document

Add the fictional sample into the app's invoice intake or watched folder, as described in your build. Allow the app to read the document and prepare a proposed purchase.

<p align="center"><img src="fixtures/IB-DEMO-001.png" width="520" alt="Fictional sample invoice with three stock entries"></p>

*The fixture is fictional and not a tax invoice or payable document.*

### B · Review the queue

Begin in **Review mode**. Check the invoice reference, supplier and line items. An unfamiliar supplier code should require inspection rather than silently becoming an approved match. If processing without an isolated test connection is not supported by your build, stop until one is available.

<p align="center"><img src="review-mode-preview.png" width="480" alt="Illustration of InvoiceBridge review queue showing an unfamiliar item awaiting review"></p>

*Illustrative product workspace preview, not an observed test result or actual customer data.*

### C · Reconcile quantities, prices and tax

Compare every line with the reference:

| Supplier code | Quantity | Unit ex GST | Line ex GST |
| --- | ---: | ---: | ---: |
| DEMO-CLAMP-25 | 4 | A$3.50 | A$14.00 |
| DEMO-SEAL-12 | 2 | A$5.25 | A$10.50 |
| DEMO-SPACER-X | 3 | A$2.80 | A$8.40 |
| **Subtotal** | | | **A$32.90** |
| Example GST (10%) | | | A$3.29 |
| **Total** | | | **A$36.19** |

The expected values describe the sample; they do not guarantee extraction accuracy from every supplier layout. Compare quantities, unit price versus extended total, rounding and tax treatment.

### D · Check inventory mapping

Supplier item codes may differ from MYOB stock item codes. Compare each proposed match to the correct item in the isolated test catalogue. If the mapping is unfamiliar or ambiguous, do not accept a guess. Verify the item, quantity unit, pack size and tax treatment.

Only approve a mapping after confirming it. Repeat with a second synthetic invoice to assess whether the approved mapping is remembered as intended. DEMO-SPACER-X is a fictional example of an unfamiliar code; it may remain unmatched until an appropriate test item exists.

### E · Confirm a prepared bill

Before approval, check:

- Correct test company and supplier; valid invoice reference.
- Every line's stock item, quantity and unit price.
- Subtotal, GST and total match the fictional source.
- No duplicate invoice or unintended stock creation.
- Any new stock item has been explicitly reviewed.

> [!CAUTION]
> Review-mode results are sufficient for most community feedback. If testing actual posting, use only an isolated test file, then reconcile the resulting MYOB purchase bill and inventory changes. Never post these fixtures to production. If there is a suspected unintended write, wrong amount, or duplicate, stop and contact MN8 privately.

## 4. Validate Automate (Trust mode)

Review and Automate have distinct purposes. In Review, the app waits for your approval on every invoice. Automate is designed to post eligible repeat invoices automatically, while routing exceptions back to Review.

In a demo or isolated test company only:

1. Create and review a fictional supplier and stock mapping against the fixture.
2. Verify the proposed bill and expected totals.
3. Switch to Automate for a new fictional invoice with an already-approved mapping and unique invoice reference. Observe whether it posts only when all checks pass.
4. Introduce an unfamiliar stock code or an inconsistent total; confirm the invoice is sent to Review rather than automatically posted.
5. Compare any test purchase bill and resulting stock movements with the reference, checking for incorrect or duplicate transactions.

Do not enable automated posting in a production company during community testing. If an unexpected write occurs, stop immediately and contact MN8 privately.

## 5. Test plan

Use the [test matrix](fixtures/test-matrix.csv) for controlled tests of extraction, unknown items, repeated mappings, pack sizes, totals, duplicate references and interrupted processing. Record the observed behaviour, even when it differs from your expectation.

Report what worked as well as what failed. For a report, include the build/version, steps, expected and actual result, and a fictional or fully redacted example. See [testing notes](TESTING.md) for safety precautions.

Never share real invoices, company-file IDs, customer names, API keys, tokens, passwords or private logs in public Issues. Send sensitive reports to **info@mn8-ai.com.au** privately.

## 6. Users versus beta testers

- **Standard users:** 7-day free trial (payment card required), then A$49/month (GST inclusive) unless cancelled; includes 50 successful postings per month, then A$0.75 (GST inclusive) per additional successful posting. The goal is to reduce manual invoice entry.
- **Invitation-only community beta testers:** limited places with 90 days free in exchange for one constructive weekly feedback report. Testers should assess both modes in a safe test environment, document expected versus observed results and suggest improvements. Express interest via [info@mn8-ai.com.au](mailto:info@mn8-ai.com.au); selection is confirmed separately, not through the public trial. Honest feedback is required, never positive reviews.

## 7. Start evaluating

- [InvoiceBridge product information](https://mn8-ai.com.au/products/invoicebridge)
- [Start a 7-day early-access trial](https://buy.stripe.com/5kQaEX8yi3OC52U9OF6J201)
- After the trial: A$49/month (GST inclusive) unless cancelled; includes 50 successful postings per month, then A$0.75 (GST inclusive) per additional successful posting.

InvoiceBridge is independent of MYOB; no MYOB certification or endorsement is claimed. This guide describes intended behaviour and safe evaluation, not a guarantee that every live posting or document layout has been validated.
