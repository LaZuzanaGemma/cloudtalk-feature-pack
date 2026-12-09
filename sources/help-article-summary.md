# Source: current help article (summary)

"Appointment Booking skill for Voice Agents"
https://help.cloudtalk.io/en/articles/15923950-appointment-booking-skill-for-voice-agents
Read 2026-12-08. No last-updated date on the page.

Sections: intro · What the skill does · Before you start · Set up the skill ·
Availability, working hours, buffers · What gets written to the calendar ·
SMS confirmation · The caller's email address · If a booking can't be completed ·
Limits with Calendly and Cal.com · Managing the integration · Troubleshooting.

Key points:
- Who: Admin. Booking via Calendly/Cal.com must be in the plan; otherwise contact CSM.
- Booking systems: Google Calendar, Microsoft Outlook, Calendly (any plan), Cal.com cloud
  (self-hosted not supported). Event type must already exist.
- Steps: open Voice Agent → **Skills** → **Add** (or **Edit**) next to **Appointment Booking**
  → connect booking system → pick calendar / event type → settings → **Save**.
- Calendly: personal access token (**Open Personal access tokens in Calendly** →
  **Generate new token**); scopes users:read, event_types:read, scheduled_events:read,
  scheduled_events:write; token shown once; dedicated non-admin user recommended.
- Cal.com: API key from Settings > Developer > API keys, **New**, **Never expires** on.
  Team event types need a team admin/owner key.
- One calendar or event type per agent. Greyed-out event types can't be booked.
- For Calendly/Cal.com, duration and location come from the event type.
- Invite e-mail variable, default `contact.emails` (first valid address used). Custom
  variable for outbound API calls via call_properties.system_prompt.variables; custom
  variables are empty on inbound calls. Warning: shared/reassigned numbers on inbound
  calls can send the invite to the wrong person.
- Limits: Calendly Free 5 API bookings/user/day, paid 100; once hit, the agent books
  nothing. Agents sharing a token share the budget. No reschedule/cancel; changes in
  Calendly/Cal.com don't sync back.
- Failure: agent only confirms after the booking exists. On error or missing email,
  agent says it couldn't finish and CloudTalk texts the scheduling link via the SMS
  scenario "When appointment booking fails (error or insufficient information)",
  pre-filled when the skill is added. No text if that scenario is deleted or the
  token/key needs renewing. If the chosen slot was taken mid-call, agent offers another.
- **Callbacks are not mentioned anywhere in the article.**
