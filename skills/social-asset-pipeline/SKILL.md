---
name: Social Asset Pipeline
description: Build the batch visual-asset production system for an automated social operation — a locked format set with exact dimensions, brand constants as declared inputs, a one-deliberate-risk composition rule, programmatic SVG-to-PNG rendering, and a staged-media-first rule that checks the scheduler before generating anything new. Use when someone asks "set up our social image pipeline", "produce this week's post images", "batch-generate assets for the queue", or "systematize our social visuals". Do NOT use for one-off OG images or quote cards — use social-image-designer; for captions and copy, use caption/thread skills; for defining the brand palette and type itself, use brand-guidelines or color/typography system skills.
---

# Social Asset Pipeline

Recurring social assets fail two ways: drift (every batch looks different) and waste (regenerating what already exists). This skill prevents both. The output is a repeatable production run, not a single image.

## Brand constants — declared once, then frozen

Collect these as explicit parameters before producing anything. They live in ASSETS.md and every batch cites them:

- **Palette:** background, ink/foreground, one accent, one accent-dark. Four colors. More is a per-batch decision you should refuse.
- **Typography:** one display face for headlines (heavy weights), one monospace for labels, stats, and metadata. Exactly two families.
- **Signature devices:** two or three recurring visual moves that make the system recognizable (a rule/divider motif, an oversized low-opacity ghost glyph, a texture). Name them.
- **Logo rules:** where the mark may appear, and the sourcing rule for any third-party logo — only from that company's own official open-licensed assets, framed as "sourced from, not endorsed by," never redrawn from memory. A co-brand lockup is reserved for formal partnerships.

## The format set — locked dimensions

Support exactly these six, and render nothing off-spec:

| Format | Size | Use |
|---|---|---|
| square | 1080×1080 | feed posts |
| portrait | 1080×1350 | feed, higher real estate |
| landscape | 1200×675 | X/LinkedIn link posts |
| vertical | 1080×1920 | stories/reels |
| carousel | 1080×1350 ×N | multi-slide |
| hero/OG | 1200×630 | link previews, share cards |

## Composition rule: one deliberate risk

Every asset gets exactly one bold graphic move — an oversized glyph, a hard diagonal crop, an aggressive crop of the headline. Never stack signature devices on one asset; two risks read as noise, zero reads as template. Consistency across the batch is what makes the system feel like a system.

## Production workflow

**1. Check staged media first.** Query the scheduler for already-uploaded media before generating. Regenerating staged assets wastes the run and creates near-duplicate variants. This check is mandatory, first, every run.

**2. Compose as SVG, render programmatically.** Build assets as SVG with the brand constants inlined, rasterize with a headless renderer (e.g. cairosvg). Instantiate variable fonts to static weights first (fonttools) — headless renderers ignore variable axes. Pass an explicit background color when rendering dark variants; transparent-default renderers silently produce unusable previews.

**3. Name deterministically.** `<campaign>_<slot-or-date>_<format>.png`. The scheduler's media library becomes searchable only if names are boring.

**4. Stage to the scheduler.** Upload the batch. If STACK.md says attach-to-draft is a manual boundary, end the run with an explicit handoff list: which file attaches to which scheduled draft, in order.

**5. Record the batch in ASSETS.md** — date, files produced, files staged, manual attachments pending.

## Quality bar

Any two assets from different batches, seen side by side, read as the same brand. Every render came from the constants block, not from per-asset judgment. The run ends with zero unstated manual steps.

## What not to do

Do not invent a new format size because a platform "recommends" it — extend the locked set deliberately or not at all. Do not generate before checking staged media. Do not stack two signature devices because one asset "needed more."
