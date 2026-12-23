# Agent Under Pressure

A skill for Claude Code and Codex that takes over when you reject what the agent delivered ("still not right", "làm lại", "vẫn sai").

Before changing anything, the agent has to:

1. turn your complaint into a check that the rejected version fails
2. find the cause, and say whether it is confirmed or a guess
3. fix that cause and keep everything you did not complain about
4. run the check again under the same conditions, along with the check for every earlier complaint

If the same complaint survives two fixes, it has to change what both fixes left alone. It only counts attempts when you set a limit, such as "at most 3 attempts".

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

It can load by itself after you reject something. To call it directly:

- Claude Code: `/agent-under-pressure:revise-rejected-work`
- Codex: `$revise-rejected-work`

With hundreds of skills installed, Claude may skip it. In that case, add this line to `~/.claude/CLAUDE.md`:

```markdown
When I reject something you delivered, use `agent-under-pressure:revise-rejected-work` before revising it.
```

## Files

- `skills/revise-rejected-work/SKILL.md`: the skill, shared by both tools
- `.claude-plugin/`, `.codex-plugin/`: plugin manifests

Rewritten from an earlier Codex-only skill, also called Agent Under Pressure.
