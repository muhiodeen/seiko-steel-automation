# Seiko Steel: Quote-to-Invoice Automation

Eight [n8n](https://n8n.io) workflows that take a customer request from the inbox to a finished quotation, follow it up, read the purchase order, and produce the invoice. A person approves every message before it reaches a customer.

Built for **Seiko Steel Furniture House**, a steel furniture manufacturer in Faisalabad, Pakistan, where invoices and quotations were written by hand or rebuilt manually each time.

**Result:** the time to make a quotation or invoice dropped from 8-10 minutes to 3-4 minutes, and every quotation and invoice is now stored as structured data instead of paper.

Portfolio and demo videos: https://claude.ai/artifact/83zSat5s2dyACbnqknsSZ9

## How it works

```mermaid
flowchart LR
  A[Customer email] --> B[Demand intake]
  B --> C[(Google Sheet: draft quote)]
  C --> D[Owner adds prices, sets Ready]
  D --> E[Quotation workflow]
  E --> F{Owner approves}
  F --> G[Customer receives PDF]
  G --> H[Follow-up on day 7 and day 14]
  H --> I{Owner approves}
  I --> J[Reply in the same email thread]
  C --> K[Weekly summary]
```

When the customer orders, the purchase order feeds the invoice:

```mermaid
flowchart LR
  A[Purchase order PDF by email] --> B[PO intake]
  B --> C[(Google Sheet: PO and its items)]
  C --> D[Owner types quantities to bill, sets Yes]
  D --> E[PO to invoice]
  E --> F[(Draft invoice)]
  F --> G[Owner checks, sets Ready]
  G --> H[Invoice workflow: PDF, approval, email]
  F -. remaining quantity updates .-> C
```

The invoice workflow works the same way as the quotation workflow, from its own sheet. Invoices can also be made without a purchase order.

## The workflows

| File | Starts | What it does |
| --- | --- | --- |
| `workflows/demand-intake.json` | Every 5 minutes | Reads new request emails and writes a draft quote with its items |
| `workflows/quotation-automation.json` | Manually | Turns a `Ready` row into a PDF quotation, asks for approval, emails the customer |
| `workflows/invoice-automation.json` | Manually | Same for invoices |
| `workflows/po-intake.json` | Every 15 minutes | Reads purchase order PDFs from the inbox and lists each PO and its items in the sheet |
| `workflows/po-to-invoice.json` | Every 2 minutes | Turns chosen quantities from a PO into a draft invoice |
| `workflows/quote-follow-up.json` | Daily | Finds unanswered quotes and prepares follow-ups |
| `workflows/follow-up-approval.json` | Called by the follow-up workflow | Asks for approval, checks again for a reply, then sends in the original thread |
| `workflows/weekly-quote-summary.json` | Mondays | Emails open, won, lost and cold quotes with their values |

`workflows/po-sheet-setup.json` is a helper that runs once to add the two PO tabs to the invoice sheet.

### Demand intake

- **Known customer: rules, no AI.** A regular customer sends requests in three layouts (table with headings, table without headings, plain text). JavaScript reads all three.
- **Other customers: AI.** Gemini returns the company, contact and items in a fixed JSON format. In `test` mode only emails with `[TEST]` in the subject are sent to it.
- **Flag, don't guess.** A missing size or quantity stays empty and is flagged. The code also checks that any gauge or thickness in the email appears in the extracted items, because the AI once dropped one while reporting full confidence.
- Each email is processed once, and a failed AI call still creates a flagged row.

### Quotations and invoices

1. Fill in the row and its items and set **Status** to `Ready`, then run the workflow.
2. The data is checked: date, quantities, prices, tax mode, and the email address if there is one. A bad row stops with a clear error message.
3. Totals are calculated and the document is built as HTML. Gotenberg converts it to a PDF, which is saved to Google Drive.
4. With no customer email, it stops there with the PDF saved. Otherwise the owner gets an approval email with a **Send to Customer** button.
5. After approval the PDF is emailed and the row is marked `Sent`.

Status moves `Ready` -> `Pending` -> `Generated` -> `Sent`, so a document is not sent twice.

### Purchase orders to invoices

- **PDFs are read with rules, no AI.** The customer uses two PO layouts, and the code reads both: number, date, revision, addresses, terms, and every item with its quantity, rate and promised date.
- **Part deliveries.** The owner types how many of each item to bill. The sheet shows ordered, already invoiced and remaining for every line, and clearing a draft gives the quantity back.
- **It refuses to over-bill.** A quantity above what remains creates nothing, and the sheet says why.
- **Flag, don't guess.** A PO is flagged if its items do not add up to its total, it is not approved, it has sales tax, or it is a scan with no text. A changed PO is flagged and never overwrites the first one.
- **Late emails are not missed.** The sales mailbox is collected into Gmail with a delay, so the workflow searches the last 14 days and remembers what it has handled, instead of relying on "new since the last check".

### Follow-ups

- First follow-up 7 days after sending, second after 14, marked `Cold` after 30. The days are set in the sheet.
- The message lists the items, sizes and quantities quoted.
- It stops when the customer replies, or when the quote is marked won, lost or skipped.
- It checks for a reply again just before sending, because approval may come days later.

## Tools

n8n (self-hosted on Docker), Google Sheets, Google Drive, Gmail, Gotenberg (HTML to PDF), Gemini API, and JavaScript in n8n Code nodes.

## Setting it up

1. Run n8n and a Gotenberg container on the same Docker network. The workflows call it at `http://gotenberg:3000`.
2. In n8n, import each file with **Import from file**. Import `follow-up-approval.json` before `quote-follow-up.json`, then select it in the **Start Approval** node.
3. Create credentials for Google Sheets, Google Drive and Gmail (OAuth2) and attach them to the nodes. For Gemini, create a Header Auth credential named `x-goog-api-key`. Approval emails can use a separate Gmail account, which keeps them out of the sales inbox.
4. Create the sheets below and select them, and your Drive folder, in the nodes.
5. Replace `you@example.com` with your approval address. In **Normalize Email** and the two reply checks, replace the Seiko addresses with your own so your messages are not read as customer replies.
6. In **Read With Rules**, replace `example-textiles.com` and the company name with your regular customer.
7. For purchase orders: put your sheet ID in the `YOUR_GOOGLE_ID` links and your Items tab number in `ITEMS_TAB_ID`, then run `po-sheet-setup.json` once. Replace `example-textiles.com` with your customer. The PDF rules in **Read PO** fit this customer's layouts, so adapt them to yours.
8. Put your logo, as a base64 data URI, where the code says `PASTE_LOGO_BASE64_HERE`, and edit the company block at the top of the HTML-building Code node.
9. Check the time zone in each workflow's settings, because importing may not set it.
10. Test with your own email address as the customer, then publish the scheduled workflows.

### Sheet columns

| Tab | Columns |
| --- | --- |
| Quotes | Status, Company, Attention, Receiver Email, Date, Quote No, Customer Ref, Revision Of, Validity Days, Delivery Details, Delivery Time, Payment Terms, Tax Mode, Tax %, Standard Terms, Extra Terms, PDF Link, Source, Source Email ID, AI Confidence, Flags, Customer Notes, Sent At, Thread ID, Pipeline Status, Follow-up Count, Follow-up 1 At, Follow-up 2 At, Last Reply At, Skip Follow-up, Quote Total |
| Quote Items | Quote No, Item Name, Size, Configuration, Material, Finishing, Other Details, Qty, Unit, Unit Price |
| Config | Setting, Value |
| Invoices | Status, Company, Receiver Email, Receiver Contact, Date, PO No, Invoice No, DC No, Receiver Name, Invoice Total, PDF Link |
| Items (invoices) | Invoice No, Item, Qty, Unit Price, Total Price, PO No, PO Line |
| POs | PO No, PO Date, Revision, Bill To, Ship To, Buyer, Payment Terms, PO Total, Company on Invoice, Create Invoice, Flags, Last Result |
| PO Items | PO No, Line, Description, Unit, Rate, Promised Date, Ordered, Already Invoiced, Remaining, Invoice Now |

Quote No and Invoice No are formulas filled down the sheet.

Config settings: `FOLLOWUP1_DAYS` 7, `FOLLOWUP2_DAYS` 14, `COLD_DAYS` 30, `MODE` approval, `DAILY_CAP` 10, `AI_MODE` test, `GEMINI_MODEL` gemini-3.5-flash-lite.

## Privacy

This is a cleaned copy. Credentials, Google file IDs, personal email addresses, phone numbers and the logo were removed or replaced, and the regular customer is a made-up name. No customer data is included.

## Limits and next steps

- Intake, follow-up and the weekly summary are new. They were tested with made-up requests and do not have long-term results yet.
- The PO workflows were tested with a real purchase order, and the PDF rules were checked against both layouts. They have no long-term results yet.
- Demand intake reads the email text, not attached PDFs or drawings.
- The schedules run only while the computer hosting n8n is on.
- Next: delivery challans from the same PO data, and payment reminders.

## Author

Muhammad Muhi-U-Din, Faisalabad, Pakistan. [LinkedIn](https://www.linkedin.com/in/muhiodeen/)
