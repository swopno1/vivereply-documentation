# Reservation Calendar — Staff Training Module

**Page:** `/admin/bookings/calendar` — the tape chart.
**Audience:** front desk (primary), managers.
**Time to complete:** about 10 minutes.
**Prerequisite:** the [Bookings](..) module.

## Learning objectives

After this module you can read the tape chart, move a booking to
another unit or date safely, and tell direct bookings from OTA blocks
at a glance.

## 1. Reading the chart

Units are rows (grouped by room type), dates are columns. Choose a
**7, 14, or 30-day** window starting from the business date. The unit
column stays pinned while you scroll; today is marked; an occupancy
strip summarises each day.

- **Solid blocks** are bookings, coloured by
  [source](../sources/) (direct website, Booking.com, Airbnb, …).
- **Hatched blocks** are imported OTA date blocks from
  [iCal channel sync](../../channel-sync/) — dates only, no guest
  attached.
- **Unassigned rows** hold bookings that don't have a physical unit
  yet.
- Filter by room type or source to cut the noise.

## 2. Moving a booking (drag and drop)

Drag a booking block to another unit or date. The move is checked
server-side against real availability before it is accepted — if the
target unit isn't free for those dates, the move is refused and
nothing changes. Every successful move is written to the booking log
and audit trail.

**OTA bookings:** date moves are refused (the OTA owns those dates —
change them in the OTA), but **unit-only moves are allowed** so you
can rebalance rooms.

On touch devices, tapping a block opens the booking detail instead of
dragging.

## 3. Troubleshooting

| Symptom | Check first |
|---|---|
| Move refused | The target unit isn't free for the full stay — check the hatched OTA blocks too. |
| Booking in Unassigned | No unit assigned yet — assign one from the booking detail or drag it onto a unit row. |
| Colours look wrong | The booking's source — see [Booking Sources](../sources/). |
