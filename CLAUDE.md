# CloudTalk feature pack — how to run

One changelog entry in, three customer-facing pieces out.

Pipeline (run in this order, from this folder):

1. **Source** — paste the changelog entry and any related entries into `sources/`.
   Also save a summary of the current help article there.
2. **Fact card** — write `fact-card.md` from `sources/` only. Every fact gets a
   source and a status: `confirmed` (stated in the help article or product) or
   `check` (only in the changelog, or sources disagree). Nothing else is a fact.
3. **Generate** — from `fact-card.md` + `rules.md`, write:
   - `outputs/article-update.md` — changes to the existing help article
   - `outputs/tour-script.md` — in-article how-to tour, one step per UI element
   - `outputs/onboarding-email.md` — one block for the onboarding email
4. **Check** — go through `rules.md` rule by rule against each output and record
   the result in `outputs/rule-check.md`. If a rule produces a wrong or harmful
   result, don't quietly work around it: fix the rule and log it in
   `rules-changelog.md` (before, after, the case that broke it).

Prompt to rerun with a new entry:

> Read CLAUDE.md. New entry is in sources/. Rebuild the fact card and all three
> outputs, then run the rule check.
