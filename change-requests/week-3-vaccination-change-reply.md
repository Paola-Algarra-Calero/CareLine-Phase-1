# Week 3 Client Change Request — Sunday Children's Vaccination Sessions

- **Client Contact:** Dr. Sneha Chouhan (Director, Operations — Sanjeevani Family Clinics)
- **Project:** CareLine, Release 1.0 (`LV/DEL/BRD/2026-141`)
- **Date Logged:** 24 December 2026
- **Status:** Replied within 2 working days / Logged for scope decision

---

## 1. Client Change Request (Verbatim)

> "Three of our clinics are starting a Sunday vaccination session for children from January. Parents will book a slot for a child, sometimes two children together, and must be reminded of the next dose date. I want this in the same booking flow, not a separate thing. Can it be in the December prototype? Tell me what it involves.
>
> Please reply here within two working days with what changes, the effort in days and the risk."

---

## 2. Team Impact Assessment & Reply Sent to Client

### What Changes
- **Patient Booking Flow & Sitemap:**
  - Add a **multi-child booking option** (1–2 children in a single booking session) inside the existing booking flow rather than a separate flow.
  - Add a **Sunday session filter** for the three participating clinics (updating BRD Business Rule 1, which currently limits Sunday morning openings without vaccination session rules).
  - Add **next-dose reminder configuration** (multi-dose schedule tracking and automated follow-up reminders beyond the existing `<7-day` free consultation follow-up rule).
- **Wireframes & Clickable Prototype:**
  - Update `Select Clinic & Doctor`, `Choose Date & Time Slot`, `Patient Details & Phone OTP` (capturing 1–2 children's details cleanly while preserving child accompaniment rules), and `Booking Confirmed` (displaying next-dose reminder details).
- **Front-Desk Day List (Desktop):**
  - Update the reception day list to display multi-child bookings (1 or 2 slots/tokens linked) and vaccination visit tags so front-desk staff are not slowed down.
- **Data & Traceability:**
  - Confirm register counts exclude rows where both `STATUS` and `SEEN_TIME` are blank (`75` rows excluded under Rule R4), as clarified in the workspace.

### Estimated Effort (in Working Days)
- **Total Estimated Effort: 4 working days**
  - **1.0 day:** Sitemap, task flows, and BRD business-rule updates (Sunday clinics, 1–2 children slot logic, next-dose rules).
  - **1.5 days:** Low-to-mid fidelity mobile wireframes, desktop reception list updates, and clickable prototype adjustments (including empty/error states).
  - **1.5 days:** Usability testing with parents/receptionists and before/after refinements (BRD R25–R27).

### Main Risk
- **Schedule & Quality Risk to Release 1.0 (Due 25 December 2026):** Adding multi-child slot allocation and next-dose reminder logic directly into the December prototype leaves insufficient time for usability testing before final sign-off, risking broken booking flows, front-desk confusion, or missed acceptance criteria (BRD Section 12).
- **Recommended Path:** Keep the current December prototype frozen for Release 1.0 acceptance (covering standard single-patient/family appointments and `<7-day` follow-ups) and deliver Sunday multi-child vaccination + next-dose reminders as a **Phase 1.1 fast-follow** immediately after sign-off.

---

## 3. Final Scope Compromise & Counter Risk (24 Dec 2026)

- **Confirmed for December Prototype (Release 1.0):**
  - Sunday vaccination session option inside the existing booking flow (not a separate app).
  - Selector for 1 or 2 children and a static next-dose reminder screen visible **before** final confirmation.
  - Reception day list displays a static `Vaccination` / `Follow-up dose` tag.
  - A two-child booking renders as **two separate named lines** (sharing a booking reference) on the reception day list so staff can tell them apart.
- **Deferred to Fast-Follow (Phase 1.1 / Post-Dec Sign-Off):**
  - Automated next-dose interval calculations, SMS/WhatsApp dispatch, delivery receipts, and reply-based updates.
  - Linked multi-child split check-in/re-tokening controls and medical-record dose history pulls.
- **Reception Counter Risk (Written Record):**
  - Even with two named lines and a static tag, peak Sunday queues can still create friction around token pairing, partial late arrivals (>15 min under Business Rule 4), and manual reconciliation at shift close until automated queue/check-in rules are validated in UAT.
