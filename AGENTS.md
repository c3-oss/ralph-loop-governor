# Repository Guidelines

This repository packages reusable AI workflow guidance. Keep the content generic, installable, and free of product-specific implementation assumptions.

## Project Structure

- `.agents/agents/` contains shared specialist instructions.
- `.codex/agents/` and `.claude/agents/` load the matching shared roles.
- `.codex/config.toml` enables agents and sets the concurrency limit.
- Codex discovers `.agents/skills/` directly. Claude Code uses the `.claude/skills` symlink.
- `.agents/prompts/` contains reusable prompt fragments.
- `docs/` contains user-facing workflow documentation and examples.

## Editing Rules

- Write repo artifacts in English.
- Keep instructions direct, concrete, and easy to scan.
- Do not embed secrets, machine-local paths, customer names, or internal repository names.
- Do not add product-specific gates as defaults. Use placeholders and tell users to replace them with local commands.
- When promoting lessons from a target repository, keep only reusable process rules here. Leave product invariants, local commands, and domain-specific reviewers in that target repository.
- When changing `.agents/`, `.codex/agents/`, `.claude/agents/`, or this file, update `CLAUDE.md` if Claude-facing guidance changes.
- Edit skills in `.agents/skills/` and preserve the symlink.

## Issues, pull requests and the board

Use the [`project-board`](.agents/skills/project-board/SKILL.md) skill when work
is asked for, found, started, blocked, handed over or finished. It has the
format of issues and pull requests, the labels and the cards on the board named
in `.github/board`. Merge only when the owner says so explicitly.

## Commit Guidelines

Use Conventional Commits with imperative summaries and explanatory bodies. Split unrelated work by responsibility. Push only when explicitly authorized.

For commit work, follow `.agents/skills/repo-commit-and-push/SKILL.md`.

## Validation

Before publishing a change, check:

```text
git status --short
git diff --check
```

When possible, also validate:

- Markdown links point to existing files.
- TOML agent files parse.
- YAML metadata files parse.
- Generic assets do not contain source-project names or domain-specific assumptions.
