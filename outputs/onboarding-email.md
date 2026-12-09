# Onboarding email block — Voice Agent booking

Slot: Voice Agents onboarding sequence, "next skill to add" block.
Segment: Admins, plan includes Calendly/Cal.com booking, at least one Voice Agent live.
Built 2026-12-09 from `fact-card.md`.

---

**Heading:** Let your Voice Agent book meetings

**Body:**
As an Admin, you can let your Voice Agent book callers into a Calendly or Cal.com
event type during the call. By default, if a booking fails, CloudTalk texts the
caller your scheduling link.

On Calendly Free, the agent can make 5 bookings per Calendly user per day. After
that, it books nothing more that day.

**CTA:** Set up booking →
→ https://help.cloudtalk.io/en/articles/15923950-appointment-booking-skill-for-voice-agents

---
Facts: F2 (segment), F3, F6, F13, F14, F15 · Rules: R2, R4, R6, R7, R8

## Reviewer notes
- No "now available" (F1 is `check`). If GA is confirmed, the heading can become "New: let your Voice Agent book meetings".
- "By default" because the SMS depends on the pre-filled scenario still being there and the token/key being valid (F15, F16).
- Previous draft said "After that, callers get the link by text" — that's F20, an inference, so it's out until product confirms.
