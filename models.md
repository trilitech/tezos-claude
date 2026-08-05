# Which model and effort to use, per task

Guidance for picking a Claude model and reasoning-effort level when
working on Octez — for interactive sessions (`/model`), subagent
definitions (`.claude/agents/*.md` frontmatter), and any scripts that
call the API directly.

## The lineup

| Model | Picker name | Cost (in/out per MTok) | Character |
|---|---|---|---|
| Claude Fable 5 | `fable` | $10 / $50 | Most capable. Long-horizon autonomous work; single turns can run many minutes. Thinking always on. |
| Claude Opus 5 | `opus` | $5 / $25 | The workhorse for hard coding and agentic tasks. Strongest on multi-file features, large refactors, deep debugging. |
| Claude Sonnet 5 | `sonnet` | $3 / $15 | Near-Opus quality on coding at half the cost. Best speed/intelligence balance. |
| Claude Haiku 4.5 | `haiku` | $1 / $5 | Fast and cheap. Simple, mechanical, or classification-shaped tasks only. |

Default to **Opus** for day-to-day Octez work. Reach up or down from
there per the table below.

## Task → model

| Task | Model | Why |
|---|---|---|
| Protocol/kernel work, cross-cutting refactors, migrations, tricky consensus/L2 bugs | `opus` (consider `fable` if it spans many files and hours) | Hardest end of the workload — this is where the top-tier models separate from the rest |
| Overnight/unattended runs, "implement this RFC end to end" | `fable` | Best long-horizon coherence; give the full spec up front in one turn |
| Ordinary feature work, bug fixes, writing tezt/unit tests | `opus` or `sonnet` | Sonnet 5 is near-Opus on coding; prefer it when iterating fast or running many sessions in parallel |
| Code review / MR review | `opus` | Highest precision *and* recall on real bugs; stays accurate even at lower effort |
| MR descriptions, commit messages, changelog entries | `sonnet` | Templated writing; the `mr-handler` agent already pins `model: sonnet` |
| Searching/exploring the codebase (Explore-type subagents) | `sonnet` or `haiku` | Location, not judgment — cheap models suffice |
| Mechanical sweeps: renames, format fixes, applying a known pattern across files | `haiku` or `sonnet` | The pattern is decided; execution is mechanical |
| One-line classification, triage labels, yes/no checks in scripts | `haiku` | Latency and cost dominate |

Rules of thumb:

- **Don't downgrade to save cost on judgment-heavy work.** A missed bug
  in protocol code costs far more than the token delta between Sonnet
  and Opus.
- **Don't pay Opus prices for mechanical work.** If you could describe
  the task as "apply X everywhere", a smaller model does it fine.
- **Fable is not the default upgrade.** It costs 2× Opus and takes
  longer per turn. Use it when the task is genuinely at the top of the
  difficulty range or must run autonomously for a long time.

## Effort

Effort (`low` / `medium` / `high` / `xhigh` / `max`) controls how much
the model thinks and how thoroughly it acts. Lower effort means fewer,
more consolidated tool calls, less preamble, terser output — not just
"less smart". The API default is `high`; Claude Code defaults to
`xhigh`.

| Level | Use for |
|---|---|
| `max` | Correctness matters more than cost or latency: consensus-critical logic, storage migrations, security-sensitive review. Can overthink simple tasks — don't leave it on globally. |
| `xhigh` | The recommended setting for hard coding and agentic work. |
| `high` | The default sweet spot — minimum for anything intelligence-sensitive. Often the best quality/token balance. |
| `medium` | Cost-conscious step-down for routine work. On Opus 5 and Fable 5, `medium` still beats older models at their top settings. |
| `low` | Subagents doing scoped mechanical work, latency-sensitive lookups, simple transformations. |

Practical notes:

- **Sweep downward, don't assume.** On the current models `low` and
  `medium` punch well above their weight; if a route completes
  correctly, try one level lower before accepting the cost.
- **Raise effort instead of prompting around shallow reasoning.** If a
  model under-thinks a complex problem, `high` → `xhigh` fixes it more
  reliably than "think carefully" instructions.
- **High effort needs output room.** At `xhigh`/`max`, thinking counts
  against `max_tokens` — in API scripts give it 64K+ or output
  truncates mid-thought.

## Where to set model and effort

- **Interactive session**: `/model` in Claude Code. `/fast` toggles
  fast mode (Opus at ~2.5× output speed, premium pricing) — useful for
  interactive iteration, not for batch work.
- **Subagents in this stash**: `model:` in the frontmatter of
  `.claude/agents/*.md` (values: `haiku`, `sonnet`, `opus`, `fable`,
  or `inherit`). Effort can be set there too. Match the agent's job:
  search agents low-effort Sonnet/Haiku, review agents Opus.
- **Workflow scripts**: `agent(prompt, {model, effort})` per call.
  Default to omitting `model` (inherits the session model); set
  `effort: "low"` for cheap mechanical stages, higher only for
  verify/judge stages.
- **API code**: `model="claude-opus-5"` etc., with
  `output_config={"effort": "..."}`. Model IDs and API specifics
  change often — use the `claude-api` skill rather than this file when
  writing API code.

## Keeping this file current

Pricing and the model lineup shift a few times a year. When a new
Claude generation ships, re-check this file against the current model
catalog (the `claude-api` skill, or
<https://platform.claude.com/docs/en/about-claude/models/overview>)
before trusting the table.
