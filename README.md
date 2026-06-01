# cold-reengagement-drafter — deliverability-aware win-back drafter (Claude Agent Skill)

A production [Claude](https://claude.com) **Agent Skill** that generates personalized Gmail
**drafts** (never sends) to re-engage dormant leads.

The interesting part is the reasoning: it is draft-only *by design* to protect sender
reputation, runs a pre-flight bounce/spam check before each batch, and deliberately avoids the
automation fingerprints that get inboxes flagged. It's a study in building an automation that
understands and guards against its own risks.

This is one of three skills shared as work samples. A "skill" is a structured instruction
package — a `SKILL.md` plus reference files — that teaches an AI agent to perform a real
business task reliably and safely.

## What's in here
- `SKILL.md` — the skill definition: why it's draft-only, the deliverability guardrails,
  the pre-flight checks, and the batch workflow

> **Note:** this skill is designed to sit on top of a separate `email-as-krista` voice/tone
> skill (the source of truth for persona and forbidden phrases), which is not included in this
> work-sample set.

## What this demonstrates
- Designing an automation around its own risk model (sender reputation / deliverability)
- Safe defaults and human-in-the-loop checkpoints (drafts only — a human sends manually)
- Pre-flight validation (bounce/spam checks) before any batch runs

## A note on the sample data
Any contact data referenced is illustrative only. Dementia Success Path's own branding is kept
intentionally; no real lead records are included.

---
*Author: Krista Montague — [Dementia Success Path](https://dementiasuccesspath.com)*
