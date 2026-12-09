# Source: changelog

Page: https://help.cloudtalk.io/changelog (read 2026-12-08). Summarised, not copied.

## Main entry — 2026-11-09
**Calendly and Cal.com booking for Voice Agents is generally available.**
- A voice agent can book callers into one Calendly or Cal.com event type (one per agent).
- Only for companies whose plan includes the feature.
- Set up in the Dashboard only.
- Calendly's free plan allows 5 API bookings per user per day.
- When a booking fails, the agent can send a scheduling link by SMS or offer a callback.
- Link: https://help.cloudtalk.io/en/articles/15923950-appointment-booking-skill-for-voice-agents

## Related — 2026-11-03
**The calendar invite takes its e-mail from a variable.**
- The on/off setting is replaced by a variable name for the invite address.
- Default `contact.emails`; can point at your own variable sent with an outbound call.
- Empty or invalid variable → the agent sends the booking link by SMS instead.

## Related — 2026-11-24 (context for rule R6)
Voice agent fallback text should only offer actions the agent can actually perform;
offering e.g. a callback it can't do may make it claim it did something it didn't.
(This entry is about transfer fallbacks, not booking.)
