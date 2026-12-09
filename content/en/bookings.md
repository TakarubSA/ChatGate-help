---
title: Bookings
description: Take appointments on WhatsApp — set up locations, services and staff, publish the booking form, send reminders and follow bookings and no-shows.
---

**Bookings** lets customers book, confirm, move and cancel appointments on WhatsApp, and gives your team one place to manage them. It suits clinics, barbershops, salons and any business with appointments.

> [!NOTE]
> Bookings is part of some plans. A lock next to **Bookings** in the menu means your plan doesn't include it yet.

The page has three tabs: **Appointments**, **Setup** and **Reports**.

## Set up (once)

Open **Setup**. A checklist at the top tells you what's left before customers can book.

1. **Business type and words.** Choose Clinic, Barbershop, Salon or Other. The words in the form and messages follow it (Clinic: *doctor*, Barbershop: *barber*…). You can change any word, per language.
2. **Places & team.**
   - **Locations** — each with its address and map link; both go out in confirmations and reminders.
   - **Services** — name, description, **duration** (it sets the appointment length), price and currency.
   - **Staff** — where each person works, which services they offer, their weekly hours (add several shifts a day), and optional rules: different hours per location or service, and extra hours on a date.
   - *Appointments at the same time* — set a limit when staff share rooms or chairs.
   - Press **Add examples** to start from ready samples for your business type.
3. **Availability.** The **time step** (30 minutes offers 09:00, 09:30, 10:00…), how far ahead customers may book, the earliest booking from now, and a gap after each appointment. A time is offered only when the staff member is free for the whole service. Add **days off and holidays** for everyone or one person — appointments already booked in that time are flagged so you can move or cancel them.
4. **WhatsApp form.** A form inside WhatsApp where the customer picks the location, service, staff member, day and time — only really free times are shown.
   - Create the **Arabic** or **English** form, finish the connection checklist, then **publish**.
   - Customise it: let customers choose the staff member or not, show price and duration, ask for notes, and add up to 5 **questions of your own** (national ID, insurance company, first visit…). Saving creates a new version — publish it to apply.
   - **Send it** from a bot with the *WhatsApp form (Flow)* step, or from a template with a Flow button. See [WhatsApp Flows](/en/whatsapp-flows/).
   - Optionally choose a bot path to run after booking; it receives `booking.id`, `booking.date`, `booking.time`, `booking.location` and more. Without one, a confirmation with the details is sent.
5. **Reminders & messages.**
   - Add reminders before each appointment (minutes, hours or days). With an approved **Utility template** they reach the customer any time; without one, a text is sent only if the customer wrote in the last 24 hours. Press **Create it for me** to submit a ready template (Arabic or English) to Meta.
   - Write your own wording for **Booked**, **Reminder**, **Confirmed**, **Cancelled** and **Moved** messages.
   - Choose what customers can do in the chat — see their appointments, confirm, cancel, reschedule — and a cut-off ("no changes closer than N hours"); requests inside the cut-off go to your team.
   - Turn on **Alert the team** for a live alert whenever a customer books, confirms, cancels or moves.
6. Switch **Take bookings** on. While it's off, the form takes no bookings and no reminders go out.

## Customers in the chat

Customers can reply to a reminder with *confirm*, *reschedule* or *cancel appointment* (with the number if they have several, like *cancel appointment B-00012*), or *my appointments* to see them. Arabic works too: تأكيد، تغيير الموعد، إلغاء الموعد، مواعيدي.

## Manage appointments

**Appointments** shows **Day**, **Week**, **List** and **Team** views, with filters for location, staff, status and a name or phone search. **Export CSV** downloads the list.

- **New appointment:** choose the location and service, then a free time (or *Any available* staff). **Find a free time** shows the nearest slots across staff and locations.
- **Statuses:** Booked, Confirmed, Completed, Cancelled, **No-show**. Change it from the appointment.
- **Reschedule:** pick a day, staff member and free time; reminders are sent again for the new time.
- Open the **conversation**, the **map**, and the appointment's **history** (who did what, the customer or the team).
- The **Team** view colours each day: green has free times, yellow is fully booked, red is a day off, grey is not a working day.

## Reports

**Reports** shows appointments, how many came from WhatsApp, the **no-show rate**, revenue from completed appointments, appointments per day and the busiest services — for the last 7 or 30 days, this month or the next 30 days.
