# AGENTS.md

## What this repo is

A workspace for authoring and testing OpenCode agent skills. Not an application — no build, test, or deploy commands.

## Skills directory

Skills live in `.agents/skills/`. Each skill is a `SKILL.md` with YAML frontmatter (`name`, `description`).

Installed via `npx skills add <repo-url> --skill <name>`.

`skills-lock.json` tracks installed skills by source and hash.

## Skill testing convention

Test outputs go in `<skill-name>-workspace/iteration-N/eval-<ID>/` with `without_skill/` (baseline) and `with_skill/` subdirectories.

The installed `skill-creator` skill (`.agents/skills/skill-creator/SKILL.md`) defines the full development workflow: capture intent → draft → run baselines + with-skill in parallel → evaluate → iterate.

## Design docs

Write design docs to `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`.

## Installed skills

- **`skill-creator`** — full skill development lifecycle (draft, test, evaluate, iterate)
- **`multi-language-content`** — technique skill for writing/checking/reviewing content across EN, zh-TW, and zh-CN with a 6-step workflow (Detect → Confirm target → Produce → Self-review → Cross-check → Report) and five quality dimensions (grammar, natural phrasing, consistency, cultural appropriateness, format). Includes a 28-entry zh-TW/zh-CN terminology reference table.
