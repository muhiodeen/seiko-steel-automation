# Seiko Steel: Invoice and Quotation Automation

Two [n8n](https://n8n.io) workflows that turn a row in a Google Sheet into a finished PDF invoice or quotation, emailed to the customer after a one-click approval.

Built for **Seiko Steel Furniture House**, a steel furniture manufacturer in Faisalabad, Pakistan, where invoices and quotations were written by hand or rebuilt manually each time.

**Result:** invoice time dropped from 5-8 minutes to 2-3 minutes, and every quotation and invoice is now stored as structured data instead of paper.

Portfolio and demo videos: https://claude.ai/artifact/83zSat5s2dyACbnqknsSZ9

## How it works

```
Google Sheet  ->  n8n  ->  HTML to PDF  ->  Google Drive  ->  approval email  ->  customer email
```

1. Add the customer details and the line items in Google Sheets and set **Status** to `Ready`.
2. Run the workflow in n8n.
3. The workflow reads the ready row and its items, then checks the data: valid email, date format, quantities, prices and tax mode. A bad row stops with a clear error message instead of sending a wrong document.
4. It marks the row `Pending`, calculates subtotal, tax and total, and builds the document as HTML.
5. Gotenberg (a PDF service running in Docker) converts the HTML to a PDF, which is saved to Google Drive.
6. A Gmail "send and wait" step emails the owner a link to the PDF with a **Send to Customer** button.
7. After approval the PDF is emailed to the customer and the row is marked `Sent`.

The `Ready` -> `Pending` -> `Sent` status flow stops the same document from being sent twice.

## What is in this repository

| File | What it does |
| --- | --- |
| `workflows/invoice-automation.json` | Invoice workflow |
| `workflows/quotation-automation.json` | Quotation workflow, with per-quote tax mode (`Added`, `Included`, `None`), validity days, delivery and payment terms |

## Tools

n8n (self-hosted on Docker), Google Sheets, Google Drive, Gmail, Gotenberg (HTML to PDF), JavaScript in n8n Code nodes. No paid AI service is used, so it costs nothing to run beyond hosting.

## Setting it up

1. Run n8n and a Gotenberg container on the same Docker network. The workflows call it at `http://gotenberg:3000`.
2. In n8n, import a workflow with **Import from file**.
3. Create credentials for Google Sheets, Google Drive and Gmail (OAuth2) and attach them to the nodes. Credential IDs in these files are placeholders.
4. Create a Google Sheet for the workflow and select it in the Google Sheets nodes. Google IDs in these files are replaced with `YOUR_GOOGLE_ID`.
5. Put your logo, as a base64 data URI, where the code says `PASTE_LOGO_BASE64_HERE`, and edit the company block at the top of the HTML-building Code node.
6. Add one test row with Status `Ready` and run the workflow manually.

## Privacy

This is a cleaned copy. Credentials, Google file IDs, personal email addresses, phone numbers and the logo were removed or replaced. No customer data is included.

## Limits and next steps

- The workflow starts manually, one document at a time.
- Planned from the order-to-cash process map: quote follow-up reminders, payment reminders and a weekly summary.

## Author

Muhammad Muhi-U-Din, Faisalabad, Pakistan. [LinkedIn](https://www.linkedin.com/in/muhiodeen/)
