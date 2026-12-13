---
title: WhatsApp catalog
description: Show your products, prices and stock inside WhatsApp — from your Salla store or your own products file or API — and keep them up to date automatically.
---

The **WhatsApp catalog** lets customers browse your products and send a cart inside the chat. ChatGate collects your products and their options (sizes, colours…), builds a catalog link in Meta's format, and keeps prices and stock fresh. You set it up in **Integrations → WhatsApp catalog** — no need to open Commerce Manager or WhatsApp Manager.

> [!NOTE]
> The catalog is part of some plans. Your WhatsApp number must be connected first — see [Connect WhatsApp](/en/connect-whatsapp/).

## 1. Choose the products source

Your catalog holds the products of **one source**:

| Source | What it is |
| --- | --- |
| Salla store | Products, options and stock pulled automatically from your connected [Salla](/en/integrations/) store |
| Products API | A link from your system that returns your products as JSON — a product list or `{ "products": [...] }` (common field names like name, price, image, url, quantity and variants are recognised) |
| Products file (CSV) | A link to a feed in Meta's catalog format, with at least `id`, `title`, `price`, `image_link` and `link`. Rows that share an `item_group_id` become one product with its sizes or colours |

If the link is protected, add the **header name and value** to send with it. Set the **brand**, the **currency** and how often to refresh (every 1–2 hours).

> [!WARNING]
> Changing the source replaces every product in the catalog, and switching it off removes the products ChatGate added. ChatGate asks you to confirm.

## 2. Check the products

The page shows how many products and options were found, with price and stock for each, and when they were last updated and sent to Meta. **Refresh now** fetches them again. If a source is wrong, an error explains what couldn't be read.

## 3. Link it to WhatsApp

Press **Link through Meta** and approve in the small window that opens. ChatGate then:

1. creates the catalog (or uses an existing one — paste its ID in the advanced settings),
2. adds your products link, which Meta reads every hour,
3. connects it to your WhatsApp number, and
4. shows the catalog and the cart.

If your Meta account has more than one number, choose where the catalog appears. Turn the catalog **on** to finish linking.

**On WhatsApp now** shows what Meta has: the connected catalog, its products, whether the catalog is shown, whether the cart is enabled, the data sources and any errors, with links to Commerce Manager. Meta allows **one catalog per WhatsApp account**; choosing another disconnects the current one (it isn't deleted). You can also create a new catalog from here and fill it with your ChatGate products.

## Commerce settings

- **Overview** shows whether commerce is active, the connected catalog, the products Meta has and any rejected by Meta.
- **Products** lists the catalog's products read from Meta (name, retailer ID, price, availability, review status). Edit products in Commerce Manager, then press **Refresh from Meta**.
- **Settings → When a customer selects from the catalog** lets you choose the [bot](/en/bots/) path that starts right away, even mid-conversation: one for **a cart** (confirm the order, ask for the address, send a payment link) and one for **a question about a product** (answer about the product they tapped). Turn **selling in the chat** on for these paths to start. Without a cart path, submitted carts get no answer.


## Salla as the source: only Salla's products

With **Salla** as the source, the catalog keeps **only Salla's products**; anything else in it is removed once Meta has read the source. The catalog page shows a card with the source in use.

## Turn a cart into a Salla order

When a customer sends a cart from the catalog, a ready **Cart → order** flow can take it from there: it greets them with the cart, asks how they'll pay and get it, places the Salla order and sends the payment link (or the cash-on-delivery confirmation). Select it as the cart's path under **Settings → When a customer selects from the catalog**.

- **Delivery address:** the customer shares a **location** — no typing. The flow uses the city from the location when Salla knows it, otherwise it asks; it also accepts a Saudi short address. Delivery only.
- **Shipping:** the customer picks the shipping company from the store's live list.
- **Payment:** the customer's answer picks *Card / mada / bank transfer link* or *cash on delivery*. The order waits for payment when it's a link, and the link is sent in the chat.
- **Products with options** (sizes, colours) are matched to the right variant.

You can also build it yourself in the [Bot Builder](/en/bots/) with the Salla steps **WhatsApp cart → checkout link** (turns the cart into a Salla order and gives you its checkout link) and **Shipping companies**.
