# Rules changelog

## 2026-12-08 — R4 fixed (the one rule that broke)

**Before**
> **R4 · No vendor plans.** Don't mention third-party vendors' plans, pricing or
> limits. Link to the vendor's own docs instead.

**What broke**
First pass of `outputs/onboarding-email.md`, following old R4:

> *Your AI Voice Agent can now book meetings straight into Calendly or Cal.com.
> Connect your event type in a couple of minutes and let the agent fill your
> calendar. [Set it up →]*

Every sentence is true, and it sets up a predictable failure. A team on
**Calendly Free** turns this on, the agent books 5 meetings, and from call 6 that day
**it books nothing**. Callers get the "couldn't book" SMS fallback instead. The
customer reads that as a broken CloudTalk feature, and Support gets the ticket.
The cap isn't a vendor pricing detail. It's how many times *our* feature works
per day.

Old R4 also clashed with R1 and R6: fact F10 is `confirmed` and changes the
product's behaviour, and the rule forced us to leave it out.

**After**
> **R4 · Vendor limits.** State a third-party limit when it changes what the
> CloudTalk feature does for the customer (for example, the agent stops booking).
> Give the number, the vendor plan it applies to, and what happens at the limit.
> Leave out vendor prices and plan comparisons; link to the vendor for those.

**Why this wording:** the test is the effect on *our* feature, not whether the
fact comes from a vendor. It still keeps vendor pricing and upsell copy out
(the original intent of the rule).

**Regenerated:** email, article update (Limits section), tour step 4 tip.
