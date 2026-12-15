---
title: Scheduling
description: Take appointments on WhatsApp — set up branches, services and staff, publish the booking form, run a waitlist, send reminders and follow bookings, no-shows and revenue.
---

**Scheduling** (called **Bookings** before) lets customers book, confirm, move and cancel appointments on WhatsApp, and gives your team one place to manage them. It suits clinics, barbershops, salons and any business with appointments. You find it in the menu under **Operations**.

> [!NOTE]
> Scheduling is part of some plans. A lock next to **Scheduling** in the menu means your plan doesn't include it yet. Old links to `/bookings` still open Scheduling.

The page has three tabs: **Calendar**, **Insights** and **Settings**. A short guided tour starts the first time you open it.

![The Scheduling calendar with one column per barber](/assets/img/en/scheduling-calendar.png)

## Set up (once)

New workspaces start at **Settings**. A switch at the top, **Accept appointments**, turns booking on or off — while it's off the form takes no bookings and no reminders go out. At the top, **Launch readiness** counts the 8 things needed to go live (for example *5 of 8*): business type, services, team and working hours, WhatsApp number connected, messages and reminders, **service prices**, branch address and map link, and the WhatsApp form published. Press **Fix** next to an item, or **Complete the next item**, to jump to it. Appointments can't be switched on until the list is complete. A **Setup health** panel (see [below](#setup-health)) lists problems in what you've already set. A stepper on the side gives one page per step:

![Scheduling settings with the step list on the side](/assets/img/en/scheduling-settings.png)

1. **Business and identity.** Fill the **shop profile** that appears in the WhatsApp form: logo, the name shown to customers, a short *About* (up to 160 characters), phone, Instagram and website. Choose the **business type** — Clinic, Barbershop, Salon or Other. The words in the form, messages and screens follow it (Clinic: *doctor*, Barbershop: *barber*…) and you can change any word, per language. Set the **language of customer messages** and turn on **Alert the team** for a live alert whenever a customer books, confirms, cancels or moves (it also tells the team when a customer raises a ticket). Press **Add examples** to start from ready samples for your type.
2. **Branches (locations).** Each with its address and map link; both go out in confirmations and reminders.
3. **Team and services.** Add **services** first: name, description, **duration** (it sets the appointment length), **price** (required) and currency, plus an optional photo shown in the form. Then add your **team**: where each person works, which services they offer and their weekly hours (add several shifts a day). Open a person to fill their **profile**: phone, level (junior, senior, master), years of experience, languages, a short bio and a photo. Two switches control customers' view: **Accepts new customers** (off: only returning customers can pick them) and **Visible to customers** (off: only the team can book them). Under **Services and prices** you can set a time and price for that person on a service; the time you set blocks that person's calendar. A **Who offers what** table shows every team member against every service, with their own price and time. Record an **absence or break** for one person without touching their weekly hours. Set **Appointments at the same time** when staff share rooms or chairs.
4. **Rules and time off.** The **time step** (30 minutes offers 09:00, 09:30, 10:00…), how far ahead customers may book, the earliest booking from now, and a gap after each appointment. A time is offered only when the staff member is free for the whole service. A **slot preview** shows what customers will see. Add **days off and holidays** for everyone or one person — appointments already booked in that time are flagged so you can move or cancel them.
5. **WhatsApp form.**
   - **The booking form** — a form inside WhatsApp (four screens, with a calendar for the day). It where the customer picks the branch, service, staff member, day and time; only really free times are shown. Create the **Arabic** or **English** form, finish the connection checklist (it has a timeout and a **Retry** button), then **publish**. Changing the words, steps or questions shows **Make a new version**; publish the new version so customers see the changes. Your logo, shop details and service and team photos are part of the form.
   - Customise the form: let customers choose the staff member or not, show price and duration, ask for notes, and add up to 5 **questions of your own** (national ID, insurance company, first visit…).
   - **What customers can do in the chat:** see their appointments, confirm, cancel, reschedule — with a cut-off ("no changes closer than N hours"); requests inside the cut-off go to your team.
   - **Waitlist** — see [below](#waitlist).
   - **After booking:** optionally choose a bot path to run; it receives `booking.id`, `booking.date`, `booking.time`, `booking.location` and more. Without one, a confirmation with the details is sent.
   - **Send the form** from a bot with the *WhatsApp form (Flow)* step, or from a template with a Flow button. See [WhatsApp Flows](/en/whatsapp-flows/).
6. **Messages and reminders.**
   - **Reminders** before each appointment (minutes, hours or days); a **reminder timeline** and a **message preview** show what the customer gets. With an approved **Utility template** they reach the customer any time; without one, a text is sent only if the customer wrote in the last 24 hours. Press **Create it for me** to submit a ready template (Arabic or English) to Meta, check the values it fills in, and use **Send me a test** to receive a sample on your own WhatsApp.
   - **Rating request:** optionally ask the customer to rate the visit after it's done.
   - **Message texts:** your own wording for **Booked**, **Reminder**, **Confirmed**, **Cancelled** and **Moved**.

### Setup health

A **Setup health** panel checks your setup with real checks and lists what to fix: staff with no working hours (nobody can book them), services no one offers, branches without an address or map link, an unpublished booking form, no reminder, reminders without an approved template, and duplicates. It only appears once there is data.

- **Duplicates** — press **Review**, pick the one to keep in each group and merge. Appointments move to it and the others are switched off, not deleted. You can **Undo** a merge from the panel at any time.
- If names look like a different business type than the one you chose, a notice offers **Switch to…**.
- Saving a name that already exists shows a warning, so customers don't see two of the same.

### Start a new setup

To switch to a different type of business, or clear a setup made by mistake, use **Start a new setup** (in Settings). It shows what will be removed — your places, services and team — and keeps your messages, reminders and language settings. Your appointments stay as history unless you tick **Also delete all appointments**; upcoming ones must be cancelled first or deleted with them. You can add example data for the new type. **This cannot be undone.**

## Customers in the chat

Customers can reply to a reminder with *confirm*, *reschedule* or *cancel appointment* (with the number if they have several, like *cancel appointment B-00012*), or *my appointments* to see them. Arabic works too: تأكيد، تغيير الموعد، إلغاء الموعد، مواعيدي.

## Manage appointments

**Calendar** shows **Day**, **Week**, **Team** and **List** views, with filters for branch, staff, status and a name or phone search. **Export CSV** downloads the list. The day view shows the staff who are working that day, and **Fully booked** appears only when no time is left.

![The week view](/assets/img/en/scheduling-week.png)

- **New booking:** choose the branch and service, then a free time (or *Any available* staff). **Find a free time** shows the nearest slots across staff and branches.
- Open an appointment to see it in a **side drawer**: the customer (with a link to their contact), details, price, reminders sent, a timeline of who did what, the conversation and the map.
- **Manual bookings:** when your team adds a booking, you can tick the option to send the customer a WhatsApp confirmation.
- **Statuses:** Booked, Confirmed, Completed, Cancelled, **No-show**. Change it from the appointment.
- **Reschedule:** pick a day, staff member and free time; reminders are sent again for the new time.
- The **Team** view colours each day: green has free times, yellow is fully booked, red is a day off, grey is not a working day.

## Waitlist

When a time is full, customers can wait for one. Turn it on in **Settings → WhatsApp experience → Waitlist** and set how long an offered time is held, how many places one customer can have, and a cut-off for times that start soon.

- Press **Waitlist** on the calendar to see who is waiting, **Add to waitlist** by hand, **Book now** from the list, or **Release** a held time.
- When a time opens up (a cancellation, no-show or move), it is **held for the first person who fits**, who has a few minutes to confirm before it goes to the next.
- Customers **join and leave the waitlist from the chat**, and confirm by replying *confirm*. If nothing is free, the booking form tells them how to join.

## Insights

**Insights** turns your appointments into numbers for the last 7 or 30 days, this month or the next 30 days, each compared with the period before:

![Scheduling insights](/assets/img/en/scheduling-insights.png)

- Key figures: appointments, completed, **revenue** (completed, in your currency), **no-show rate**, cancellation rate, from WhatsApp, repeat customers and average lead time.
- **Per day** bars split by status, and a **Busiest hours** heatmap by weekday and hour (cancelled ones left out).
- **Where bookings come from**, top services by revenue, and sortable tables per branch and per staff member.
- **Export CSV** downloads the figures.
- Before the first booking, Insights shows an empty state that points you to your booking link.
