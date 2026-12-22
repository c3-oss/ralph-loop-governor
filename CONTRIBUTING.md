# Contributing

Keep this repository generic and reusable.

## Adding Or Changing Skills

- Put reusable skills under `.agents/skills/<skill-name>/SKILL.md`.
- Preserve the `.claude/skills` symlink to `../.agents/skills`.
- Keep `SKILL.md` concise and move templates into `assets/`.
- Use small-letter hyphenated skill names.
- Add `agents/openai.yaml` for UI metadata when useful.
- Update `CLAUDE.md` if Claude Code needs to know about the change.

## Adding Or Changing Agents

- Write shared instructions in `.agents/agents/<name>.md` with YAML `name` and `description` fields.
- Keep the same name and description in `.codex/agents/<name>.toml` and `.claude/agents/<name>.md`. Each native definition points to the shared file from the repository root.
- Keep reviewers read-only unless the agent is explicitly an implementation or refactor integrator.
- Avoid product-specific names, paths, commands, and domain assumptions.

## Review Checklist

- No source-project names or internal paths leaked.
- Commits use Conventional Commits.
- Placeholder commands are clearly marked for replacement.
- TOML agent files parse.
- YAML metadata files parse when a parser is available.
- Markdown links point to existing files.
- `git diff --check` passes.
