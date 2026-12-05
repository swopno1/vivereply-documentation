# OTA & Channel Sync — What Works Today

**Honest declaration (December 2026).** This page states plainly what
ViveReply does and does not do with OTAs (Booking.com, Agoda, Airbnb,
Expedia, GoZayaan, and similar) today. If anything elsewhere in these
docs — or in a sales conversation — sounds stronger than this page,
this page wins.

## What is live today: iCal channel sync

ViveReply PMS includes **iCal channel sync** (Settings → Channel sync):

- **Import:** paste an OTA's iCal calendar URL for a room (or a specific
  unit). ViveReply imports the blocked dates and holds them in your
  availability, so the room cannot be double-booked. Sync runs
  automatically every 30 minutes, and **Sync now** forces an immediate
  import. Each feed shows its last sync time, status, and event count.
- **Export:** every room (and unit) has a private iCal export URL you
  can paste into an OTA's calendar import. The export contains booked
  date ranges only — no guest names, no prices, no booking details.
- **Source labelling:** each feed can be labelled with its source
  (Booking.com, Agoda, Airbnb, Expedia, GoZayaan, other OTA), and
  imported blocks appear on the [reservation calendar](../bookings/calendar/)
  and in the [Source report](../bookings/sources/).

## What iCal does — and does not — carry

iCal is a calendar file format. It carries **dates and availability
only**:

| Capability | iCal sync today |
|---|---|
| Block dates booked on an OTA | ✅ Yes |
| Publish your booked dates to an OTA | ✅ Yes |
| Push rates / prices to OTAs | ❌ No |
| Push restrictions (min stay, closed to arrival, …) | ❌ No |
| Receive reservation details (guest name, contact, price paid) | ❌ No — you enter OTA bookings manually, or they arrive as date blocks only |
| Guest messaging with OTA guests | ❌ No |
| Real-time sync | ❌ No — see delays below |

**Delays are real.** ViveReply checks feeds every 30 minutes, but OTAs
typically poll exported calendars only every **1–4 hours**. A booking
made on your website can therefore still appear bookable on an OTA for
a while, and vice versa. iCal reduces double-bookings; it does not
eliminate the risk. Keep your usual care around last-room sales.

## What is NOT live: a full channel manager

ViveReply does **not** yet have a two-way channel manager. There is
currently **no** rate/restriction push, **no** automatic reservation
pull with guest details, and **no** OTA guest messaging. We also have
**no direct API partnerships** with Booking.com, Airbnb, Agoda, or
Expedia — iCal URLs are the only OTA connection today.

A full channel manager is **planned** (via a Channex integration —
rates and restrictions out, full reservations in), but it is **not
built and no date is promised**. When it ships, this page will say so
and document the connection steps.

## Messaging channels

The guest chatbot is live on your **website** today. WhatsApp,
Messenger, Instagram, and Telegram channels are **coming soon — not
live**. Do not promise them to guests yet.

## The direct-booking position

ViveReply is built direct-first: your own website and booking engine
are the primary sales channel (every direct booking avoids OTA
commission), and OTAs are extended sales on top. iCal sync keeps the
calendars honest between the two. Your PMS remains the single place
where you run the operation.
