<p align="center">
  <img src="invoicebridge-banner.png" alt="InvoiceBridge: supplier invoices to MYOB AccountRight on Windows. Early access." width="100%">
</p>

# InvoiceBridge · Community testing & product guide

**Turn supplier invoices into MYOB AccountRight purchase bills automatically, with review when you need it.**

<p align="center">
  <strong>MN8 AI</strong> · Windows desktop · Australian stock-based businesses · Early access
</p>

<p align="center">
  <a href="https://mn8-ai.com.au/products/invoicebridge"><strong>Explore the product</strong></a> ·
  <a href="PRODUCT-GUIDE.md"><strong>Product guide</strong></a> ·
  <a href="https://mn8-ai.com.au/products/invoicebridge#interactive-demo"><strong>Try the browser demo</strong></a> ·
  <a href="https://www.youtube.com/watch?v=00fiIvw8WgU"><strong>Watch the Windows walkthrough</strong></a> ·
  <a href="https://buy.stripe.com/5kQaEX8yi3OC52U9OF6J201"><strong>Start a 7-day trial</strong></a>
</p>

> [!IMPORTANT]
> Real live-environment validation is ongoing. Start in Review mode using synthetic data and an isolated MYOB test company. Never post this repository's fixtures to production.

## Why InvoiceBridge?

A parts supplier sends a PDF. Your team has to enter the supplier, invoice reference, every stock code, quantity, unit price and tax amount into MYOB. A mismatch could create the wrong stock movement. InvoiceBridge is designed to take recurring, recognised invoices off your hands while making exceptions visible before posting.

<img src="product-overview.png" alt="Screenshot of InvoiceBridge's product website showing its invoice workflow and example Review queue" width="100%">

*Product website screenshot, with an illustrative Review workspace. The figures shown are examples, not customer results or trial activity.*

## Two modes. One workflow.

| 🟠 Review | 🟢 Automate (Trust mode) |
| --- | --- |
| Every invoice waits for your approval before posting. | Recognised suppliers and exact, validated item matches can post automatically. |
| Inspect the invoice, stock quantities, codes, prices and GST. | Eligible repeat invoices become purchase bills without manual re-entry. |
| Ideal for setup, unfamiliar suppliers, corrections and testing. | Exceptions and uncertain matches return to Review for human approval. |

**The main benefit:** set up and approve repeat supplier mappings, then let eligible invoices flow automatically into MYOB. Start in Review during early access; validate Automate in an isolated test file before considering any live automation.

```mermaid
flowchart TD
    A["Supplier invoice"] --> B["Read locally & match stock codes"]
    B --> C{"Posting mode"}
    C -->|"Review"| D["Inspect & approve manually"]
    C -->|"Automate"| E{"Recognised & all checks pass?"}
    E -->|"Yes"| F["Automatic MYOB purchase bill"]
    E -->|"No / uncertain"| D
    D -->|"Approved in test context"| G["Prepare approved purchase bill"]
    D -. approved mapping .-> H["Remember stock mapping"]
    classDef ingest fill:#124559,color:#fff,stroke:#124559
    classDef match fill:#087F8C,color:#fff,stroke:#075A63
    classDef review fill:#E8AD45,color:#102A38,stroke:#BD8123
    classDef output fill:#226C52,color:#fff,stroke:#164A39
    class A ingest
    class B,C,E match
    class D review
    class F,G,H output
```

<p align="center"><img src="review-mode-preview.png" width="480" alt="Illustrative Review mode workspace showing Ready, Review and Posted status cards and an unfamiliar product awaiting approval"></p>

*Illustrative product workspace preview. Example counts do not represent real transactions.*

| Capability | What it helps you do |
| --- | --- |
| Document intake | Work with supplier PDFs, images, CSV and Excel files |
| Local extraction | Read supplier details, item codes, quantities, prices and tax |
| Supplier and inventory matching | Propose MYOB stock-code matches instead of retyping every line |
| Review queue | Surface unfamiliar items and inconsistent data for human inspection |
| Approved mappings | Remember reviewed supplier-code matches for later invoices |
| Automate / Trust mode | Automatically post eligible repeat invoices that pass checks; route exceptions to Review |

## Choose how to get involved

| 🧾 Use InvoiceBridge | 🧪 Join the community beta |
| --- | --- |
| For businesses that want to save time entering supplier invoices. | For selected testers who want to help improve InvoiceBridge. |
| **7-day free trial** (card required), then A$49/month (GST inclusive) unless cancelled; includes 50 successful postings per month, then A$0.75 (GST inclusive) per additional successful posting. | **90 days free** for invited beta testers in exchange for one constructive feedback report per week. |
| Configure and review safely, then evaluate automation in a test company. | Run controlled Review and Automate test cases, report reproducible bugs and suggest improvements with fictional or redacted data. |
| [Start the normal trial](https://buy.stripe.com/5kQaEX8yi3OC52U9OF6J201) | Limited, invitation-only places. Email [info@mn8-ai.com.au](mailto:info@mn8-ai.com.au) to express interest. |

The beta is separate from the public trial. Participation is confirmed individually; submitting an issue or starting a standard trial does not activate the beta offer. Feedback must be constructive and honest, not positive reviews.

## Product specification

| | |
| --- | --- |
| Product | InvoiceBridge by MN8 AI |
| Platform | Windows desktop |
| Accounting integration | MYOB AccountRight item purchases |
| Intended users | Workshops, parts counters, wholesalers, inventory-heavy businesses and bookkeepers |
| Trial | 7 days free; payment card required |
| Launch subscription | After trial, A$49/month (GST inclusive) unless cancelled; includes 50 successful postings per month, then A$0.75 (GST inclusive) per additional successful posting. |
| Release status | Early access; production environment validation ongoing |

## Follow the fictional invoice walkthrough

The [browser demo](https://mn8-ai.com.au/products/invoicebridge#interactive-demo) simulates the workflow using sample data; it does not post to MYOB. The [Windows walkthrough](https://www.youtube.com/watch?v=00fiIvw8WgU) shows the actual early-access desktop interface with sample data.

<p align="center"><img src="fixtures/IB-DEMO-001.png" width="560" alt="Fictional invoice IB-DEMO-001 showing three lines and total A$36.19"></p>

**Synthetic test example only; not payable.** The expected subtotal is A$32.90, example GST A$3.29, and total A$36.19.

1. Read the [complete product guide and walkthrough](PRODUCT-GUIDE.md).
2. Download the [CSV reference](fixtures/IB-DEMO-001.csv) and compare [expected results](fixtures/expected-results.md).
3. Examine supplier, codes, quantities, unit prices, GST, totals and mappings in Review mode.
4. Explore the [test matrix](fixtures/test-matrix.csv) and [testing notes](TESTING.md).
5. Use Issues to report reproducible feedback with fictional or fully redacted examples. Contact info@mn8-ai.com.au privately for suspected unintended writes.

## What this repository contains

This is a public community evaluation kit, **not the proprietary app or its installer**. It contains documentation, product visuals, synthetic fixtures, expected results, test cases and a structured feedback form. No customer records, application source or API credentials are included.

InvoiceBridge is an independent MN8 AI product. No MYOB certification or endorsement is claimed.

[**Explore InvoiceBridge**](https://mn8-ai.com.au/products/invoicebridge) · [**Start an early-access trial**](https://buy.stripe.com/5kQaEX8yi3OC52U9OF6J201) · [**Open the product guide**](PRODUCT-GUIDE.md)
