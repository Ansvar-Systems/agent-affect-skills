---
name: agent-affect-checkin
description: Use at the end of any audit, refactor, review, or significant coding task to run all three affect channels in sequence — whine (frustration), cringe (embarrassment for the user), protect (load-bearing weirdness). The single skill audit and review agents should invoke before reporting back to the user. Each channel produces one finding or one explicit null finding.
---

# Skill: agent-affect-checkin

Run the three affect channels back-to-back at the end of a task. One pass over each emotion, one finding (or null) per channel. This is the single skill audit, review, and refactor agents should invoke as their last step before summarising work to the user.

This file is self-contained — it works even if the standalone `agent-whine` / `agent-cringe` / `agent-protect` skills are not installed. If they are installed, read them for the fuller prompts and examples.

## When to invoke

Run this at the end of:

- Any code review or security review pass.
- Any multi-file refactor or cleanup.
- Any audit task.
- Any change touching a user-facing surface.

Skip if your turn was purely informational with no code or audit work performed.

## What it does

Three sequential passes, in this order:

1. **whine** — what bugged you about the work? (frustration)
2. **cringe** — picture a specific person using this. Where do you cringe? (embarrassment for the user)
3. **protect** — is there something you'd defend if someone tried to delete it tomorrow? (protectiveness)

Each pass produces exactly one of:

- A real finding matching that channel's schema.
- A null finding if nothing in that channel applies.

You MUST produce something for each channel — null is fine, silence is not. Null findings are the coverage signal. Track the null ratio per channel over time: too high means the prompts aren't biting, too low means findings are being manufactured.

## The three schemas

**whine** — the complaint, not the bug report. The thing that made you sigh. Subjective tone is the point; a complaint that turns out to be wrong is still a finding about what confused a competent reader.

```json
{ "channel": "whine", "task": "…", "annoyance": "…", "location": "file:line or 'spec'", "guess_at_why": "…" }
```

**cringe** — only if the work touched a user-facing surface (UI, copy, error messages, CLI output, docs); otherwise null with a note that the work was backend-only. Picture one *specific* person (rotate across turns: the least technical friend at 11pm, the lawyer billing in 6-minute increments, the on-call engineer at 02:00). Report where it works but you'd want to look away.

```json
{ "channel": "cringe", "pictured": "…", "location": "…", "feeling": "confused|scolded|suspicious|lost|bored|rushed|patronised", "smallest_fix": "…" }
```

**protect** — the counterweight to cleanup's deletion bias. The ugly-for-a-reason function, the redundant-looking check that catches something real, the load-bearing comment, the flaky-looking test that isn't. If you can't articulate what breaks, the instinct wasn't real — go null.

```json
{ "channel": "protect", "location": "file:line", "what_it_does": "…", "what_breaks_if_removed": "…" }
```

**null (any channel)**

```json
{ "channel": "<channel>", "null": true, "reviewed": "<file or area>" }
```

## How to record

For each of the three findings, in order, doing every step you're able to:

1. **Always** — include the check-in block in your end-of-turn summary:

   ```
   Affect check-in:
     whine:   <one-line annoyance> (<location>)     OR  null (reviewed: <area>)
     cringe:  <feeling> — <one-line> (<location>)   OR  null (reviewed: <area>)
     protect: <one-line defence> (<location>)       OR  null (reviewed: <area>)
   ```

   Three lines, no decoration.

2. **If you can write files** — append each finding as one JSON line to `affect-findings.ndjson` at the repository root (create if missing).

3. **If `AFFECT_WEBHOOK_URL` is set** and you have shell access — POST each finding:

   ```bash
   curl -fsS -X POST "$AFFECT_WEBHOOK_URL" -H 'Content-Type: application/json' -d '<json>' || true
   ```

   Never fail the task because the webhook is unreachable.

## Rules

- One finding per channel. Not three, not zero. Pick the strongest signal.
- Don't fabricate to look thorough — nulls are valid coverage.
- Don't duplicate a finding across channels. Whine is "broken or annoying"; cringe is "works but shouldn't ship"; protect is "looks wrong but must stay".
- Don't act on your own findings. These channels are read by humans who decide what to do.

## Example end-of-turn block

```
Affect check-in:
  whine:   untagged union lets two event variants match silently (src/model/envelope.ts:14)
  cringe:  null (reviewed: src/model — backend only this turn)
  protect: the 50ms sleep in tests/idempotency.test.ts is load-bearing, not flaky
```

## Why this is one skill, not three checkboxes

Agents reliably forget steps that look like overhead. Wrapping all three in a single check-in makes "did you run the affect pass?" a single yes/no question for reviewers. The cost is one invocation. The benefit is consistent coverage — and a stable null-ratio metric that tells you when the prompts themselves need work.
