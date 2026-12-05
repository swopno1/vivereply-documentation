# Channel Sync Settings — Staff Training Module

**Page:** `/admin/settings?tab=channel-sync` — iCal feeds in and out.
**Audience:** owners.
**Time to complete:** about 15 minutes.
**Prerequisite:** the [Settings](..) module, and
[OTA & Channel Sync — What Works Today](../../channel-sync/) — read the
honest declaration first; this tab implements exactly what that page
describes, no more.

## Learning objectives

After this module you can connect an OTA calendar to a room, publish
your availability to an OTA, and read each feed's sync status.

## 1. Importing an OTA calendar

1. In the OTA's extranet, find the room's **iCal export URL**
   (usually under calendar / channel settings).
2. Here, add a feed: pick the room (and optionally a specific unit),
   paste the URL, label it (e.g. "Booking.com — Deluxe"), and choose
   its **source** so blocks are labelled correctly.
3. Save, then press **Sync now**. The feed shows its last sync time,
   status, and how many date blocks it imported.

Imported blocks hold the dates in availability and appear hatched on
the [reservation calendar](../../bookings/calendar/). They are date
blocks only — no guest details arrive with them. When an OTA booking
needs a guest record, create the booking manually and set its
[source](../../bookings/sources/).

## 2. Exporting your calendar to an OTA

Each room and unit has a private **export URL** (token-protected).
Paste it into the OTA's calendar-import setting. The export contains
booked date ranges only — no names, no prices. If the URL ever leaks,
regenerate the token here; the old URL stops working.

Imported blocks are never re-exported, so two OTAs can't echo each
other's blocks back and forth through your PMS.

## 3. Sync timing — set expectations

ViveReply imports every **30 minutes** automatically. OTAs poll your
export on their own schedule — typically every **1–4 hours**. There is
no instant sync in either direction; see the declaration page for what
that means in practice.

## 4. Troubleshooting

| Symptom | Check first |
|---|---|
| Feed shows an error | The URL — OTA iCal links expire or change when listings are edited. Re-copy it from the extranet. |
| Blocks missing on the calendar | The feed's room/unit mapping, then press Sync now and read the status line. |
| OTA still shows a room you just sold direct | Normal iCal delay — the OTA hasn't polled yet. Nothing is broken. |
| Wrong source on blocks | The feed's source label — fix it on the feed; existing feeds without a label fall back to their name. |
