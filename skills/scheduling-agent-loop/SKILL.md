---
name: Scheduling Agent Loop
description: Run the recurring maintenance pass that keeps an automated social queue healthy — audit scheduled drafts for stale content, check staged media, fill the queue to its depth target, verify recent publishes against known API inconsistencies, and report every manual action needed. Use when someone says "run the social queue check", "fill the queue", "is next week's social covered", or wants a recurring/scheduled social posting agent. Do NOT use for first-time setup — use social-stack-bootstrap; for changing slot times or depth targets, use posting-cadence-designer; for producing the images themselves, use social-asset-pipeline.
---

# Scheduling Agent Loop

This is the run that makes the operation "automated." It executes against STACK.md, CADENCE.md, and ASSETS.md as ground truth and never re-litigates them. Designed to run on a schedule (e.g. every 2–3 days) or on demand. Order matters — audits run before anything new is created.

## The loop, in order

**1. Audit scheduled drafts for staleness.** List everything currently scheduled (remember CADENCE.md's tooling blind spots — manually scheduled slots may not appear in queue endpoints; check drafts by status too). Read each draft against current reality: product names, client names, prices, dates, feature claims, links. Content written two weeks ago and scheduled forward is the most common silent failure in automated social — it ships confidently wrong. Flag every stale draft with its scheduled send date and what is wrong. If editing scheduled drafts is a manual boundary in STACK.md, do not delete-and-recreate without explicit authorization — report for human correction, ranked by soonest send date.

**2. Check staged media.** Inventory uploaded-but-unattached media before generating anything. Match staged files to upcoming slots first.

**3. Measure queue depth.** Days of coverage per channel against CADENCE.md's target. Count manually scheduled slots the queue tools cannot see. Report per-channel: covered through <date>, target <date>.

**4. Fill the gap.** For each unfilled slot inside the target window: draft content appropriate to the slot's weight, attach staged media (or invoke social-asset-pipeline if none fits), schedule via the scheduler's working tools. Respect STACK.md's manual boundaries — anything requiring a UI step goes on the handoff list, never silently skipped.

**5. Verify recent publishes.** For posts past their send time: confirm actually-published state. Do not trust a single field — check for the known inconsistency classes recorded in STACK.md (e.g. a published URL present while the published-at timestamp is missing). Anything ambiguous gets flagged for one-time manual verification rather than assumed published or re-posted — re-posting on a false negative is worse than a missed slot.

**6. Report.** End every run with a structured summary:

```
## Queue report — <date>
Scheduled this run: <n> posts (<channels, dates>)
Stale drafts needing correction: <draft, send date, issue> — ranked by urgency
Manual actions required: <ordered handoff list>
Publish verification: <ok / flagged items>
Queue depth: <per channel, vs target>
```

The report's "manual actions" section is the contract with the human. It must be complete enough that they can clear it in one sitting without investigating anything.

## Quality bar

Nothing scheduled without a slot in CADENCE.md. Nothing generated while matching staged media existed. No stale draft passes unflagged inside the target window. Every capability gap surfaced as a manual action, never absorbed silently.

## What not to do

Do not create content outside the loop's fill step. Do not fix cadence or stack problems inline — flag them and route to the owning skill. Do not mark the run complete while any scheduled draft you know to be wrong is still queued and unreported.
