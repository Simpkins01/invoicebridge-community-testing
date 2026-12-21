# Testing safely

Use a test company file separate from production, or review-only mode without posting. Do not create an actual MYOB transaction while testing these fictional documents.

Record:
- InvoiceBridge version, Windows version, AccountRight version and environment (review-only or isolated test file).
- Result for each line: supplier item code, selected MYOB item if known, qty, price and amount.
- Any flagged ambiguity. A flag is preferable to a guessed mapping.
- Whether the displayed subtotal, tax and total agree with the fixture.
- What happens when correcting and reusing a mapping. Do not assume any behavior until observed.

## Release checks (proposed)
- Confirm isolated end-to-end item purchase posting and reconcile it against its source.
- Validate duplicate, changed pack size and failure handling in a test file only.
- Confirm that uncertain or unmapped lines do not silently post.
- Document known limitations, setup and recovery before encouraging wider live use.

## Feedback

Useful reports contain expected vs observed values and clear reproduction steps. If a bug risks data corruption, unintended posting or exposes information, stop and report privately to info@mn8-ai.com.au; never put sensitive screenshots, logs, records or credentials in a public issue. No particular result, endorsement or positive review is requested.
