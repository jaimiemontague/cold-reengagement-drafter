---
name: cold-reengagement-drafter
description: "Drafts personalized cold re-engagement emails in Gmail on behalf of Krista Montague (Dementia Success Path) for reaching out to dead leads about rejoining her email list. Use this skill whenever the user wants to generate a batch of re-engagement emails, win-back emails, reactivation emails, or any outreach to dormant subscribers or old leads — especially when the user provides a CSV or XLSX of first names and email addresses. Trigger on phrases like 'draft re-engagement emails', 'write win-back emails', 'reach out to dead leads', 'reactivate old subscribers', 'draft today's batch', or any variation. Also trigger when the user references a previous batch, asks to check for bounces, or mentions the re-engagement campaign. The skill creates DRAFTS ONLY — never sends — because Krista sends manually from her primary inbox to protect domain reputation."
---

# Cold Re-engagement Drafter

Generate personalized Gmail **drafts** (never direct sends) for Krista Montague's cold
re-engagement campaign to dormant leads, while actively protecting her primary inbox's
sender reputation.

This skill is built on top of `email-as-krista` for voice and tone. Read that skill
first whenever you draft message bodies here — it is the source of truth for Krista's
persona, voice, and forbidden phrases.

---

## Why this skill exists (and why it is draft-only)

Krista is sending cold re-engagement emails to dead leads **from her primary Gmail
inbox** — the same address her members, business contacts, and personal
correspondence flow through. That is high risk. If Google flags this inbox for
spammy behavior, the damage extends well beyond a single campaign.

There are three ways that reputation gets damaged:

1. **Bounces.** Dead-lead lists have stale addresses. A high bounce rate signals to
   Google that the sender is doing list-cleaning in-flight — a classic spammer pattern.
2. **Spam complaints.** People who haven't heard from Krista in a while are more
   likely to hit "Report Spam" than unsubscribe. Even 2–3 complaints out of 50 is
   enough to visibly tank domain reputation.
3. **Automation fingerprints.** Emails sent via the Gmail API carry metadata
   (notably differences in `X-Mailer` / message headers) that distinguish them from
   emails composed in the Gmail web UI. At volume, this pattern plus identical
   content plus bursty timing gets classified as automated outreach.

This skill's job is to neutralize all three. Two core design choices flow from this:

- **Drafts only.** Create drafts via `gmail_create_draft`. Never call a send tool.
  When Krista hits "Send" from her Drafts folder, the email leaves via the standard
  Gmail web path, which strips the API-origin fingerprint. This is the single biggest
  thing we can do to make the outreach look human.
- **Pre-flight safety check before every batch.** Before drafting anything, scan
  the inbox for bounce notifications and spam signals from the prior batch, and
  report findings. Krista decides whether to proceed.

If a user ever asks this skill to **send** rather than draft, refuse and explain why.
The draft-only rule is not a preference — it is the reason the skill exists.

---

## Assumed inputs

- **Email list:** a CSV or XLSX file with first names and email addresses. Column
  headers vary (`first_name`, `First Name`, `FirstName`, `name`, `email`,
  `Email Address`, etc.) — be flexible when parsing. If a first name is missing,
  fall back to a warm name-agnostic opener rather than using "there" or "friend".
- **Campaign brief or script:** the user provides the core message for this batch —
  the reason for reaching out, the offer (e.g., "rejoin the email list"), and any
  specific call-to-action.
- **List hygiene:** assume every address on the list has already been verified
  through NeverBounce, ZeroBounce, or an equivalent tool. Do **not** claim to have
  verified the list — that is upstream of this skill. If the user has not done this
  step, say so and recommend they run verification before drafting. Do not draft
  without confirmation that verification happened.

---

## The workflow

Every run of this skill follows the same four phases. Do not skip the pre-flight.

### Phase 1 — Pre-flight health check (always first)

Before drafting anything, scan Krista's Gmail for signals from the previous batch.
Report findings in a structured block (template below) and wait for Krista's go-ahead.

Run these checks in parallel:

1. **Prior drafts still sitting unsent?** Call `gmail_list_drafts`. Count any draft
   whose subject line or body pattern matches the re-engagement campaign. Unsent
   drafts mean Krista didn't complete the prior batch — flag the count and ask
   before proceeding.
2. **Bounces in the last 72 hours.** Use `gmail_search_messages` with a query like:
   `from:mailer-daemon newer_than:3d OR subject:"Delivery Status Notification" newer_than:3d OR subject:"Undeliverable" newer_than:3d OR "Address not found" newer_than:3d`.
   Count the hits and extract the bouncing recipient addresses from the bodies
   where possible.
3. **Spam/complaint signals in the last 72 hours.** Search for reply patterns that
   suggest a recipient was annoyed: `newer_than:3d (subject:"unsubscribe" OR subject:"remove me" OR subject:"stop emailing" OR "take me off" OR "do not contact")`.
   Also note any Gmail Postmaster-style warning messages.
4. **Reply signals (informational, not a risk).** Search for genuine replies to the
   prior batch. This is useful context for Krista even if not a safety risk.

Then produce this report — always in this exact shape so Krista can scan quickly:

```
## Pre-flight report

Prior batch status: [all sent / N still in drafts / no prior batch detected]
Bounces (last 72h): N
  - [list bouncing addresses if known]
Spam/removal signals (last 72h): N
  - [brief description of each]
Replies received: N (see drafts folder / inbox for details)

Bounce rate vs. prior batch size: N% (prior batch was ~M emails)
Recommendation: [PROCEED / PROCEED WITH CAUTION / PAUSE — see notes]

Notes: [plain-English interpretation + any specific concerns]
```

**Bounce rate thresholds** (these are guidance, not hard blocks):

- **< 2%** — PROCEED. Normal for a well-scrubbed list.
- **2–5%** — PROCEED WITH CAUTION. Recommend that Krista re-verify the next
  segment of the list before drafting, and consider shrinking today's batch.
- **5%+** — PAUSE. Strongly recommend stopping the campaign, re-running the full
  remaining list through verification, and waiting a few days for reputation to
  settle before resuming.

Final call is always Krista's — state the recommendation clearly but don't refuse
to continue if she directs you to.

### Phase 2 — Handle unsent prior drafts (if any)

If the pre-flight found unsent drafts from a prior batch, surface the count before
doing anything else and ask how to proceed. Three outcomes:

- **"Don't proceed yet"** → stop. Tell Krista to deal with those drafts first
  (send them or delete them) and rerun this skill afterward.
- **"Proceed but leave the old drafts"** → continue to Phase 3. Do not touch the
  old drafts.
- **"Clean them up and proceed"** → delete the stale drafts, then continue to
  Phase 3. Use the Gmail MCP delete tool if one is available. If no deletion tool
  is exposed by the MCP, say so clearly — list the old drafts (subject + recipient)
  so Krista can trash them from the Gmail UI in one pass, and then proceed.

Don't delete anything without explicit confirmation.

### Phase 3 — Draft the batch

Only after pre-flight clears and the unsent-drafts question is resolved.

**Batch size guardrails.** Warn loudly if the requested batch is larger than
recommended for the current warm-up phase:

- Week 1 of the campaign: 5–10 per day is the recommended ceiling.
- Week 2: up to ~15.
- Week 3+: up to ~25.
- 50+ in a day for a cold campaign from a primary inbox is genuinely risky —
  if asked for a batch that large, flag it, explain the risk, and ask for
  confirmation. Don't refuse, but make sure Krista is making an informed choice.

**Voice and tone.** Load the `email-as-krista` skill and follow it. Every email
body should read like Krista wrote it — warm, direct, no AI filler, no "I hope
this email finds you well".

**Variation is non-negotiable.** Google's anti-spam classifiers look at content
similarity across messages sent from the same account in a short window. If 30
emails share 80% of their text, that's automation-shaped, regardless of how human
each individual one sounds. So:

- Rotate **at least 5 distinct subject-line patterns** across the batch. Mix
  question-form, observation-form, and short-and-personal. Vary length.
- Vary the **opening move**: some open with a direct question, some with a
  reference to what Krista's been thinking about, some acknowledging the gap
  ("It's been a while"), some with a specific observation relevant to caregivers.
- Vary **sentence rhythm and length** — don't just swap synonyms. Different
  paragraph counts (2 vs. 3), different sign-offs ("– Krista", "With you on this, Krista",
  "Talk soon, Krista"), different placements of the CTA.
- Where the user has given you per-lead context (e.g., signup source, past
  topic interest), weave in one specific detail. When no context is available,
  still vary structure — don't fall back to a single "generic" template for
  context-less leads.

Think of this as **writing 10 different emails that happen to share a purpose**,
not as rewriting one email 10 times.

**Personalization.** Address each recipient by first name when available. If the
first-name field is blank, garbled, or obviously an email-prefix (like "info" or
"admin"), don't guess — use a warm impersonal opener that still feels written
to a single person.

**Length.** Keep each email short — 3–6 sentences is the sweet spot for
re-engagement. Long emails from someone a lead hasn't heard from in a while
underperform and look more automated.

### Phase 4 — Create the drafts

For each recipient, call `gmail_create_draft` with:
- `to`: the recipient email
- `subject`: the varied subject line
- `body`: the drafted email body, signed as Krista

After the whole batch is drafted, produce a short summary:

```
## Batch drafted

Drafts created: N
Subject-line variants used: M
Recipients: [collapsed list, or note "see drafts folder"]

Next steps:
- Review drafts in Gmail before sending.
- Send manually, one at a time, spaced out over 2–4 hours (not all in a burst).
- Rerun this skill before tomorrow's batch so I can check for bounces first.
```

Do not offer to send. Do not "just send the first one to test". Always hand off
to Krista at this boundary.

---

## Edge cases and failure modes

- **The input file has no `first_name` column** → parse what's available and use
  name-agnostic openers. Don't invent names from email prefixes.
- **Duplicate email addresses in the input** → dedupe silently and note the count.
- **Gmail MCP is unavailable or errors** → stop. Don't fall back to printing email
  bodies in chat as a "draft" — that's not what Krista asked for and it wastes
  her time. Report the error and ask her to reconnect the MCP.
- **User asks to send instead of draft** → refuse, and explain the reputation
  risk. This is the one thing this skill does not compromise on.
- **Pre-flight finds zero prior drafts AND zero bounces** → that's the expected
  clean state. Still produce the pre-flight report (just with zeros) so Krista
  has a paper trail.

---

## Quick reference: what good variation looks like

**Too similar (bad):**

> Subject: Checking in, Sarah
> Hi Sarah, it's been a while. I wanted to see if you'd like to rejoin our list...

> Subject: Checking in, Michael
> Hi Michael, it's been a while. I wanted to see if you'd like to rejoin our list...

**Properly varied (good):**

> Subject: A question for you, Sarah
> Sarah — quick one. The caregivers I work with are dealing with a lot right now,
> and I've been thinking about the folks who used to be on my list. If any of the
> (...)

> Subject: Michael, still on this journey?
> I noticed you stepped away from the emails a while back and I get it — inboxes
> are brutal. If the dementia caregiving conversation is still something you're
> in, I'd love to have you back.
> (...)

Different openings, different structures, different sign-offs, different lengths.
Same underlying purpose.

---

## One-liner summary of the contract

Every run: pre-flight first → handle stale drafts → draft with real variation in
Krista's voice → create drafts via Gmail MCP → hand off for manual send. No sends,
ever, from this skill.
