# InvoiceBridge Community Testing

**Supplier invoices → item purchase bills for MYOB AccountRight on Windows.**

InvoiceBridge is an early-access desktop application from MN8 AI, Bundaberg, Australia. Its workflow prepares item purchases from supplier documents, proposes stock-code matches, flags unfamiliar items for review, and remembers approved mappings. Real production environment testing is still in progress.

This repository is for independent review-mode test fixtures, expected results and technical feedback. It does not contain the proprietary application, customer documents, API credentials, or an installer.

## Who this is for

- Bookkeepers and inventory operators who use MYOB AccountRight on Windows
- Integration developers interested in supplier SKU matching, document extraction and accounting write safety

## Try the application

[Start a 7-day InvoiceBridge early-access trial](https://buy.stripe.com/5kQaEX8yi3OC52U9OF6J201). Card required; A$49/month thereafter unless cancelled. Live environment validation is ongoing. Start in Review mode and use synthetic invoices with an isolated test company file. Confirm the extracted quantities, unit prices, codes and totals before approving anything.

**Do not post test fixtures to a production MYOB file.** If a potential unintended write, duplicate, or wrong amount is detected, stop testing and contact MN8 privately.

## Test the fixtures

1. Open [the synthetic invoice](fixtures/IB-DEMO-001.png) and [reference data](fixtures/IB-DEMO-001.csv).
2. Compare the extracted fields against [the expected results](fixtures/expected-results.md). If your test system has no matching items yet, it is normal for the synthetic supplier codes to be unfamiliar; set up only a separate test environment to test repeat matches.
3. Try other scenarios from [the test matrix](fixtures/test-matrix.csv).
4. Open an issue with build/version, steps, expected and actual results, and **synthetic or fully redacted** examples.

See [testing notes](TESTING.md). Do not share real invoices, company identifiers, API keys, access tokens, or personal data in public issues.

InvoiceBridge is an independent MN8 AI product, not a statement of MYOB certification or endorsement.

Questions: info@mn8-ai.com.au.
