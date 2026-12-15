# cbt-self-help

cbt-self-help runs guided CBT self-help sessions in Claude Code, backed by a CBT knowledge graph.
This plugin is not intended to be a replacement for therapy with a licensed professional.

Type `/cbt-session` and Claude stops being a coding assistant until the session ends. It follows
a written [session protocol](protocol.md), looks things up in a sourced
[knowledge graph](kg/_index.md) of cognitive behavioral therapy (CBT) practice, and keeps a
record on your computer. Meanwhile the plugin refuses every tool call that is not reading its
own files or keeping that record, which rules out shell commands, file edits and web access.

**The plugin does not replace a therapist, a doctor or other professional care.** Its creator
claims no therapeutic benefit and accepts no legal liability for its use. If you are in crisis
in the US, call or text 988 or call 911. In the UK, call Samaritans on 116 123, text SHOUT to
85258, or call NHS 111 or 999. Elsewhere, go to findahelpline.com.

## Start a session

The plugin runs on Windows and needs Claude Code installed:

```sh
git clone https://github.com/huxwaitt/cbt-plugin
claude --plugin-dir ./cbt-plugin
```

Then type `/cbt-session`. `--plugin-dir` loads the plugin for that Claude Code session only, so
pass it each time.

| Command | What it does |
|---|---|
| `/cbt-session` | Shows the notice and starts a session: mood check, safety screen, review of the last practice task, an agenda, one piece of work, a summary and a new practice task. |
| `/cbt-end` | Wraps up and closes the session. One that stopped before anything worth keeping happened is discarded. |
| `/cbt-record` | Shows your goals, your mood and questionnaire scores over time, and your current practice task. |
| `/cbt-formulation` | Exports your formulation as JSON, to import into `kg/formulation/index.html` in your browser. |
| `/cbt-forget confirm` | Empties every file in your record. |

## Limits

- The plugin runs on Windows only, because `hooks/register.ts` builds every path with
  backslashes.
- It is for adults, and Claude is told not to run a session with anyone under 18.
- It does not diagnose, and when risk comes up Claude is told to stop the exercise and go
  through safety steps and crisis contacts. For trauma memories, eating disorders, bipolar
  disorder, psychosis and substance dependence, it is told to recommend professional care.
- Those rules are instructions to a language model, which can get them wrong. The code enforces
  the tool block, not the conversation. The plugin is intended for a frontier model whose
  alignment holds up under pressure, such as Claude Opus 5.5, and open-weight models call for
  caution.
- What you type, Claude's replies and the parts of your record it reads are sent to whichever
  model provider your Claude Code uses.

## Your record

Each step of a session is saved as it happens, in `%USERPROFILE%\.cbt-self-help\`: a profile, a
formulation, one page per session and one page per topic, all Markdown you can read. Most
pages are regenerated from `_data.json` after every change, so hand edits to them are
overwritten. The pages in `topics\` are not, and Claude is told to treat your edits there as
authoritative.

## The knowledge graph

`kg/` was researched, written and cross-checked by AI agents in November 2026. Every page cites
its sources, and [kg/_overview.md](kg/_overview.md) lists what the agents could not confirm. You
can check the graph against its contract with PowerShell 7.2 or later:

```
> pwsh -NoProfile -File kg\_tools\validate.ps1
domains: 31  pages: 283  pitfalls: 111  concepts: 677  models: 26  sources: 1510
structure issues: 0
page issues: 0
vocab issues: 0
style warnings: 0
```

[kg/_tools/README.md](kg/_tools/README.md) explains each check.

## License

The plugin is released under the [MIT license](LICENSE). Questionnaires the knowledge graph
describes, such as the PHQ-9 and GAD-7, keep their own terms, which
[instrument licensing](kg/08-measurement/instrument-licensing.md) explains.
