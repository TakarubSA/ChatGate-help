---
title: AI assistant
description: An assistant that answers customers on WhatsApp from the scenario you approve and your own knowledge — set it up, test it in Shadow mode, go live, and keep control.
---

The **AI assistant** answers your customers on WhatsApp in their own language and dialect. Unlike a bot, you don't draw every step: you describe how your business works, add what it should know, and approve the rules it proposes. It answers **only** from the scenario you published, your knowledge and (when connected) your store.

> [!NOTE]
> The AI assistant is part of some plans, and live replies are paid from a separate **AI wallet**. If **AI assistant** has a lock in the menu, your plan doesn't include it yet.

## Statuses

| Status | What happens |
| --- | --- |
| Draft | Not answering anyone. You are setting it up and testing. |
| Shadow | Writes drafts for your team to read. Customers still get your bot's replies. |
| Live | Answers customers on WhatsApp. |
| Paused | Not answering. Your bot and team handle every message. |
| Stopped automatically | It paused itself after a spike in errors or hand-overs. Check the cause, then resume. |

## Get started in six steps

![The AI assistant overview with its Get started checklist](/assets/img/en/ai-overview.png)

The **Overview** tab shows a checklist that ticks itself off:

1. **The AI model is connected.** Set up by the platform team. If it stays unchecked, contact support.
2. **Describe your business and publish** — see [Scenario](#scenario).
3. **Add what the assistant should know** — see [Knowledge](#knowledge).
4. **Top up the AI wallet** — see [AI wallet](#ai-wallet).
5. **Try it in Shadow mode** — test a few real questions in the **Playground**, then press **Start Shadow mode**.
6. **Go live** when the drafts look right.

## Scenario

![Pick a template, then describe how the assistant should work](/assets/img/en/ai-scenario.png)

Open the **Scenario** tab.

1. Pick a **template** (online store, clinic, airline, restaurant, real estate, education) or start from scratch. A template only fills in a sample you can change completely.
2. Write the playbook in your own words: what you sell, how a customer should be helped step by step, what the assistant may and may not do, and when to call a person. Add **extra instructions** for tone and wording.
3. Press **Turn into a draft**. The assistant reads your text and proposes:
   - **Goals** and **Steps**
   - **Details to collect** from the customer
   - **Ask for confirmation before** sensitive actions
   - **A conversation succeeded when…**
   - **Hand over to a person when…**
   - **Never discuss or promise**
4. **Review the draft.** Approve what is right, edit what isn't, delete what doesn't belong. **Only approved items are used.**
5. Add an optional note and **Publish**. Each publish creates a new version.

> [!TIP]
> Write refunds, complaints, medical or legal questions and anything you can't answer under **Hand over to a person when…** and **Never discuss or promise**.

## Knowledge

![The Knowledge tab with its sources](/assets/img/en/ai-knowledge.png)

The **Knowledge** tab is what the assistant may answer from. Paste text and choose the type:

| Type | Use it for |
| --- | --- |
| FAQ | Questions and answers — separate each pair with a blank line |
| Approved answers | A question with the exact answer you approve |
| Document | A policy, a price list or a product guide |
| Business profile | A short description of what you do, where you are and how you deliver |

If two sources disagree, the one with the **lower priority number** wins. Live store data (10) beats approved answers (20), then FAQ (30), documents (40) and websites (50). You can add an optional **Source link** to a source — a page where customers can read more, such as your policy or product page — and the assistant can add it under an answer that came from that source. Each source shows its status — healthy, out of date, failed or syncing — and can be switched off.

> [!NOTE]
> Website pages, PDF and Word files, Google Sheets and Odoo aren't connected yet.

## Controls

![Channels, working hours and what the assistant can do](/assets/img/en/ai-controls.png)

- **Channels:** where it may answer (WhatsApp).
- **Working hours:** answer at all hours, or choose days and hours in your workspace time zone. Outside them your team and bot handle the chat.
- **What it can do:** switch off anything you don't want it to do alone — hand over to a person, search the catalog, read a product, price a basket, place an order (always after the customer confirms), check an order. The store tools need your Salla store.
- **People and words:** phone numbers it must never answer, and words (such as *stop* or *human*) that stop it for a customer.
- **About your business:** a short description it can rely on.

## AI wallet

Live replies are charged from a prepaid **AI wallet**, separate from your message credits. On **Overview** you see the balance, what's available and the days left at the last week's spending.

- Press **Request top-up** with an amount; the platform team approves it and the balance is added.
- Every charge, reserve, refund and top-up is listed with the balance after it.
- Under **Controls → Billing and wallet** choose the pricing (a fixed price per conversation, or model cost plus a margin), what happens when the wallet is empty (**hand every message to my team**, or keep answering within an overdraft) and a low-balance warning.

## Test in the Playground

![The Playground](/assets/img/en/ai-playground.png)

The **Playground** lets you chat with your draft as a customer. Nothing is sent to anyone, no order is placed and nothing is charged. Select a reply to see **what happened**: the language detected, the knowledge it looked up, tool calls, safety checks and the reply.

## Follow and improve

- **Overview** shows the last 7 days: answered, handed to your team, errors, hand-over rate, average reply time, **why it handed over** and the customers' languages (Modern Standard Arabic, Gulf, Levantine, Egyptian, Maghrebi, Sudanese or Yemeni, Arabizi and others).
- **Activity** lists every message it handled with its steps, sources, cost and time. Mark an answer **Good** or **Bad**.
- **Review queue** holds answers you marked bad or that failed a safety check (for example a price not from the store, a claim without a source, or repeating itself). Choose **Answer was fine**, or **Correct it** — your corrected answer is saved as an **approved answer** so the assistant gives it from now on.
- **Errors** groups the same failure once, with how often it happened.
- **Versions** keeps every publish. **Go back to this version** publishes it again as a new one.

## Free credit, plans and your own key

- Your plan can include **free AI credit** each period. **Overview** shows what is left of it, and it is used before your wallet.
- **Source links** (Controls → *Add the source link to answers*): the assistant adds a link to the knowledge it used, when the source has one.
- **Your own AI key** (Controls): if you have your own subscription with the model provider, add your API key and the assistant answers through it. The provider bills you directly, so nothing is taken from your wallet or free credit. The key is checked when you save it and is never shown again; **Replace key** or **Remove key** to go back to the platform key. If your balance with the provider runs out, the assistant hands the conversation to a person.
- It also finds answers better in **small knowledge bases** than before.

## Take over a chat

In the [Inbox](/en/inbox/), the chat header shows when the AI assistant is answering. Press **Take over from AI** to stop it for that conversation and reply yourself, then **Resume AI** to hand it back.

## Pause and safety

- **Pause** at any time from the top of the page; customers go back to your bot and team.
- The assistant stops itself after a spike in errors or hand-overs.
- The platform team has an emergency stop that pauses it for every workspace.
