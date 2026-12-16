# Example: feature notes to EARS requirements

## Before

> The app should remind users about upcoming appointments. Reminders go out the day before and maybe an hour before too if they want. If the text fails we should try email. Don't send reminders for cancelled appointments obviously. It needs to be fast.

## After

> **Appointment reminders**
>
> REQ-001: When an appointment is 24 hours away, the reminder service shall send a text reminder to the patient.
>
> REQ-002: Where the patient turned on the one-hour reminder, when an appointment is 1 hour away, the reminder service shall send a second text reminder to the patient.
>
> REQ-003: If the text provider reports a failed delivery, then the reminder service shall send the same reminder by email within [MINUTES?] minutes.
>
> REQ-004: If the patient has no email address on file, then the reminder service shall add the failed reminder to the front desk task list.
>
> REQ-005: While an appointment has the status "Cancelled", the reminder service shall not send a reminder for that appointment.
>
> REQ-006: The reminder service shall send each reminder within [SECONDS?] seconds of its scheduled time.

**Open questions**

- [MINUTES?]: how long after a failed text the email goes out.
- [SECONDS?]: what "fast" means for reminder timing.
- Is the one-hour reminder off by default? REQ-002 assumes the patient must turn it on.

**Main changes**

- "Should", "needs to" and "we should" became one "shall" per requirement.
- "Maybe an hour before too if they want" became an optional-feature (Where) requirement.
- The failed-text rule got its own If...then, plus a new partner for the case with no email.
- "Fast" became a placeholder for a testable number.
