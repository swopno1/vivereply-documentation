# Chatbot — Connecting a Property

**What:** what makes the Chatbot know *your* rooms, rates, and domain —
the tenant binding, the approved domain, the catalogue, and the keys.
**Audience:** owners, technical staff.
**Time to complete:** about 20 minutes.
**Prerequisite:** the [Chatbot overview](..).

## Learning objectives

After this module you understand the pieces that connect a property,
can run the connection checklist, and know where to look when the
widget shows an error.

## 1. The three surfaces

ViveReply runs as three connected pieces:

| Surface | Role |
|---|---|
| **Concierge app** (app.vivereply.com) | The brain: AI, conversation logic, billing. Holds no room/booking data. |
| **PMS** (`<your-property>.vivereply.com`, or your own Suite) | The data: rooms, rates, bookings, payments — the single source of truth. |
| **Guest website** | The shop window: guests browse, book, and chat. Holds no data; reads everything from the PMS API. |

A chat message flows: guest → website widget → PMS chat API →
Concierge → PMS API (availability / quote / booking draft) → reply.

The applications keep **separate databases by design**, joined by HTTP
and IDs — the Suite never writes to the Chatbot's database and vice
versa. See [Glossary](../glossary) for the key terms.

**Who does this:** signup is self-serve at app.vivereply.com. Signing
up creates your property and provisions your hosted PMS automatically
(see [Getting Started](../../getting-started/)). Owners manage the
connection themselves with the steps below.

## 2. The secrets (each guards one door)

| Secret | Direction | Where it lives |
|---|---|---|
| `WEB_API_SECRET` | Website ↔ PMS | Website + PMS server env (set at deploy; never in a browser) |
| **Concierge connection secret** (`CONCIERGE_SHARED_SECRET`) | Concierge → PMS | PMS Settings → Chatbot (view/rotate there); same value pasted in Concierge booking-system settings |
| **Bridge key** (`cb.…`) | PMS → Concierge (staff handoffs) | Minted in Concierge (Widget & keys); pasted in PMS Settings → Chatbot |

## 3. Approved domains

The widget only runs on **approved domains**. In Concierge, open
**Widget & keys → Widget domains** and add your website's domain with
**active** on — or the widget shows "This chat isn't set up yet"
instead of the chat.

This is the most common setup failure: *everything is configured, but
the domain row is missing or not active.*

## 4. The room catalogue

The Chatbot maps its room list to the booking system's room types.
For Suite PMS properties the catalogue syncs from the PMS; for
Cloudbeds/Mews properties it syncs from that system. **Verify the
mapping** whenever rooms are added or removed — if an entry points at
the wrong room, the Chatbot quotes the wrong price with full
confidence. This five-minute check prevents the most embarrassing
failure mode.

## 5. Connect the booking system (Concierge side)

1. In Concierge: **Booking system** settings → choose **ViveReply
   Suite** (or Cloudbeds / Mews).
2. PMS URL: your PMS address (e.g. `https://yourproperty.vivereply.com`).
3. Secret: the **Concierge connection secret** from PMS Settings →
   Chatbot (Reveal → Copy there, paste here).
4. **Test connection** — it should answer and sync your rooms. Save.

## 6. Configure the PMS side

In PMS **Settings → Chatbot** (see the
[Chatbot Settings](../../settings/chatbot/) module):

1. **Property key** = the key from Concierge's embed snippet
   (`data-key="key-…"`).
2. **Bridge key** = mint in Concierge (Widget & keys → Bridge keys;
   shown once), paste here.
3. **Chatbot app URL** empty (= app.vivereply.com). Save, then **Test
   connection**.

## 7. The contract (spec v1)

The Suite exposes a minimal contract the Chatbot checks:

- `GET /api/concierge/ping` → `{"ok":true,"suiteVersion":1}` — the
  handshake. If this doesn't answer, the property isn't connected,
  whatever the dashboards say.

Run this URL in your browser. `{"ok":true}` means the wiring is alive.

## 8. Connection checklist

1. Property created (self-serve signup) and PMS provisioned.
2. Website domain approved + active in Concierge Widget domains.
3. Booking system connected in Concierge; Test connection passes;
   rooms synced.
4. PMS Settings → Chatbot: property key + bridge key saved; Test
   connection passes.
5. Catalogue mapping verified against real rooms.
6. Open your website, ask the chat "What rooms do you have?" — it
   answers with your real rooms.

## 9. Troubleshooting

| Symptom | Check first |
|---|---|
| "This chat isn't set up yet" | Domain not approved/active, or PMS property key ≠ Concierge embed key. |
| Wrong room quoted | The catalogue mapping — verify each entry points at the right room. |
| Ping fails | The Suite's ping route or the deployment — the property isn't connected. |
| Booking calls fail after secret rotation | Concierge still has the old connection secret — paste the new one (step 5). |
| Bridge API 401 | Key revoked — mint a new one in Widget & keys. |

More: [Troubleshooting](../troubleshooting).

## Related

- [Staff Handoff](../staff-handoff)
- [Bridge API](../bridge-api)
- [Best Practices](../best-practices)
- [Glossary](../glossary)
