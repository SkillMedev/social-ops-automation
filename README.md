# Social Ops Automation

**The run-it layer for product social marketing.** Five Claude Agent Skills that turn a scheduler and a brand system into a self-running posting operation.

Most social marketing skills help you *write* — captions, calendars, threads, strategy. This pack covers what happens after the writing: connecting and probing scheduler tooling, designing a cadence agents can execute, batch-producing on-brand assets, running the recurring queue-maintenance loop, and migrating platforms without dropping a post.

Born from running a real five-channel automated operation (X, LinkedIn, Threads, Instagram, Reddit) through a live scheduler migration. Fully generalized: your scheduler, channels, palette, typefaces, and cadence are inputs.

## The skills

| Skill | What it does |
|---|---|
| [social-stack-bootstrap](skills/social-stack-bootstrap/SKILL.md) | Connect a scheduler, probe every tool with real calls, produce a working/broken/manual capability map (STACK.md) |
| [posting-cadence-designer](skills/posting-cadence-designer/SKILL.md) | Slots, timezone anchor, auto-fill vs manual slot types and their tooling blind spots, queue-depth targets (CADENCE.md) |
| [social-asset-pipeline](skills/social-asset-pipeline/SKILL.md) | Locked format set, brand constants as inputs, one-deliberate-risk composition, SVG→PNG batch rendering, staged-media-first |
| [scheduling-agent-loop](skills/scheduling-agent-loop/SKILL.md) | The recurring run: stale-draft audit, staged-media check, queue fill, publish verification, manual-action report |
| [platform-cutover](skills/platform-cutover/SKILL.md) | Scheduler migration: overlap window, channel ownership table, last-draft mapping, dated cutover, explicit decommission |

## How they compose

```
social-stack-bootstrap ──► STACK.md ─┐
posting-cadence-designer ► CADENCE.md ─┼──► scheduling-agent-loop (recurring)
social-asset-pipeline ───► ASSETS.md ─┘
platform-cutover ────────► TAKEOVER.md (when migrating)
```

Each skill produces a ground-truth document the others cite. The agent loop runs on a schedule and ends every run with a manual-action report — the contract between the automation and the human.

## Principles baked in

- **Probe, don't trust.** Every scheduler tool is tested with a real call before anything is built on it.
- **Manual boundaries are documented, never absorbed.** If no tool exists for a step, it's a named human step.
- **Stale scheduled content is the #1 silent failure.** Drafts are audited against current reality before every send window.
- **Verify publishes against known API inconsistency classes** — one field is never proof.
- **One deliberate graphic risk per asset.** Consistency is what makes a system a system.

## Install

Via [Skill Me](https://skillme.dev): install the **Social Ops Automation** pack, or install skills individually.

## License

MIT — see [LICENSE](LICENSE).
