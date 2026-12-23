# Agent Under Pressure

A skill for Claude Code and Codex for the moment you reject what the agent delivered ("still not right", "làm lại", "vẫn sai").

It asks the agent to:

- collect every complaint so far, what you liked, and what you asked for and never got, then hold the next version to that whole list
- point at what causes a complaint about taste, instead of guessing
- change what the earlier fixes left alone when the same complaint comes back
- tell you what the result depends on in real use, and what is still missing
- count attempts only when you set a limit, such as "at most 3 attempts", and stop there

## Does it work?

**In our tests it made no measurable difference to quality.** Agents with and without the skill passed every hidden check. We publish the numbers so you can decide whether you need it.

Each task started from a version that had already been rejected, with a trap that a narrow fix would miss. Both sides got the same files and the same conversation, and neither knew about the hidden checks.

| Task | Hidden checks | Model | Without skill | With skill |
|---|---|---|---|---|
| Café end-of-day report: 8 code files, 13 rules, over ten stacked bugs, one hard-coded "fix" | 39 | Opus 5.6 | 39, 198 s | 39, 146 s |
| Menu search and sort (web) | 10 | Opus 5.6 | 10, 90 s | 10, 70 s |
| | | Haiku 5.5 | 10, 42 s | 10, 42 s |
| Double jump that only shows at 144 Hz (game) | 10 | Opus 5.6 | 10, 72 s | 10, 61 s |
| | | Haiku 5.5 | 10, 49 s | 10, 54 s |
| Summary of a quarterly report with corrections in an appendix | 8 | Opus 5.6 | 8, 26 s | 8, 29 s |
| | | Haiku 5.5 | 8, 36 s | 8, 36 s |
| Splitting a bill by weight | 9 | Opus 5.6 | 9, 42 s | 9, 40 s |
| | | Haiku 5.5 | 9, 36 s | 9, 48 s |
| Customer message after four rejections, the last one about taste | 9 | GPT-6.3-Astra | 9 in all 3 runs | 9 in all 3 runs |

- **Speed is inconclusive.** Opus was faster with the skill overall and Haiku was slower. Apart from the last row, each cell is a single run.
- **Attempt limits:** Opus stopped at the limit with and without the skill.
- **Versions:** the code tasks and the report summary ran on 1.0.0. Version 1.1.0 dropped the steps both models already took unprompted, and added two things the agents without the skill did better: naming what was still missing, and saying what the result depends on. Only the customer message and one attempt-limit run, both on GPT-6.3-Astra, used 1.1.0.
- **Not tested:** very long conversations, visual design judged by people, and other models.

## Install

Claude Code:

```bash
claude plugin marketplace add phomaitrungmuoi/agent-under-pressure
claude plugin install agent-under-pressure@agent-under-pressure
```

Codex:

```bash
codex plugin marketplace add phomaitrungmuoi/agent-under-pressure
codex plugin add agent-under-pressure@agent-under-pressure
```

## Use

To call it directly:

- Claude Code: `/agent-under-pressure:revise-rejected-work`
- Codex: `$revise-rejected-work`

**To have Claude Code use it by itself,** add this line to `~/.claude/CLAUDE.md`. On a machine with over 450 skills, Claude picked it up in 3 of 3 sessions with a line like this, and in 2 of 7 without one.

```markdown
When I reject something you delivered, use `agent-under-pressure:revise-rejected-work` before revising it.
```

**To stop Claude Code from using it by itself,** add a deny rule to `~/.claude/settings.json`. Removing the line above is not enough, as those 2 sessions show. Calling it directly still works.

```json
{ "permissions": { "deny": ["Skill(agent-under-pressure:revise-rejected-work)"] } }
```

## Files

- `skills/revise-rejected-work/SKILL.md`: the skill, shared by both tools
- `.claude-plugin/`, `.codex-plugin/`: plugin manifests

Rewritten from an earlier Codex-only skill, also called Agent Under Pressure.
