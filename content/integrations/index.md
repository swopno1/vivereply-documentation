# Integrations

Booking-system integrations for ViveReply Concierge. One booking system
per property at a time.

| System | Status |
|---|---|
| **ViveReply Suite (PMS)** | Native — the default for hosted properties. See [Connecting a Property](../chatbot/setup/). |
| **Cloudbeds** | Built; sandbox acceptance complete. The app is in staging until Cloudbeds certification finishes. [Connect guide](cloudbeds) |
| **Mews** | Phase 1 built (quotes + optional-hold reservations). |

Honest limits, all systems: the chatbot never takes guest card
payments (payments stay in the booking system / property's own
arrangements); booking lookup in chat shows limited details only
(first name), with full details sent to the guest's email; if the
booking system is unreachable the chatbot says so and offers a staff
handoff instead of guessing.

OTA connections (Booking.com, Agoda, Airbnb, …) are a separate topic —
see [OTA & Channel Sync — What Works Today](../channel-sync/).
