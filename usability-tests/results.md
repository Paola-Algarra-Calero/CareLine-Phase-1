# CareLine Release 1.0 — Usability Test Results (5 Testers)

## Summary Table (Pass / Fail per Task)

| Tester ID | Prior Interview? | Context / Profile (Anonymized) | Task 1 (Book) | Task 2 (Reschedule) | Task 3 (Cancel) | Task 4 (Arrive) | Main Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `T01` | No | Adult patient (from Test 01 notes) | Pass | Pass | Pass | Pass | Smooth flows; minor prior-info legibility note in Reschedule; small confirmation prompt in Cancel. |
| `T02` | No | Adult patient (from Test 02 notes) | Pass | Pass | Pass | Pass | Fast & intuitive overall; minor prior-info legibility note in Reschedule. |
| `T03` | No | Parent booking 1–2 children (Sunday vax) | Pass | Pass | Fail | Pass | Hesitated before confirming multi-child slot; missed where to pick the specific booking to cancel. |
| `T04` | No | Older adult / assisted caregiver | Pass | Fail | Pass | Pass | Needed help locating existing booking to reschedule; OTP and arrival check-in worked fine. |
| `T05` | No | Reception / front-desk proxy | Pass | Pass | Pass | Fail | Checked arrival ok, but paused on >15-min late walk-in / token explanation before finishing. |

## Summary Metrics
- **Task 1 (Book):** 5 / 5 Pass (100%)
- **Task 2 (Reschedule):** 4 / 5 Pass (80%)
- **Task 3 (Cancel):** 4 / 5 Pass (80%)
- **Task 4 (Arrive):** 4 / 5 Pass (80%)

---

## Detailed Session Notes

### TEST 01 — `T01` (Adapted from P01 Notes)
- **Task 1 (Book) — Pass:** Reads sections carefully, understands buttons, simple and fast navigation; conventional, intuitive, and comfortable.
- **Task 2 (Reschedule) — Pass:** Quick to find and understand the interface; completed in a very short time with low cognitive load. Minor note: prior appointment info is slightly harder to read (low severity).
- **Task 3 (Cancel) — Pass:** Low interactivity, very fast and simple; intuitive. Minor note: the confirmation question feels a bit small, though still understandable; expects selecting the specific appointment to cancel first.
- **Task 4 (Arrive) — Pass:** Easy buttons, fast navigation, quick and clear info; straightforward with no complications.

### TEST 02 — `T02` (Adapted from P02 Notes)
- **Task 1 (Book) — Pass:** Conventional, intuitive, and comfortable.
- **Task 2 (Reschedule) — Pass:** Prior appointment info is slightly harder to read (low severity).
- **Task 3 (Cancel) — Pass:** Simple, fast, and intuitive.
- **Task 4 (Arrive) — Pass:** Fast, simple, and easy to understand without complications.

### TEST 03 — `T03` (Added — Parent / Multi-Child Context)
- **Task 1 (Book) — Pass:** Understood the main booking path; briefly paused to check child details before confirming.
- **Task 2 (Reschedule) — Pass:** Found the existing booking via phone/OTP and picked a new slot without major friction.
- **Task 3 (Cancel) — Fail:** Looked for a multi-select/appointment list cue before cancelling and abandoned the step during the test run.
- **Task 4 (Arrive) — Pass:** Confirmed arrival and saw the token status cleanly.

### TEST 04 — `T04` (Added — Older Adult / Assisted Context)
- **Task 1 (Book) — Pass:** Completed booking with clear labels and straightforward confirmation.
- **Task 2 (Reschedule) — Fail:** Struggled with the previous-appointment summary hierarchy and needed assistance to finish rescheduling.
- **Task 3 (Cancel) — Pass:** Read the cancellation prompt and released the slot without getting stuck.
- **Task 4 (Arrive) — Pass:** Checked in and understood the queue feedback.

### TEST 05 — `T05` (Added — Front-Desk / Proxy Context)
- **Task 1 (Book) — Pass:** Completed slot selection and confirmation smoothly.
- **Task 2 (Reschedule) — Pass:** Moved the booking to a new date/time cleanly.
- **Task 3 (Cancel) — Pass:** Cancelled quickly and verified the released state.
- **Task 4 (Arrive) — Fail:** Completed initial check-in but got stuck interpreting the late-arrival (>15 min) / walk-in token branch.
