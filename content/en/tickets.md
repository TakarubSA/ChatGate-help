---
title: Tickets
description: Handle customer requests as numbered tickets — categories, your own fields and statuses, teams, deadlines, customer follow-up on WhatsApp and reports.
---

**Tickets** turns every complaint, request or case into a numbered ticket with an owner, a status and a deadline, so nothing gets lost and you can see how fast your team answers. Bots and workflows can create tickets for you; your team can also open them by hand. You find it in the menu under **Operations**.

> [!NOTE]
> Ticketing is part of some plans. If **Tickets** has a lock in the menu, your plan doesn't include it yet — press **See plans** to request an upgrade.

![Tickets when the plan doesn't include it](/assets/img/en/tickets-locked.png)

## Switch it on

1. Open **Integrations → Ticketing** and press **Switch on ticketing**. Only the account owner (or someone with the setup permission) can do this.
2. It comes ready with statuses, priorities and a first category. **Nothing is sent to customers** until you switch on a message under **Notifications**.
3. Open **Tickets**. You can switch ticketing off later from the settings — your tickets are kept.

## The Tickets page

The page has three tabs, and a settings button at the top.

| Tab | What it shows |
| --- | --- |
| Overview | The numbers right now: new and open, in progress, waiting for the customer, escalated, past the deadline, unassigned, created today — and a chart of tickets created and resolved per day |
| Tickets | The list: search by number, subject or customer; filters (status, priority, category, assignee, team, time, past deadline); **saved views** you can share with the team; choose columns; **Export CSV** |
| Reports | Key figures for a period compared with the one before, breakdowns by status, category, priority, team member, team and source — and **open tickets by age**, **when tickets arrive** (hour of day) and **satisfaction by agent** |

### Create and work on a ticket

- **New ticket** — a subject, details, category, priority and the customer's name and phone (with the country code, so the customer can ask about it on WhatsApp). Leave the assignee empty to assign automatically.
- Open a ticket to see its **request**, **handling** (status, priority, category, assignee, team), the **customer** and their other tickets, **details**, the **conversation**, **files** and the **history** of every change.
- **Reply to customer** (they see it) or add an **internal note** (your team only). Tick **Also send on WhatsApp** to send the reply in the customer's chat; the ticket shows whether their **24-hour reply window** is open. When it's closed, send an approved template from the inbox — the reply is then saved on the ticket only. Use **Saved replies** to insert a ready answer, **Mention** a teammate with @, or press **Suggest a reply with AI**.
- **Tags** and **followers:** add tags to group tickets (and filter by them), and press **Follow** on a ticket to be told when it changes.
- **Resolving by hand** asks for a **resolution note** — what was done. It's saved on the ticket as an internal note.
- **Copy the customer tracking link** to give the customer a page where they can follow their ticket.
- Use the **actions** you defined (such as *Resolve* or *Escalate*), **merge** duplicate tickets into one, or **delete** a ticket — it leaves the list and reports but its history is kept.
- Select several tickets to **assign**, **change status** or **change priority** at once. Tickets that can't move under your status rules are skipped and listed.

## Set it up

Under **Tickets → settings**:

| Tab | What you set |
| --- | --- |
| General | Name, language for customers, **ticket number format** (for example with `{YYYY}` and `{000000}`), time zone, default status, how a new ticket finds its owner, letting customers check a ticket on WhatsApp, a **rating after resolution**, file rules, working hours and holidays |
| Categories | One per kind of request, each with its own form, default priority and team |
| Fields | The questions a ticket can ask — text, choices, dates, ratings and more. Each category picks which ones it uses |
| Statuses | The steps a ticket goes through and the moves allowed between them. A status's *meaning* decides how reports count it, whatever you name it |
| Actions | One-click steps such as *Resolve*, with the status they move to, a notice to send and a team to hand over to |
| Teams | Groups that receive tickets. Members see only their team's tickets unless they can see everything |
| Deadlines | How long the team has to **reply** and to **solve**, with a warning and an automatic **escalation**. The most specific rule wins: priority + category, then priority, then category |
| Notifications | Which events send a message, to whom and through which channel. **Everything starts switched off**; **Turn on recommended** switches on a sensible set at once. One event alerts everyone who can assign tickets when a ticket arrives with nobody assigned |
| Automation | **Raise the priority on certain words** (a new ticket that mentions, say, *complaint* or *urgent* starts at the priority you pick, never lower) and **Close unanswered tickets** (tickets waiting for the customer are closed after N days; empty means never) |
| Saved replies | Short answers agents insert into a reply with one click |

## Use tickets in bots and workflows

In the [Bot Builder](/en/bots/) and the workflow builder, add the ticket steps. There are six, in the step list under the ticket group:

- **Create** a ticket — subject, description, category, priority, team, assignee, the customer's details and your custom fields. The ticket number and status are saved for the next steps.
- **Get** a ticket — find one by its number (or internal ID), to tell the customer where it stands. If none matches, the flow follows the *Not found* path.
- **Update** a ticket — change its fields, or leave a value as it is.
- **Search** tickets — up to 10 tickets, for example only this customer's.
- **Comment** — add a public comment (the customer and the team) or an internal one (the team only).
- **Change status** — move a ticket to a new status.

The steps give you variables such as the ticket number, status, priority, category, due date and the last update shown to the customer.

> [!WARNING]
> If ticketing isn't switched on, these steps fail until it is.

## Customers and tickets

Tickets that a bot creates are tied to the customer's inbox conversation, and the **Tickets** item in the menu shows a badge for unassigned and open tickets. A customer can ask for a ticket number on WhatsApp and see its status — but only for tickets opened from **their own number**. In the [Inbox](/en/inbox/), the contact's details show their tickets (matched by phone), and they refresh live when a ticket changes.
