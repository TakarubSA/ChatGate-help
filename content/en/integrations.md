---
title: Integrations
description: Connect your Salla store, Google Sheets, your own systems through the API and webhooks.
---

**Integrations** connects ChatGate to the tools you already use. What's available depends on your plan.

![The Integrations page](/assets/img/en/integrations.png)

## Salla

Connect your Salla store to:

- follow up on **abandoned carts** on WhatsApp automatically, and see the recovered sales in Analytics;
- send order and shipping updates;
- use store data in bots (the Salla node) and workflows.

To connect, follow the steps on the Salla card. When asked, register the webhook URL shown there in your Salla Partner dashboard with the same secret.

On the Salla page, the store's access key shows by its **last 4 characters**, with its expiry and last renewal. **Renew key** renews a key Salla refuses before it expires. If Salla still refuses, remove the ChatGate app from the Salla store and install it again.

## Google Sheets

Read from and write to a Google Sheet from bots and workflows — for example, save a lead's answers as a new row, or look up an order status.

## API keys

Under **Settings → API keys**, create keys for your own systems to use the ChatGate API. Give each key a clear name, copy it once (it isn't shown again) and revoke keys you no longer use.

## Webhooks

Bots can call your systems with the **Webhook** and **HTTP request** nodes, and workflows give you a webhook link to start them from outside — see the [Webhooks API reference](/webhooks/). Every call in or out is listed under **Logs → API**, with sensitive data masked.


## WhatsApp catalog

Show your products, prices and stock inside WhatsApp, from your Salla store or your own products file or API. See [WhatsApp catalog](/en/whatsapp-catalog/).

## Email

Under **Integrations → Email**, choose how the **Send email** step of your bots and workflows sends mail:

- **From my own address** — emails go through your mail server (SMTP), so customers see your address. Enter the server, port (587 with STARTTLS or 465 with SSL / TLS), username, password, sender address and name. Gmail and Outlook need an app password. Press **Check login**, then **Send test email**.
- **Through ChatGate, replies come to me** — no setup. Emails show your business name and customers' replies reach the address you set.

Turn it on to use it; until you do, emails go out from the ChatGate address. Limits protect your sender reputation (a daily total and a per-recipient hourly cap). **Recent emails** lists what was sent, to whom and whether it was sent, failed or stopped — message contents aren't stored. After a send, the step gives later steps `email_status`, `email_message_id`, `email_recipient`, `email_error` and `email_provider`; use its Error exit to handle a failed send.
