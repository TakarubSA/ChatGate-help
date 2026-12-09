---
title: PDF documents
description: Design invoices, receipts, quotations and certificates once, then let bots and workflows fill them in and send them on WhatsApp.
---

**PDF templates** turn your data into a document — an invoice, a receipt, a quotation, a certificate — made on the fly and sent to the customer on WhatsApp. You find them in **Templates → PDF**.

## Create a template

1. **Templates → PDF → New template** and choose a design: **invoice**, **receipt**, **quotation** or **certificate**. Every design is fully editable. You can also **Import design** — an HTML page from a designer, Canva or Figma, or a ChatGate PDF template file (`.json`).
2. Work in the designer:

| Tab | What it's for |
| --- | --- |
| Design | The page's HTML |
| Style | Colours, fonts and layout (CSS) |
| Sample data | Example values for the preview and test PDF (a JSON object) |
| Variables & helpers | The variables the design uses, and ready-made building blocks |

3. Set the **page size**, **portrait or landscape**, the **margins** and the **file name**.
4. The preview updates live. **Test PDF** makes the real file on the server. **Save** when you're done.

## Variables and building blocks

Put a variable in double braces, like `{{customer.name}}`. In a bot or workflow it is filled from the variable of the same name. Lists such as `order.items` repeat with `{{#each}}`.

**Building blocks** (press **Insert**) cover the common needs: a variable, repeated rows for line items, *show if…*, money, the total of a list, VAT (15%), a date, a QR code, a **ZATCA e-invoice QR**, an image or logo, a page break and a fallback value.

## Send the PDF

- **In a bot:** add the **Generate PDF** step, choose the template, and (optionally) a file name that can use variables, like `invoice-{{order.id}}`. Turn on **Send the PDF to the customer now** to send it as a WhatsApp document with an optional caption. The link is also saved under the name you choose (use `{{url}}` and `{{name}}` in later steps).
- **In a workflow:** make the PDF, then send it with a [template](/en/templates/) that has a **document header**, using `{{url}}`.

> [!WARNING]
> Deleting a PDF template stops every bot and workflow step that uses it from making the PDF.

Use **Duplicate** to start a variation, and **Export** to back up a design or reuse it in another workspace.
