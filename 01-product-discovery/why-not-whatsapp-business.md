# Why Not Just Use WhatsApp Business?

> **The Honest Answer:** For an 8-room homestay running one campfire and one trek a week, a free WhatsApp Business number *is* enough. Vesta is built for **premium and large-scale properties (30–150+ rooms)** running multiple daily activities, external artists, paid add-ons, and real-time schedule changes—where managing operations inside a chat app actively leaks revenue and erodes guest trust.

WhatsApp is a **communication pipe**, not an operations or commerce engine. The moment a resort tries to make WhatsApp run live events and personalized upselling, four structural limits appear.

---

## 1. Channel & Broadcast Alerts Silently Miss Guests

* **Channels are muted by default:** When a guest follows a WhatsApp Channel, updates land in the *Updates* tab with notifications **muted by default**—guests miss urgent rain-delay alerts unless they manually unmute the bell icon. *(Source: [WhatsApp Help Center](https://faq.whatsapp.com/6074154625973804))*
* **Broadcast lists silently fail:** Free WhatsApp Business broadcast lists are capped at **256 contacts per list**, and messages **only deliver to guests who saved the resort's number** in their address book. Guests who merely scanned a QR code at check-in never receive the alert, and staff cannot see who missed it. *(Source: [WhatsApp Help Center](https://faq.whatsapp.com/861663048350950))*
* **No event-level targeting:** Channel updates broadcast to everyone. Sending a venue change for a 14-person pottery workshop to the entire property creates noise and drives mutes or unfollows.

---

## 2. Event Bookings in Chat Break Concurrency & Capacity

* **No shared team state:** The free app allows **1 primary phone + up to 4 linked devices** with no roles, permissions, or chat assignment. Two front-desk staff replying to simultaneous requests can easily double-book a capped 12-seat trek jeep or private dining slot. *(Source: [Blueticks — WhatsApp Business App Limitations (July 2026)](https://blueticks.co/blog/whatsapp-business-app-limitations))*
* **Zero transactional integrity:** Chat threads have no concept of atomic slot locking, live participant rosters, vendor calendars, or auditable resort-credit ledgers. Staff still end up manually copying messages into spreadsheets or registers.

---

## 3. Browsing & Personalization in Chat Kills Discovery

* **High-friction discovery:** Scrolling a chat thread or static PDF to answer *"What can my family do between 4 PM and 7 PM today?"* is poor UX compared to a live, filterable mobile timeline.
* **No personalized, budget-approved offers:** Free WhatsApp broadcasts deliver the same generic message to every recipient. Triggering context-aware offers (e.g., a spa discount after a morning trek) with manager budget approval requires a dedicated rule and workflow layer outside WhatsApp.

---

## 4. Scaling to the Official WhatsApp Business API Adds Ongoing Cost & Complexity

Upgrading from the free app to the official **WhatsApp Business Platform (API)** introduces per-message billing, template reviews, and platform fees:

* **Per-message billing (updated October 1, 2026):** Meta switched to per-delivered-message pricing on July 1, 2025. As of October 1, 2026, **utility templates inside the 24-hour customer service window are chargeable**, and **service messages (free-form replies) are only free up to 1,000 messages/month per business number** (resetting monthly with no rollover). *(Source: [Meta for Developers — WhatsApp Business Platform Pricing](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing))*
* **India rate card (effective October 1, 2026, subject to Meta updates):**
  * **Meta direct INR rates (before 18% GST):** ~₹0.8631 per marketing message and ~₹0.115 per utility, authentication, or paid service message. *(International guest numbers cost substantially more—for example, marketing messages to UAE/UK numbers exceed ₹4 per message on Meta's INR card.)* *(Source: [LiteMind Studio — India Pricing Breakdown (December 2026)](https://litemindstudio.com/blog/whatsapp-business-api-pricing-india))*
  * **Via local BSPs (e.g., AiSensy):** Typical plans run **₹1,500–₹9,100+/month** plus marked-up per-message rates (e.g., ₹1.09 marketing, ₹0.145 utility/service). *(Source: [AiSensy Pricing](https://aisensy.com/pricing))*
* **Template approvals & quality limits:** Promotional offers require Meta-approved marketing templates, guest opt-in consent, and a healthy quality rating. Unsegmented promotional blasts risk warnings or restrictions on the resort's number.
* **Still requires software behind it:** The API only delivers
