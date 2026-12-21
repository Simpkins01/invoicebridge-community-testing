<p align="center">
  <img src="invoicebridge-banner.jpg" alt="InvoiceBridge: supplier invoices to MYOB AccountRight on Windows. Early access." width="100%">
</p>

# InvoiceBridge · Community testing & product guide

**From supplier invoices to review-ready MYOB AccountRight item purchase bills.**

<p align="center">
  <strong>MN8 AI</strong> · Windows desktop · Australian stock-based businesses · Early access
</p>

<p align="center">
  <a href="https://mn8-ai.com.au/products/invoicebridge"><strong>Explore the product</strong></a> ·
  <a href="PRODUCT-GUIDE.md"><strong>Product guide & walkthrough</strong></a> ·
  <a href="https://buy.stripe.com/5kQaEX8yi3OC52U9OF6J201"><strong>Start a 7-day trial</strong></a>
</p>

> [!IMPORTANT]
> Real live-environment validation is ongoing. Start in Review mode using synthetic data and an isolated MYOB test company. Never post this repository's fixtures to production.

## Why InvoiceBridge?

A parts supplier sends a PDF. Your team has to enter the supplier, invoice reference, every stock code, quantity, unit price and tax amount into MYOB. A mismatch could create the wrong stock movement. InvoiceBridge is designed to reduce repeated entry while making exceptions visible before posting.

<img src="product-overview.png" alt="Screenshot of InvoiceBridge's product website showing its invoice workflow and example Review queue" width="100%">

*Product website screenshot, with an illustrative Review workspace. The figures shown are examples, not customer results or trial activity.*

## One controlled workflow

```mermaid
flowchart LR
    A["01 • Add<br>PDF / photo / CSV / Excel"] --> B["02 • Read<br>Extract invoice lines locally"]
    B --> C["03 • Match<br>Propose MYOB supplier & stock items"]
    C --> D["04 • Review<br>Check exceptions & totals"]
    D --> E["05 • Prepare<br>Item purchase bill"]
    D -. approved mapping .-> F["Remember mapping"]
    classDef ingest fill:#124559,color:#fff,stroke:#124559
    classDef process fill:#087F8C,color:#fff,stroke:#075A63
    classDef review fill:#E8AD45,color:#102A38,stroke:#BD8123
    classDef output fill:#226C52,color:#fff,stroke:#164A39
    class A ingest
    class B,C process
    class D review
    class E,F output
```

| Capability | What it helps you do |
| --- | --- |
| Document intake | Work with supplier PDFs, images, CSV and Excel files |
| Local extraction | Read supplier details, item codes, quantities, prices and tax |
| Supplier and inventory matching | Propose MYOB stock-code matches instead of retyping every line |
| Review queue | Surface unfamiliar items and inconsistent data for human inspection |
| Approved mappings | Remember reviewed supplier-code matches for later invoices |
| Item purchase bills | Prepare stock-based purchases for MYOB AccountRight |

### Review before anything posts

<p align="center"><img src="review-mode-preview.png" width="480" alt="Illustrative Review mode workspace showing Ready, Review and Posted status cards and an unfamiliar product awaiting approval"></p>

*Illustrative workspace preview from the product site. Example counts do not represent real transactions. Review-mode testing is the recommended first step.*

## Product specification

| | |
| --- | --- |
| Product | InvoiceBridge by MN8 AI |
| Platform | Windows desktop |
| Accounting integration | MYOB AccountRight item purchases |
| Intended users | Workshops, parts counters, wholesalers, inventory-heavy businesses and bookkeepers |
| Trial | 7 days free; payment card required |
| Launch subscription | A$49/month after trial unless cancelled; 50 successful postings included, extra postings billed separately |
| Release status | Early access; production environment validation ongoing |

## Follow the fictional invoice walkthrough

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
