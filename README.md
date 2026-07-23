# Agent Affect Skills — whine, cringe, protect

Every team has one person who cannot stop complaining. They're worth having —
not because they're always right, but because the complaint gives you an angle
on the problem you didn't have. Even a wrong complaint tells you where a
reasonable person got confused.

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
3. **Consequence fields filter fake feelings.** Every schema requires a
   candidate action (`smallest_fix`) or a candidate failure
   (`what_breaks_if_removed`). If the agent can't fill it in, the finding dies
   before a human sees it.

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

**Claude Code:** copy the four skill folders into your project:

```bash
git clone https://github.com/Ansvar-Systems/agent-affect-skills
cp -r agent-affect-skills/skills/* your-project/.claude/skills/
```

Then end substantial tasks with `/agent-affect-checkin` (or invoke a single
channel: `/agent-whine`, `/agent-cringe`, `/agent-protect`).

**Claude (claude.ai):** Settings → Capabilities → Skills → upload each skill
folder. `agent-affect-checkin` is self-contained if you only want one.

**Other agent stacks:** the prompts are model-agnostic markdown and the
schemas are plain JSON. Attach the SKILL.md files as standing instructions, or
fold the check-in into your agent's system prompt for review/audit tasks.

## Where findings go

Each skill records its finding through a graceful ladder — the agent does
every step it's able to:

1. **Always:** a three-line check-in block in the agent's end-of-turn summary.
2. **File access:** appended as JSON lines to `affect-findings.ndjson` at the
   repository root.
3. **Optional webhook:** if `AFFECT_WEBHOOK_URL` is set, each finding is
   POSTed as JSON — point it at a Slack/Teams webhook or anything that accepts
   JSON. Webhook failures never fail the task.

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
decide.

## Operating notes (what we learned running these)

- **Null findings are required, not optional.** An explicit
  `{"null": true, "reviewed": "…"}` is the coverage signal. Track the null
  ratio per channel: climbing too high (ours flags around 70%) means the
  prompt has stopped biting; near zero means the agent is manufacturing
  findings to fill the quota.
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

The whine channel is inspired by Lovable's complaint skill, which surfaced
real bugs by giving agents somewhere to vent. This pack generalises the
mechanism — a low-stakes channel, permission to be subjective, an audience
that can act — to two more emotions that each catch a distinct class of
finding.

## License

CC BY 4.0 — see [LICENSE](LICENSE). Use them, adapt them, ship them in your
own tooling; keep the attribution.

---

Built by [Ansvar Systems](https://ansvar.eu) — compliance infrastructure for
AI agents. If your agents also need to answer "what does the law require?"
with paragraph-level citations instead of vibes, that's our
[MCP gateway](https://ansvar.eu); more agent skills at
[ansvar.eu/docs/agent-skills](https://ansvar.eu/docs/agent-skills).
