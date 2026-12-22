# Claude Notes

Read `AGENTS.md` first. It is the canonical instruction layer for this repository.

## Claude Code Specifics

- Install the Anthropic-verified Ralph Loop plugin before running executor loops: https://claude.com/plugins/ralph-loop.
- Use Claude Code's native subagent feature when session policy allows it.
- Claude Code and Codex load the same roles from `.agents/agents/` through `.claude/agents/` and `.codex/agents/`.
- Edit skills in `.agents/skills/` and preserve the `.claude/skills` symlink. Reusable prompts live in `.agents/prompts/`.
- Ralph Loop executor runs must complete five consecutive clean stabilization cycles of `sleep 180 seconds`, at least 15 minutes total, before `RALPH_DONE`.
- Ralph Loop governor runs must actively steer work: update status, gates, evidence, and correction queues as reviewer findings land. Do not treat commit watching as sufficient governance.
- Keep product-specific invariants in target-repository domain skills or specialist agents; this package should stay generic.
- Shared-checkout mutations such as edits, generated output updates, staging, committing, rebasing, branch switching, and pushing should be serialized under one owner.
- Commit messages must use Conventional Commits.
- If guidance changes in `.agents/`, `.codex/agents/`, `.claude/agents/`, or `AGENTS.md`, keep this file aligned.

## Common Skills

- `.agents/skills/ralph-loop-governor/SKILL.md` prepares, monitors, steers, and gates Ralph Loop implementation runs.
- `.agents/skills/repo-commit-and-push/SKILL.md` handles focused commits and explicit push policy.
- `.agents/skills/parallel-delegation/SKILL.md` describes safe subagent decomposition.
- `.agents/skills/sync-claude-md/SKILL.md` keeps Claude-facing guidance aligned.
