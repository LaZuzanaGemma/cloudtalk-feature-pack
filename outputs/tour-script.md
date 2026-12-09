# In-article how-to tour — Connect Calendly or Cal.com to a Voice Agent

Placement: embedded in the "Set up the skill" section of the help article.
Built 2026-12-09 from `fact-card.md`. Length: 10 steps.

**Tour intro (shown before step 1):**
For **Admins**. Your plan must include Calendly or Cal.com booking. Before you start,
create the event type in Calendly or Cal.com.
*(F2, F3, F6 · R2)*

| # | Anchor (UI element) | Title | Body | Facts |
|---|---|---|---|---|
| 1 | **AI Voice Agents** in the main menu | Open AI Voice Agents | Click **AI Voice Agents**. | F19 |
| 2 | **Agents** in the second column | Go to Agents | Click **Agents**. | F19 |
| 3 | The agent in the agent list | Open your Voice Agent | Open the agent that should book meetings. Each agent books into one event type. | F6, F19 |
| 4 | Skills section of the agent editor | Open the skills section | Open the agent's skills section. | F5 |
| 5 | **Add** next to **Appointment Booking** | Add Appointment Booking | Click **Add** next to **Appointment Booking**. If the skill is already there, click **Edit**. | F5 |
| 6 | Booking system choice | Choose your booking system | Choose Calendly or Cal.com. Cal.com works with Cal.com cloud only, not self-hosted. | F5, F9 |
| 7 | Token / API key field | Paste your token or key | Calendly: paste your personal access token. Cal.com: paste an API key created with **Never expires** on. | F8, F9 |
| 8 | Event type list | Pick one event type | Pick the event type to book into. Duration and location come from it. Greyed-out event types can't be booked. | F6, F7, F10 |
| 9 | Invite e-mail variable field | Set the invite address | Keep `contact.emails`, or enter your own variable for outbound API calls. | F11 |
| 10 | **Save** | Save the skill | Click **Save**. | F5 |

## Step tips (shown under the step, optional)
- **Step 7 — Calendly token:** In Calendly, click **Open Personal access tokens in Calendly**, then **Generate new token**. Calendly shows it once. Use a dedicated non-admin Calendly user. *(F8)*
- **Step 7 — Cal.com team event types:** Use an API key from a team admin or owner. *(F9)*
- **Step 7 — Calendly Free:** Your agent can make 5 bookings per Calendly user per day, then books nothing more that day. Agents on the same token share the limit. *(F13 · R4)*
- **Step 9 — Inbound calls:** Custom variables are empty on inbound calls, so the agent uses `contact.emails`. If a number is shared or reassigned, the invite can go to the wrong person. *(F11, F12)*
- **Step 10 — Keep the SMS scenario:** Don't delete **When appointment booking fails (error or insufficient information)**. Without it, callers don't get your scheduling link when a booking fails. *(F15, F16)*

## Reviewer notes
- Steps 1–3 use the menu path confirmed on 2026-12-09 (F19: menu article + getting-started article).
- Step 4 names no label on purpose: the Appointment Booking article says **Skills**, two other articles say **Skills & Scenarios** (F5a `check`, R3). Put the bold label in once product confirms.
- Anchors for steps 6–9 describe the element; their on-screen labels aren't in the sources (R3). Confirm against the product before building the tour; the customer-facing text uses no unconfirmed labels.
- No callback mention (F18 `check`, R1). No "callers get the link at the cap" (F20 `check`).
- Changes from the 2026-12-08 build: step 2 body was a concept explanation with no click (R5); old step 4 combined choosing the system and pasting the credential (R5) — now steps 4 and 5; old step 5 body had no action (R5); old step 7 added a test call (two actions, and the test idea isn't in the sources); step-tip "callers get nothing" overstated F16 (the agent still tells the caller) (R6); "greyed-out" and "non-admin user" weren't on the fact card (R1) — now F7, F8.
