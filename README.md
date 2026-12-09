# CloudTalk feature pack: one changelog entry, three outputs, one rule fixed

A small, repeatable pipeline for product education, run in Claude Code.
I take one help-center changelog entry and turn it into a checked fact card. From the
fact card and an 8-rule file, I generate the help article update, an in-article how-to
tour and an onboarding email block.

**Example entry:** Calendly and Cal.com booking for Voice Agents is generally available (changelog, 9 Nov 2026).

## Where to look

| File | What it is |
|---|---|
| `fact-card.md` | 15 facts, each with a source and a status. Facts marked `check` never reach customer copy. |
| `rules.md` | 8 short rules that every output must pass |
| `rules-changelog.md` | **The one rule I had to fix (R4)**: before, after, and the draft that broke it |
| `outputs/article-update.md` | 4 changes to the existing help article, plus one item held for review |
| `outputs/tour-script.md` | 7-step how-to tour, one UI element per step |
| `outputs/onboarding-email.md` | 64-word email block, with the pre-fix draft for comparison |
| `outputs/rule-check.md` | Every rule checked against every output |
| `sources/` | The changelog entries and the help-article summary the facts come from |
| `CLAUDE.md` | Instructions for Claude Code, so the next entry reruns with one prompt |

## Rerun with a new entry

Put the entry in `sources/`, open the folder in Claude Code, and prompt:

> Read CLAUDE.md. New entry is in sources/. Rebuild the fact card and all three outputs, then run the rule check.

## Open items before publishing

- **Callback on failed booking:** the changelog mentions it, but the help article doesn't. Held back until product confirms.
- **Menu path to Voice Agents** after the October 2026 menu change: not stated in either source.

*These outputs are drafts for a work sample. CloudTalk has not published them. Sources: help.cloudtalk.io changelog and the "Appointment Booking skill for Voice Agents" article, read 8 Dec 2026.*
