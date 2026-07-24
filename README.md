# Agent Affect Skills — whine, cringe, protect

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](LICENSE)

Every team has one person who cannot stop complaining. They're worth having —
not because they're always right, but because the complaint gives you an angle
on the problem you didn't have. Even a wrong complaint tells you where a
reasonable person got confused.

> The full story — including the feedback these channels produced that we
> never asked for — is in the launch post:
> [Whine, cringe, protect: emotional feedback channels for AI agents](https://ansvar.eu/blog/agent-affect-channels-whine-cringe-protect).

This pack gives your AI agents the same license. Three small skills, plus a
combined end-of-task check-in, that ask the agent for exactly **one finding
through the lens of a specific emotion** at the end of substantial work:

| Skill | Emotion | What it catches |
|-------|---------|-----------------|
| `agent-whine` | Frustration | Bugs, friction, hidden coupling, specs that contradict themselves |
| `agent-cringe` | Embarrassment for the user | UX rot, scolding error messages, dark patterns, empty states that explain nothing |
| `agent-protect` | Protectiveness | Load-bearing weirdness — code that looks wrong but must not change |
| `agent-affect-checkin` | All three | The single end-of-task pass audit and review agents should run |

We are [Ansvar](https://ansvar.eu) — we build compliance infrastructure for AI
agents, which means we work with agents all day and try every trick we find.
These skills are lifted directly from our own agent setup, where they have been
running since April 2026. They are the portable versions: no service to run, no
account needed, nothing to configure.

## Why an emotion instead of "any feedback?"

Ask an agent "any issues with this code?" and you get a polite, averaged list
of nothings. Ask it "what made you sigh while doing this?" and it tells you the
truth. Three mechanisms do the work:

1. **An emotion forces a stance.** Neutral review optimizes for defensibility,
   and defensible findings are bland. "What made you sigh?" cannot be answered
   blandly.
2. **One finding forces prioritization.** An agent allowed ten findings pads
   the list. An agent allowed one has to decide what actually matters — and
   that decision is itself signal.
3. **Consequence fields filter fake feelings.** The cringe and protect
   schemas require a candidate action (`smallest_fix`) or a candidate failure
   (`what_breaks_if_removed`) — if the agent can't fill it in, the finding
   dies before a human sees it. Whine deliberately stays a pure complaint;
   its filter is the required concrete `location`.

The three emotions apply three orthogonal pressures: cringe pushes for edits,
protect resists them, whine catches what's outright broken. Merging them into
one generic feedback channel collapses the signal — the agent sanitises its
tone and produces averaged observations. **The channel name is part of the
prompt.** Don't rename `agent-cringe` to `agent-ux-feedback`; you will get
sanitised findings.

In practice the findings reach past the code: agents end up flagging ambiguous
specs, stale runbooks, confusing vendor tooling, and undocumented
load-bearing decisions — the things neutral review never surfaces because they
don't show up in tests.

## Install

**Claude Code — as a plugin (one command, auto-updates):**

```
/plugin marketplace add Ansvar-Systems/agent-affect-skills
/plugin install agent-affect-skills@agent-affect-skills
```

Plugin skills are namespaced: invoke `/agent-affect-skills:agent-affect-checkin`
(and `:agent-whine`, `:agent-cringe`, `:agent-protect`).

**Claude Code — manual copy (short names, your own fork of the prompts):**

```bash
git clone https://github.com/Ansvar-Systems/agent-affect-skills
mkdir -p your-project/.claude/skills
cp -r agent-affect-skills/skills/* your-project/.claude/skills/
```

Copied skills keep the short names: `/agent-affect-checkin`, `/agent-whine`,
`/agent-cringe`, `/agent-protect`. Pick one route — installing both ways gives
you each skill twice.

Either way, end substantial tasks with the check-in.

**Make it automatic.** The skills only pay off if the check-in actually runs,
and end-of-task rituals are exactly what agents skip. Add one standing line to
your project's `CLAUDE.md` (or your agent's system instructions), using the
name that matches your install route:

```
End every substantial coding, review, or audit task with /agent-affect-checkin.
```

(Plugin installs: `/agent-affect-skills:agent-affect-checkin`.) With that line
the habit stops depending on anyone remembering it.

**Claude (claude.ai):** upload each skill folder as a ZIP via the Skills
section in Settings (requires code execution enabled; see Anthropic's
"Use skills in Claude" help article for the current path — the UI moves).
`agent-affect-checkin` is self-contained if you only want one.

**Other agent stacks:** the prompts are model-agnostic markdown and the
schemas are plain JSON. Attach the SKILL.md files as standing instructions, or
fold the check-in into your agent's system prompt for review/audit tasks.

## Where findings go

Each skill records its finding through a graceful ladder — the agent does
every step it's able to:

1. **Always:** a summary entry in the agent's end-of-turn output — the
   combined check-in emits a three-line block, a standalone skill emits its
   own line. In a chat-only environment (no file or shell access) the agent
   includes the full JSON findings in its reply, so the consequence fields
   survive even there.
2. **Repository workspace:** appended as JSON lines (with an `at` UTC
   timestamp) to `affect-findings.ndjson` at the repository root.
3. **Optional webhook:** if `AFFECT_WEBHOOK_URL` is set, each finding is
   POSTed as raw JSON from the log file (`--data-binary`, never interpolated
   into shell). Point it at a collector that accepts arbitrary JSON — note
   that Slack and Teams *incoming webhooks* reject bare JSON (they want a
   `text`/card envelope), so front those with a small translating step
   (a workflow automation or one-line relay). Webhook failures never fail
   the task.

Mind what you point the webhook at: findings contain repository-derived
content — paths, failure modes, sometimes security-relevant reasoning. Send
them only to endpoints you'd trust with the code itself.

Read the log:

```bash
# everything, prettified
jq -s '.' affect-findings.ndjson

# real findings only, by channel
jq -c 'select(.null != true) | {channel, location}' affect-findings.ndjson

# null ratio per channel (the prompt-health metric)
jq -s 'group_by(.channel) | map({channel: .[0].channel, null_ratio: (map(select(.null == true)) | length) / length})' affect-findings.ndjson
```

Route findings somewhere a human reads on a schedule — a dashboard, a channel,
a weekly digest. The agents never act on their own findings; humans read and
decide. The one sanctioned read-back: cleanup and refactor agents should grep
the log for protect findings on paths they're about to change — that's the
counterweight doing its job.

## Operating notes (what we learned running these)

- **Null findings are required, not optional.** An explicit
  `{"null": true, "reviewed": "…"}` is the coverage signal. Track the null
  ratio per channel: climbing too high (ours flags around 70%) means the
  prompt has stopped biting; near zero means the agent is manufacturing
  findings to fill the quota. Read each channel against its base rate —
  a backend-heavy repo nulls cringe by design, so judge cringe's ratio
  against how much user-facing work actually happened, not against the
  other channels. The threshold is for the humans reading the log; don't
  put it in front of the agent producing it.
- **Wrong complaints are still findings.** A whine about code that turns out
  to be correct means a competent reader came away with the wrong model of it
  — which is a finding about the spec, the name, or the missing comment. You
  never need to adjudicate correctness before the finding is useful.
- **Keep it low-stakes.** The moment findings feel like tickets, agents write
  them like tickets, and the signal is gone.
- **Rotate cringe personas.** The same persona every run converges on the same
  class of finding.
- **Builder vs autonomous:** for interactive sessions, invoke the check-in
  after substantial work only — auto-firing it on every exploratory chat
  dilutes the signal. Unattended agents doing real work each run can fire it
  every run.

## Credit

The whine channel is inspired by the complaint skill at
[Lovable](https://lovable.dev), which surfaced real bugs by giving agents
somewhere to vent. This pack generalises the mechanism — a low-stakes
channel, permission to be subjective, an audience that can act — to two more
emotions that each catch a distinct class of finding.

## License

CC BY 4.0 — see [LICENSE](LICENSE). Use them, adapt them, ship them in your
own tooling; keep the attribution.

---

Built by [Ansvar Systems](https://ansvar.eu) — compliance infrastructure for
AI agents. If your agents also need to answer "what does the law require?"
with paragraph-level citations instead of vibes, that's our
[MCP gateway](https://ansvar.eu); more agent skills at
[ansvar.eu/docs/agent-skills](https://ansvar.eu/docs/agent-skills).
