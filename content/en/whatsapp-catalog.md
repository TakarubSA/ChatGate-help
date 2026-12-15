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

With **Salla** as the source, the catalog keeps **only Salla's products**. The catalog page has an **Only your Salla products** card that counts what's in the catalog, how many are from Salla and how many are from elsewhere. If a product isn't from your Salla store, customers can still order it and Salla will reject that order — press **Remove** to take those products out (your Salla products stay). This also happens by itself a few minutes after every sync; right after switching, the card fills in once Meta has loaded your products.

## Turn a cart into a Salla order

When a customer sends a cart from the catalog, a ready Salla flow takes it from there. Add one to your bot from the ready Salla flows in the [Bot Builder](/en/bots/) (adding it again updates your bot's copy in place), then select it as the cart's path under **Settings → When a customer selects from the catalog**.

| Ready flow | What it does |
| --- | --- |
| **Cart → Salla checkout link** | The simplest: one checkout link with the cart's products, with as few questions as Salla allows. Salla's checkout opens with the customer's **name, phone and email already filled in** (Saudi mobile numbers only; with no email a placeholder is used) |
| **Cart → order** | The full order in the chat: it greets the customer with the cart, finds them in Salla **by their number** (or registers them), takes the address, picks the courier, checks a coupon, places the order and sends the payment link or the cash-on-delivery confirmation |
| **Order form (WhatsApp Flow)** | Uses the **Salla order** [WhatsApp Flow](/en/whatsapp-flows/) starter: a form with the products, then name, email, courier and payment. The bot sends it, asks the location and places the order |

How the full order works:

- **Address:** one question — the customer shares a **location pin** or types their **Saudi National Short Address** (like RHMA3184). The city, district, street and postal code are read from it, and the address is **saved on the customer** for next time. Delivery only. To turn a short address into a full one, save a Saudi Post National Address API key in the step.
- **Courier:** the customer picks from the store's live shipping companies, or you set **rules by city** (the first match wins, with a cash-on-delivery fee per rule).
- **Coupon:** a code the customer types is checked in the store (exists, active, in date).
- **Payment:** the customer's answer picks *Card / mada / bank transfer link* or *cash on delivery*. With a link, the order waits for payment and the link is sent in the chat.
- **Products with options** (sizes, colours) are matched to the right variant.

You can also use these Salla steps yourself in the [Bot Builder](/en/bots/):

| Step | What it does |
| --- | --- |
| Find the customer by phone / Register the customer | Looks up the store's customer by WhatsApp number, or creates one (first and last name, number, email) |
| Address from location or short address | Reads the address parts from a shared location or a National Short Address |
| Use the saved address | Puts the customer's saved address back into the order |
| Courier by city | Picks the courier, its name and the COD fee by city rules |
| Shipping companies | Lists the store's shipping companies so the customer can pick one |
| Check a coupon | Checks a coupon code and sets `coupon_code` |
| Cart → checkout link | Makes a guest cart in the store with the cart's products and returns Salla's checkout link in `salla.checkout.url` |
| Cart → the customer's own Salla cart | Sends a link that adds the products to the customer's **own** Salla cart in their browser; what's already there stays |
| Store products (public list) | Lists the store's available products (up to 20) — only the store ID is needed, no connected store |

> [!NOTE]
> To use checkout links with a store that isn't connected, set the **Salla store ID** under **Settings → When a customer selects from the catalog**. It is the number in the store's site address.
