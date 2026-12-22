# CareLine Release 1.0 — Sitemap & Core Task Flows (R9, R10, R11)

- **Interactive FigJam Board (Sitemap + Task Flows):** [View FigJam Board](https://www.figma.com/board/muHnHFt26jjmecZQmXPKdz/CareLine-Phase-1-v1.0?node-id=0-1&t=LvBzyJ53nO5NQSRC-1)
---

## 1. System Sitemap 

### Patient Mobile Web (`Home`)
- **`Home`**
  - **Book**
    - `Select Clinic & Doctor`
    - `Choose Date & Time Slot` (up to 14 days ahead; 10 min GP / 15 min Paed. & Gynae.; auto-checks <7-day free follow-up)
    - `Patient Details & Phone OTP` (supports booking for self or family member; no passwords)
    - `Booking Confirmed` *(End screen)*
    - `No Slots / Double Booking Alert` *(Exception screen)*
    - `Connection Error / Retry` *(Exception screen)*
  - **Reschedule**
    - `Find Booking (Phone + OTP / Reminder Link)`
    - `Select New Date & Slot`
    - `Reschedule Confirmed` *(End screen)*
    - `Slot Unavailable` *(Exception screen)*
    - `Booking Not Found` *(Exception screen)*
  - **Cancel**
    - `Find Booking (Phone + OTP / Reminder Link)`
    - `Confirm Cancellation` (clear, non-punitive confirmation)
    - `Cancellation Confirmed` *(End screen)*
    - `Booking Not Found` *(Exception screen)*
  - **Arrive (Check-in)**
    - `Arrival Check-in (Phone / Booking ID)`
    - `Late Arrival (>15 min) – Converted to Walk-in` *(Wrong-slot rule screen)*
    - `Booking Not Found – Register as Walk-in` *(Exception screen)*
    - `Live Queue & Token Status` *(End screen — shows queue position/wait estimate & doctor delays)*

### Reception Desktop Browser (`Reception Day List`)
- **`Reception Day List (Doctor Tabs)`**
  - `Add Walk-in / Phone Booking`
  - `Check-in & Status Update` (`Booked`, `Arrived`, `Being Seen`, `Done`, `Not Come`)
  - `Doctor Delay Alert Broadcaster`

---

## 2. Core Task Flows — Success & Error / Wrong-Slot Paths

| Task Flow | Entry Point | Success Path | Error / Wrong-Slot Path(s) | Final Sitemap Screen(s) |
| :--- | :--- | :--- | :--- | :--- |
| **1. Book** | `Home` | `Select Clinic & Doctor` → `Choose Date & Time Slot` (checks <7-day follow-up) → `Patient Details & Phone OTP` → `Booking Confirmed` | • **Double booking / No slots:** `No Slots / Double Booking Alert` → returns to `Choose Date & Time Slot`<br>• **Wrong number / OTP fail:** retries at `Patient Details & Phone OTP`<br>• **No network:** `Connection Error / Retry` | `Booking Confirmed` / `No Slots / Double Booking Alert` / `Connection Error / Retry` |
| **2. Reschedule** | `Home` or Reminder Link (R13) | `Find Booking (Phone + OTP / Reminder Link)` → `Select New Date & Slot` → releases previous slot → `Reschedule Confirmed` | • **Wrong number / Not found:** `Booking Not Found` → option to start `Book`<br>• **Slot taken during selection:** `Slot Unavailable` → returns to `Select New Date & Slot` | `Reschedule Confirmed` / `Booking Not Found` / `Slot Unavailable` |
| **3. Cancel** | `Home` or Reminder Link (R13) | `Find Booking (Phone + OTP / Reminder Link)` → `Confirm Cancellation` → releases slot → `Cancellation Confirmed` | • **Wrong number / Already passed:** `Booking Not Found` → retry or return to `Home` | `Cancellation Confirmed` / `Booking Not Found` |
| **4. Arrive** | `Home` / Clinic Arrival | `Arrival Check-in (Phone / Booking ID)` → on time (≤15 min) → assigns token → `Live Queue & Token Status` | • **Wrong-slot (>15 min late, Rule 4):** `Late Arrival (>15 min) – Converted to Walk-in` → `Live Queue & Token Status`<br>• **Not found / Mismatched name:** `Booking Not Found – Register as Walk-in` → `Live Queue & Token Status` | `Live Queue & Token Status` / `Late Arrival (>15 min) – Converted to Walk-in` / `Booking Not Found – Register as Walk-in` |
