# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

A collection of Claude Code custom slash commands that implement a structured software development workflow. The commands are markdown files with YAML frontmatter (`description` field) that Claude Code loads as `/command-name` skills.

## Workflow

The commands form a four-phase development pipeline. Each phase produces artifacts in `docs/` that feed the next. Run `/clear` between phases.

1. **`/plan`** — Specify WHAT and WHY: breaks a project into stories using DDD, user stories, and agile. Produces glossary, personas, and stories in `docs/`
2. **`/research`** — Discover WHAT EXISTS: researches the codebase and external docs for a specific feature. Produces `docs/<feature>/research.md`
3. **`/spec`** — Design HOW and IN WHAT ORDER: creates a structural implementation spec with phased tasks. Produces `docs/<feature>/spec.md`
4. **`/build`** — Implement DO IT: executes the spec phase by phase with verification checkpoints. Produces working code + updated spec checkboxes

## Key Design Principles

- Each command produces artifacts that become input for the next phase
- Commands are strict about scope boundaries: planning doesn't code, research doesn't design, specs don't implement, building doesn't improvise
- Specs are structural (interfaces, types, file paths) — not pseudo-code
- Every success criterion traces back to a story's acceptance criteria
- The glossary (ubiquitous language) threads through all artifacts
- The user always reviews and confirms between phases
- Only the user commits code

## File Conventions

- Command files live at the repository root as `<command-name>.md`
- All workflow artifacts go in `docs/`
