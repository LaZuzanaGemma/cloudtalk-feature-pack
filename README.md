# CloudTalk feature pack: one changelog entry, three outputs, one rule fixed

A small, repeatable pipeline for product education, run in Claude Code.
I take one help-center changelog entry and turn it into a checked fact card. From the
fact card and an 8-rule file, I generate the help article update, an in-article how-to
tour and an onboarding email block.

**Example entry:** Calendly and Cal.com booking for Voice Agents is generally available (changelog, 9 Nov 2026).

## Where to look

| File | What it is |
|---|---|
| `fact-card.md` | 22 facts, each with a source and a status. The 6 marked `check` never reach customer copy. |
| `rules.md` | 8 short rules that every output must pass |
| `rules-changelog.md` | **The one rule I had to fix (R4)**: before, after, and the draft that broke it |
| `outputs/article-update.md` | 5 changes to the existing help article, plus 6 items held for review |
| `outputs/tour-script.md` | 10-step how-to tour, one action per step, with optional tips |
| `outputs/onboarding-email.md` | 65-word email block, one CTA |
| `outputs/rule-check.md` | Every rule checked against every output, with what each rebuild fixed |
| `sources/` | The changelog entries, the help-article summary and the help-center navigation articles the facts come from |
| `CLAUDE.md` | Instructions for Claude Code, so the next entry reruns with one prompt |

## Rerun with a new entry

Put the entry in `sources/`, open the folder in Claude Code, and prompt:

> Read CLAUDE.md. New entry is in sources/. Rebuild the fact card and all three outputs, then run the rule check.

## What the rebuild caught

A second pass on the same sources found copy that the first rule check had passed:
- Two facts were marked `confirmed` but came only from the changelog (GA status, "Dashboard only").
- One claim was an inference, not a fact: that callers get the scheduling-link SMS once the Calendly daily cap is hit.
- Four tour steps broke the one-action-per-step rule.

The menu path to Voice Agents (**AI Voice Agents** → **Agents**) was then confirmed from two
other help-center articles.

## Open items before publishing

- **GA status** and **"set up in the Dashboard only"**: changelog only.
- **Callback on failed booking:** the changelog mentions it, the help article doesn't.
- **SMS at the Calendly cap:** not stated in any source.
- **Skills vs Skills & Scenarios:** help-center articles use different labels for the same section.
- **Integrations path:** the booking article says Settings > Integrations; the new-menu article says Settings > Integrations & Automation.

*These outputs are drafts for a work sample. CloudTalk has not published them. Sources: help.cloudtalk.io changelog, the "Appointment Booking skill for Voice Agents" article (read 8 Dec 2026) and the help-center navigation articles (read 9 Dec 2026).*
