# Modules Settings — Staff Training Module

**Page:** `/admin/settings?tab=modules` — feature flags.
**Audience:** owners.
**Time to complete:** about 10 minutes.
**Prerequisite:** the [Settings](..) module.

## Learning objectives

After this module you understand what module flags do, how they relate
to your subscription, and why they're gated the way they are.

## 1. What the tab is

One switch per module: frontDesk, rooms, housekeeping, roomService,
inventory, purchase, expenses, finance, accounting, hr, payroll,
reports, ownerDashboard, auditLog — fourteen switches, all live. (There
is no blog switch; the blog is not behind a flag.) A disabled module's
nav item vanishes and its pages show the gate — the property runs
without that department's screens.

## 2. Hosted PMS: subscription decides what's available

On a hosted PMS (`<your-property>.vivereply.com`), only the modules in
your **subscription** are active — the PMS is provisioned with exactly
the modules you pay for. Adding a module (My Services → Manage
Modules) takes effect immediately, prorated; removing one takes
effect at the end of the paid period, and **your data is always
kept**. See [Getting Started](../../getting-started/).

## 3. The one critical exception

**Disabling a module never breaks guests' money.** The gateway payment
admin (BanglaQR queue, refunds, status checks) has no flag at all — it
keeps working even with the accounting and finance flags off. (The new
finance screens are gated by the *accounting* flag; *finance* is a
separate flag for the supplier-bills side.)

## 4. When to touch it

Module flags are for real operational changes: the property stops offering
room service, the blog is retired, a department closes for renovation.
They are not for hiding a page you don't like — that's a training issue,
not a flag issue. And like all settings: change rarely, tell the staff the
same day.

## 5. Troubleshooting

| Symptom | Check first |
|---|---|
| Nav item vanished | Its module flag is off — or, on hosted PMS, the module isn't in the subscription. Check this tab, then My Services. |
| Page shows a gate message | Same — the module is disabled for this property. |
| Payments broken after disabling finance | Should be impossible — the gateway admin is flag-independent. Report it as a bug. |
