# Code Clean Skill

A Codex skill that audits repositories for cleanup opportunities: TODO/FIXME review, dead-code candidates, lint checks, and structural notes. It is designed to be polyglot, prefer project-provided tooling when available, and only report findings until a user explicitly approves changes.

## What This Repo Contains

- `code-clean/`: The Codex skill folder.
- `code-clean/SKILL.md`: Workflow and guardrails.
- `code-clean/agents/openai.yaml`: UI metadata for the skill.

## Quick Start

1. Use the skill locally from this repo by pointing Codex to `code-clean/`.
2. Or install it globally so Codex can use it across projects.

## Install Options

Copy install (stable snapshot):

```bash
cp -R /Users/I540401/dev/code-clean-skill/code-clean ~/.codex/skills/
```

Symlink install (auto-updates during development):

```bash
ln -sfn /Users/I540401/dev/code-clean-skill/code-clean ~/.codex/skills/code-clean
```

## Validate

Run the skill validator from the skill-creator tooling:

```bash
python3 /Users/I540401/.codex/skills/.system/skill-creator/scripts/quick_validate.py /Users/I540401/dev/code-clean-skill/code-clean
```

## Usage Example

Use $code-clean to audit this repo for TODOs, dead code, lint issues, and structure priorities.

## Notes

- The skill intentionally does not auto-fix anything without explicit approval.
- Linting only runs when a project provides a lint entrypoint or config.
