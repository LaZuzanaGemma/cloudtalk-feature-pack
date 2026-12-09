# Article update — Appointment Booking skill for Voice Agents

Target: https://help.cloudtalk.io/en/articles/15923950-appointment-booking-skill-for-voice-agents
Type: delta (the article already covers setup). 5 changes + 6 items held for review.
Built 2026-12-09 from `fact-card.md`.

---

## Change 1 — Top of article: who and which plan
**Add as the first lines** (skip if the intro already opens with this):

> You need **Admin** access, and booking through Calendly or Cal.com must be included
> in your plan. If it isn't, contact your Customer Success manager.

*Facts: F2, F3 · Rules: R2, R8*

---

## Change 2 — "Limits with Calendly and Cal.com": put the daily cap first, as a callout
**Replace the first bullet with:**

> ⚠️ **On Calendly Free, your Voice Agent can make 5 bookings per Calendly user per day.**
> After the 5th, it books nothing more that day. Paid Calendly plans allow 100 per user
> per day. Agents that use the same Calendly token share one limit.

*Facts: F13 · Rules: R4, R6*

---

## Change 3 — "The caller's email address": one line on inbound calls
**Add after the paragraph on custom variables:**

> On inbound calls, custom variables are empty, so the agent uses `contact.emails`.
> If the caller has no valid saved e-mail, the agent tells them it couldn't finish
> and CloudTalk texts them your scheduling link.

*Facts: F11, F15 · Rules: R6, R8*

---

## Change 4 — "If a booking can't be completed": when the text doesn't go out
**Add at the end of the section:**

> CloudTalk doesn't send the scheduling link if you deleted the SMS scenario
> **When appointment booking fails (error or insufficient information)**, or while your
> Calendly token or Cal.com API key needs renewing. If callers say they got no link,
> check both.

*Facts: F15, F16 · Rules: R3, R6, R8*

---

## Change 5 — "Set up the skill": add the menu path to step 1
**Replace** "Open your Voice Agent" **with:**

> Go to **AI Voice Agents** → **Agents** and open your Voice Agent.

*Facts: F19 · Rules: R3*

---

## Held for review — do not publish
| Fact | What's held | Why |
|---|---|---|
| F1 | "Now generally available" line | Changelog only; the article states no release status (R1). The previous draft also said "out of beta", which no source says. |
| F4 | "Set up in the Dashboard only" | Changelog only (R1). |
| F18 | Callback on a failed booking | Changelog only; article silent. The 11-24 changelog warns that offering an action the agent can't do may make it claim it did — so this one matters (R1, R6). |
| F20 | "At the cap, callers get the link by SMS" | Inference, not in either source. The previous draft stated it in the Limits callout. If product confirms, add to Change 2: *"Callers get your scheduling link by text instead."* |
| F5a | Section label in step 1: **Skills** | This article says **Skills**; "Create your first voice agent" and "Voice agent skills" say **Skills & Scenarios**. Fix whichever is wrong (R3). |
| F21 | "Connected calendar accounts live under **Settings > Integrations**" | The menu article (new menu since 19 Oct 2026) puts integrations under **Settings > Integrations & Automation**. This line may be out of date (R3). |
