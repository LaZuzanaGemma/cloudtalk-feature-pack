# Fact card — Calendly & Cal.com booking for Voice Agents

Built 2026-12-09 from `sources/` only.
Changelog: 2026-11-09 (main) · 2026-11-03 (invite e-mail variable) · 2026-11-24 (context for R6)
Article: https://help.cloudtalk.io/en/articles/15923950-appointment-booking-skill-for-voice-agents (read 2026-12-08)
Navigation: `sources/help-center-navigation.md` (other help-center articles, read 2026-12-09)

Status: **confirmed** = stated in the help article (or changelog and article agree) ·
**check** = changelog only, inferred, or sources disagree. `check` facts never go into customer copy.

| # | Fact | Source | Status |
|---|------|--------|--------|
| F1 | Calendly and Cal.com booking for Voice Agents is generally available (2026-11-09). | Changelog 11-09 only. Article doesn't state a release status. | **check** |
| F2 | Booking through Calendly or Cal.com must be included in the company's plan; otherwise contact the Customer Success manager. | Changelog 11-09 + article | confirmed |
| F3 | An **Admin** sets it up. | Article | confirmed |
| F4 | Setup is in the Dashboard only. | Changelog 11-09 only | **check** |
| F5 | Steps: open the Voice Agent → skills section → **Add** (or **Edit**) next to **Appointment Booking** → connect booking system → pick event type → settings → **Save**. | Article | confirmed |
| F5a | The skills section is labelled **Skills**. | Appointment Booking article says **Skills**; getting-started and skills articles say **Skills & Scenarios**. Sources disagree. | **check** |
| F6 | One event type per Voice Agent. The event type must already exist in Calendly or Cal.com. | Changelog 11-09 + article | confirmed |
| F7 | Greyed-out event types can't be booked. | Article | confirmed |
| F8 | Calendly (any plan) connects with a personal access token: **Open Personal access tokens in Calendly** → **Generate new token**. Needs 4 scopes (users:read, event_types:read, scheduled_events:read, scheduled_events:write). The token is shown once. A dedicated non-admin Calendly user is recommended. | Article | confirmed |
| F9 | Cal.com cloud only; self-hosted isn't supported. API key from Settings > Developer > API keys → **New**, with **Never expires** on. Team event types need a key from a team admin or owner. | Article | confirmed |
| F10 | Duration and location come from the Calendly/Cal.com event type. | Article | confirmed |
| F11 | The invite e-mail comes from a variable, default `contact.emails` (first valid address used). Outbound API calls can pass a custom variable (via `call_properties.system_prompt.variables`). Custom variables are empty on inbound calls. | Changelog 11-03 + article | confirmed |
| F12 | On inbound calls from shared or reassigned numbers, the invite can go to the wrong person. | Article | confirmed |
| F13 | Calendly Free: 5 API bookings per user per day; paid Calendly: 100. Once the cap is hit, the agent books nothing. Agents sharing a token share the cap. | Changelog 11-09 (Free cap) + article (all) | confirmed |
| F14 | The agent confirms a booking only after it exists. If the chosen slot is taken during the call, the agent offers another. | Article | confirmed |
| F15 | On an error or a missing/invalid e-mail, the agent says it couldn't finish and CloudTalk texts the scheduling link through the SMS scenario **When appointment booking fails (error or insufficient information)**, which is pre-filled when the skill is added. | Changelog 11-03, 11-09 + article. Changelog says "the agent sends"; article says CloudTalk texts — article wording used. | confirmed |
| F16 | No text goes out if that scenario was deleted, or while the Calendly token / Cal.com key needs renewing. | Article | confirmed |
| F17 | The agent can't reschedule or cancel. Changes made in Calendly/Cal.com don't sync back. | Article | confirmed |
| F18 | On a failed booking the agent can **offer a callback**. | Changelog 11-09 only. Article never mentions callbacks. Changelog 11-24 warns that offering an action the agent can't do may make it claim it did. | **check** |
| F19 | Path to a Voice Agent: **AI Voice Agents** → **Agents** → open the agent. (Menu in effect since 19 Oct 2026.) | Menu article + getting-started article agree | confirmed |
| F21 | Connected calendar accounts are under **Settings > Integrations**. | Appointment Booking article; the menu article puts integrations under **Settings > Integrations & Automation**. Sources disagree. | **check** |
| F20 | Hitting the Calendly cap triggers the "booking fails" SMS. | Inferred only: sources say the agent "books nothing" at the cap, and that an *error* triggers the SMS, but never link the two. | **check** |

## Open questions for product (resolve before publishing)
- **F1:** Confirm GA status so the article and email can say "now available".
- **F4:** Is setup Dashboard-only (no API / mobile)? Worth one line in the article if so.
- **F18:** Does the agent offer a callback on a failed booking? Automatic or configured? What does it create? If no → ask for the 11-09 changelog wording to be corrected (see the 11-24 entry on why this matters).
- **F5a:** Is the section **Skills** or **Skills & Scenarios**? The tour needs the exact label; one of the two articles needs fixing.
- **F21:** Where do connected calendar accounts live after the 19 Oct menu change? Fix the Appointment Booking article if it's out of date.
- **F20:** When the Calendly cap is hit, does the caller get the scheduling-link SMS? If yes, add it to the Limits callout and the email.
