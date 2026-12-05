# PMS Settings — Staff Training Module

**Page:** `/admin/settings?tab=pms` — PMS connections.
**Audience:** owners.
**Time to complete:** about 5 minutes.
**Prerequisite:** the [Settings](..) module.

## Learning objectives

After this module you know what this tab is today, and where the
working channel connection actually lives.

## 1. What this tab is — and isn't

This tab is a **planned** integration point for connecting *other*
property management systems. It is not a working connection screen
today, and nothing here changes how bookings work.

The connection that **does** work today is
**[Channel Sync](../channel-sync/)**: iCal import/export with OTAs —
dates and availability only. Read the honest declaration at
[OTA & Channel Sync — What Works Today](../../channel-sync/) before
promising any sync behaviour to owners, partners, or guests: there is
no two-way channel manager yet (no rate push, no reservation pull, no
OTA messaging), and no direct OTA API partnerships.

## 2. Troubleshooting

| Symptom | Check first |
|---|---|
| Tab missing | Owner-level edit permission required. |
| Bookings not syncing to an OTA | Expected beyond iCal date blocks — see [Channel Sync](../channel-sync/). |
