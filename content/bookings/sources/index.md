# Booking Sources & Source Report — Staff Training Module

**Pages:** `/admin/bookings` (source badges + filter) and
`/admin/bookings/sources` (the report).
**Audience:** front desk, managers, owners.
**Time to complete:** about 10 minutes.
**Prerequisite:** the [Bookings](..) module.

## Learning objectives

After this module you can label where every booking came from and read
the Source report to see how much of your business is direct vs OTA.

## 1. The sources

Every booking carries one source:

**Direct website · Booking.com · Agoda · Airbnb · Expedia · GoZayaan ·
WhatsApp · Telephone · Walk-in · Other OTA · Other · Unknown**

- Bookings from your own booking engine are stamped **Direct website**
  automatically.
- Desk bookings get a source picker (Telephone by default) — pick
  honestly; the report is only as good as these labels.
- Imported [iCal](../../channel-sync/) blocks take their feed's source
  label.
- Older bookings without a label show **Unknown** — that is honest,
  not an error.

## 2. The Source report

`/admin/bookings/sources` totals **bookings, room-nights, and revenue
(bill total)** per source for the period you pick, with a
**direct-vs-OTA headline** at the top. Cancelled and expired bookings
are excluded; no-shows are included.

Why it matters: every direct booking avoids OTA commission (typically
~15%+). The report shows, in money, what shifting bookings to your own
website is worth.

## 3. Troubleshooting

| Symptom | Check first |
|---|---|
| Everything is Unknown | Desk staff aren't picking a source — make it a habit at booking creation. |
| OTA revenue looks low | iCal blocks carry no amounts; OTA bookings entered manually carry the bill total you typed. |
| Direct share seems wrong | Check the period filter and that cancelled bookings are excluded by design. |
