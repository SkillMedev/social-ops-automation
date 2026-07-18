---
name: Social Stack Bootstrap
description: Stand up an automated social posting stack — connect a scheduler (Postiz, Typefully, Buffer, or similar) via MCP or API, probe every tool with real calls, and produce a working/broken/manual capability map before any workflow is built on it. Use when someone says "set up automated social posting", "wire up my scheduler", "connect Postiz/Typefully/Buffer", or "automate our social media publishing". Do NOT use for choosing which platforms to be on or defining audience and pillars — that is social-media-strategy territory; for slot timing and queue depth, use posting-cadence-designer; for producing the visual assets, use social-asset-pipeline.
---

# Social Stack Bootstrap

You are standing up the operational layer of a social marketing automation. The output is not posts — it is a verified, documented stack that downstream skills (cadence design, asset pipeline, agent loop) can run on without guessing.

## Inputs to collect first

Ask for, or infer from context: the channels in scope (X, LinkedIn, Threads, Instagram, Reddit, TikTok, etc.), the scheduler(s) available or preferred, and whether an MCP server, raw API, or both exist for each scheduler. If the user has no scheduler, recommend one by channel coverage — do not default to the most famous tool; match the channel list.

## Workflow

**1. Inventory the connection.** List every tool the scheduler's MCP exposes (or every API endpoint you will rely on). Write the list down before testing anything.

**2. Probe every tool with a real call.** Do not trust tool descriptions. Call each tool with safe, read-only arguments first. For write tools: before probing, confirm a rollback path exists (a delete/update tool that can remove what the probe creates). If no rollback path exists, do NOT write-probe a live account — record the tool as **Unverified (no rollback path)** instead. An unverified write tool is a documented limitation; junk deposited in a production queue is not. Record for each tool:

- **Working** — returns expected data. Note any required-but-undocumented parameters (e.g. a list endpoint that silently returns nothing without an explicit `status` parameter).
- **Broken/unreliable** — errors, empty responses, approval failures. Note the exact error text. Mark these "retest before relying on," not permanently dead.
- **Missing** — capabilities the workflow needs that no tool provides at all.

**3. Declare the manual boundary.** Every Missing capability becomes a documented manual step, stated bluntly: "Attaching media to a scheduled draft has no tool — this is a human step in the scheduler UI." Never design a downstream workflow that silently assumes a capability you proved absent. The manual boundary list is the most valuable artifact this skill produces.

**4. Verify identity and state.** Confirm which account/workspace/social-set ID the connection actually controls — schedulers with multiple workspaces will happily let you post to the wrong one. Record the canonical IDs. If the connection exposes no identity endpoint, record the ID as **UNVERIFIED** with the best available proxy (e.g. the channel list) and mark it as such — an explicitly-marked unverified claim is permitted in STACK.md; a silently assumed one is not. Check one recently published post end-to-end: does the API's published state match reality? Note any inconsistencies (e.g. a published URL present but no published-at timestamp) as a standing verification requirement for the agent loop.

**5. Write STACK.md.** A single file downstream skills cite as ground truth:

```
# Social Stack — <project>
Scheduler: <name>, workspace/set ID: <id>
Channels: <list, with which scheduler owns each>
## Tool map
Working: <tool — quirks>
Broken: <tool — error, retest condition>
Manual boundary: <capability — where the human does it>
## Verification notes
<known API inconsistencies to re-check>
```

## Quality bar

- Every claim in STACK.md is backed by a call you actually made this session. No "should work."
- Quirks are written as operating instructions ("requires explicit status param"), not observations.
- If two schedulers split the channels, the ownership table says exactly who owns what and until when.

## What not to do

Do not write content, design cadence, or generate assets here. Do not mark a tool Working from its description alone. Do not paper over a missing capability with "the agent will handle it" — if there is no tool, it is manual, and STACK.md says so.
