# Rule check — 2026-12-09

Rebuild run. `sources/` unchanged since the 2026-12-08 build; fact card and all three
outputs rebuilt from scratch and checked rule by rule.

✅ pass · ⚠️ pass with reviewer note · 🔧 failed in the 12-08 build, fixed in this one

| Rule | Article update | Tour script | Email block |
|---|---|---|---|
| R1 Fact card only | 🔧 ⚠️ GA line and "out of beta" removed (F1 `check`; "beta" in no source). Cap→SMS removed (F20 `check`). F4, F18 held. | 🔧 ⚠️ "Greyed-out" and "non-admin user" weren't on the card — added as F7, F8. F18, F20 left out. | 🔧 "can now" removed (F1 `check`). "Callers get the link by text" at the cap removed (F20 `check`). |
| R2 Who & plan up front | ✅ Change 1 | ✅ tour intro | 🔧 Was met only by the segment line; copy now opens "As an Admin". Plan is covered by segment. |
| R3 Exact UI labels | ⚠️ Change 5 adds the confirmed path (F19). Held: **Skills** vs **Skills & Scenarios** (F5a), Integrations path (F21). | ⚠️ Steps 1–3 now use the confirmed path (F19). Step 4 has no bold label (F5a). Anchors for steps 6–9 unconfirmed; customer text uses none. | n/a |
| R4 Vendor limits | ✅ number, plan, effect; no prices | ✅ step 7 tip | ✅ |
| R5 One action per step | n/a | 🔧 Step 2 was concept-only; old step 4 had two actions (now 4 + 5); old step 5 had no action; old step 7 had Save + test call. All 10 steps now: title ≤5 words, body ≤19 words, one action each. | n/a |
| R6 Only promise what it does | ✅ | 🔧 Tip "callers get nothing" overstated F16 (the agent still tells the caller). | ✅ "By default" — SMS depends on the scenario and a valid token (F16). |
| R7 Email = one job, ≤90 words | n/a | n/a | ✅ 65 words, 1 CTA, links to article, no setup steps |
| R8 Plain second person | ✅ | ✅ | ✅ no "simply / just / seamless / users can / can expect" |

## Rules changed this run
None. Every failure above was the copy breaking a rule, not a rule giving a wrong
result, so nothing goes in `rules-changelog.md`.

## Fact card corrections
- F1 (GA) was marked `confirmed`; it's changelog-only → `check`.
- "Dashboard only" was folded into a confirmed fact; it's changelog-only → split out as F4 `check`.
- F19 (menu path) mentioned a "2026-10-20 menu change" that isn't in any source — removed.
- Added missing confirmed facts used in copy or useful: greyed-out event types (F7),
  Calendly token details (F8), Cal.com team keys (F9), wrong-person invite warning (F12),
  booking confirmed only once it exists (F14).
- New `check`: F20 — that hitting the Calendly cap sends the SMS. Previously stated as fact
  in the article, tour and email (and in `rules-changelog.md`'s R4 example).

## Update 2026-12-09 — F19 resolved from the help center
Source: `sources/help-center-navigation.md`. Two articles agree on **AI Voice Agents** → **Agents**,
so F19 is now `confirmed`. Tour steps 1–3 and article Change 5 use it. The same search turned up
two label conflicts inside the help center, logged as F5a and F21 (`check`). No rule changed.

## Open before publishing
F1 (GA status) · F4 (Dashboard only) · F5a (Skills vs Skills & Scenarios) · F18 (callback) · F20 (SMS at cap) · F21 (Integrations path).
