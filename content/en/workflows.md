---
title: Workflow Space
description: Automations triggered from outside — your website, store or system — that send WhatsApp templates and call other services.
---

A **workflow** is an automation that starts from **outside** a WhatsApp conversation: an order placed in your store, a form on your website, a status change in your system. It can send WhatsApp templates, call APIs, look things up and branch on the data it receives.

Where bots react to what a customer writes, workflows react to what happens in your business.

## Build a workflow

1. **Workflow Space → New workflow.** Give it a name and a category (marketing, sales, support, ERP or custom).
2. Add nodes on the canvas: conditions, HTTP requests, data mapping, WhatsApp templates and more.
3. **Test run** the draft with sample data. A test run has no real external effect, so nothing is sent to customers.
4. **Publish.** Publishing turns on the workflow's **webhook link**. Your website, store or system calls that link with the data to start a run. **Workflow info** in the builder shows the link and the Workflow ID.

## Connect your store (order created)

Most stores and systems only let you paste a URL for events like **order created**. Use the workflow's **webhook link** for that. It needs no key and no header.

1. Publish the workflow, then open **Workflow info** and copy the **Webhook link**.
2. In your store or system, add a webhook for the event you want (for example **order created**) and paste the link.
3. Place a test order. The run shows in the workflow's runs with the data your store sent.
4. Use that data in your nodes as variables, for example `{{customer.mobile}}` as the phone in **Send WhatsApp template**, or `{{order.id}}` in the message.

Good to know:

- The link answers right away and the workflow runs in the background, so your store never waits or times out.
- If your store sends the same order twice within 10 minutes, it runs only once, so the customer isn't messaged twice.
- The workflow must be **published** and **active**, or the link answers `409`.

> [!IMPORTANT]
> Treat the webhook link like a password. Anyone who has it can start this workflow.

## Call it from your own code

If you control the code that calls ChatGate, you can also call the workflow's endpoint with a workspace API key from **Settings → API keys**. For the request format, examples and error codes, see the [Webhooks API reference](/webhooks/).

> [!IMPORTANT]
> Keep your API keys private and use them only from your server. Anyone who has a key can start your workspace's workflows.

## Follow the runs

Every run is logged with the trace of each node: what came in, what each step did and what it sent. Open a run to see exactly where something stopped.

## Import and export

Export one or more workflows to a ChatGate workflow file, and import them into another workspace, the same way as bots.
