# Chatbot Settings — Staff Training Module

**Page:** `/admin/settings?tab=chatbot` — connecting the website chatbot.
**Audience:** owners (only).
**Time to complete:** about 15 minutes.
**Prerequisite:** the [Settings](..) module and
[Connecting a Property](../../chatbot/setup/).

## Learning objectives

After this module you can connect (or disconnect) the AI chatbot on the
guest website and the staff handoff board — and you know which piece
each field controls.

## 1. Where the chatbot lives (and where it doesn't)

The chatbot widget appears **only on the guest website**. It does not
appear inside the PMS admin — staff work conversations from the
[handoff board](../../chatbot-admin/) instead.

The flow: guest → website widget → PMS chat API → Concierge (the AI) →
PMS API (live availability, quotes, booking drafts) → reply back to the
guest. The PMS holds the data; Concierge is the brain; the website is
the shop window.

## 2. The fields

- **Chatbot Status / Show chatbot** — whether the widget is on. Off
  means no chatbot on the website at all.
- **Property key** — which Concierge property the chatbot answers for
  (e.g. `key-yourproperty-…`). One key, one property; the wrong key
  answers for the wrong place — or shows guests "This chat isn't set
  up yet."
- **Chatbot app URL** — where Concierge runs. Empty = app.vivereply.com.
- **Bridge key** — the server-to-server credential (`cb.…`) that powers
  the [staff handoff board](../../chatbot-admin/). Mint it in the
  Concierge app (Widget & keys → Bridge keys; shown once). Stored
  encrypted here and never displayed again after saving. A revoked key
  breaks the board until replaced.
- **Concierge connection secret** — the secret Concierge sends with its
  booking calls to your PMS. This card shows it **masked** (last 4)
  with **Reveal** and **Copy**, and a **Rotate** button. Rotation
  generates a fresh secret that takes effect **immediately, no
  restart** — but you must paste the new value into the Concierge app's
  booking-system settings right away, or chatbot booking calls will
  fail. Reveals and rotations are audit-logged (the value itself never
  is).

**Test the connection** after any change: the tab reports success or
tells you which side (key, URL, reachability) failed.

## 3. Who can touch it

Owner-only, like payment credentials. The bridge key and connection
secret are server credentials — they never belong in chat, email, or
screenshots.

## 4. Troubleshooting

| Symptom | Check first |
|---|---|
| "This chat isn't set up yet" on the website | Property key here vs the Concierge embed key — they must match; also the website domain must be allowlisted in Concierge (Widget & keys → Widget domains). |
| Widget missing from the website | Status off, or the Show switch is off — check both. |
| Handoff board shows a setup notice | No bridge key saved — mint one and paste it here. |
| "The Chatbot did not respond" | The stored key was revoked, or the Chatbot app is unreachable — check the key first, then the app URL. |
| Booking calls fail after rotation | The Concierge app still has the old connection secret — paste the new one there. |
| Tab missing | Owner-only — your role can't open it. |
