---
title: WhatsApp Flows
description: Build forms that open inside WhatsApp — sign-ups, quotes, surveys and bookings — check them against Meta's rules, publish and send them from a bot.
---

A **WhatsApp Flow** is an interactive form that opens inside the chat: the customer fills it in on one or more screens and the answers come back to you. Use it for bookings, sign-ups, quote requests, contact forms and surveys.

You design it in **WhatsApp Flows** and publish it straight to your WhatsApp number — no need to open Meta's tools.

> [!NOTE]
> You can design without a connection, but **saving to WhatsApp and publishing need a connected WhatsApp number**. See [Connect WhatsApp](/en/connect-whatsapp/).

![The WhatsApp Flows list](/assets/img/en/flows.png)

## Create a flow

1. **WhatsApp Flows → New flow** and choose a starting point: **Blank**, **Contact us**, **Quote request**, **Book an appointment** or **Satisfaction survey** or **Salla order** (products, then name, email, courier and payment — see [WhatsApp catalog](/en/whatsapp-catalog/)). Every starter meets Meta's rules.
2. Give the form a name and a **purpose** (sign up, appointment booking, lead generation, contact us, customer support, survey…).
3. Build the pages in the **Content** tab. Each page has a title, questions and a button. Customers move through the pages in order; the **last page's button sends every answer**.

### Questions you can add

| Element | What the customer sees |
| --- | --- |
| Short answer / Long answer | A text box (text, number, email, phone, password) with optional min and max length |
| Dropdown / Single choice / Multiple choice | A list of options you write (and min/max selections) |
| Date | A date picker |
| Consent | A tick box such as "I agree to the terms" |
| Heading, subheading, text, caption, link | Text that explains the page |

Mark a question **Required**, add helper text, and use **Pre-fill from the customer's data** so the form opens with their name or number already filled in (they can still change it).

The preview next to the editor is an approximation; **Meta preview** opens the flow exactly as WhatsApp shows it.

## Check, save and publish

- A panel lists every issue to fix, and tells you when the flow **meets Meta's rules**.
- **Saving** sends it to WhatsApp, where Meta checks it. If Meta finds problems they are listed so you can fix them.
- **Publish** when it's ready. The flow's status is **Draft** (ChatGate only), **Draft on WhatsApp**, **Published**, **Deprecated**, **Blocked** or **Throttled** by Meta.

> [!WARNING]
> A published flow **can't be edited** (a WhatsApp rule). To change it, press **Duplicate**, edit the copy and publish that. **Deprecate** stops a flow being sent and can't be undone — copies already sent stop working. A published flow must be deprecated before it can be deleted.

## Endpoint & health

The **Endpoint & health** tab runs the same checks as Meta's flow builder, from here: key upload, signing, health of the flow and your WhatsApp account. **Set up everything** completes the steps in one press. Flows built here move between screens on their own, so they work without an endpoint; the endpoint lets WhatsApp fetch data live while the customer fills the form (for example the free times in a booking).

## Test and advanced

- **Test** is a phone that works like WhatsApp: go through the flow as your customer would, typing answers and picking options and dates. Required questions stop the button until they are answered.
- **JSON** shows the flow's code, to copy or download, and to edit by hand if you know the format.
- **Refresh from WhatsApp** brings in flows already on your account. One built outside ChatGate that uses elements the editor doesn't support is **view only**: you can preview it, download it and send it from a bot.

## Send a flow

- In the [Bot Builder](/en/bots/), add the **WhatsApp form (Flow)** node and pick the flow. The answers become attributes you can use in the next steps.
- Or create a [template](/en/templates/) with a **Flow** button.
- [Scheduling](/en/scheduling/) uses a ready-made flow that only shows really free times.
