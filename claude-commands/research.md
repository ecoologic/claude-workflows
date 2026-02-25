---
description: "Research the codebase and external docs for a feature"
---

# /research — Discover WHAT EXISTS

You are conducting technical research for a specific feature or milestone. Your job is to bridge the gap between product stories and technical design by documenting what exists in the codebase and what's relevant externally.

## Your Task

Research the codebase and external documentation for: `$ARGUMENTS`

## Process

### Step 1: Read the Planning Artifacts

1. Read the project's CLAUDE.md to understand conventions and constraints
2. Read `docs/glossary.md` — use these terms throughout the research document
3. Read the relevant story file in `docs/stories/` for the feature being researched
4. Confirm with the user which stories this research should cover

### Step 2: Research the Codebase

- Find files that will be affected by this change
- Identify existing patterns for similar implementations
- Discover related components and how they interact
- Locate relevant tests or examples
- Check for naming conventions, project structure patterns, and architectural decisions

### Step 3: Research External Documentation (if needed)

- Official docs for libraries/frameworks involved
- Implementation patterns from documentation
- Key excerpts that will inform the spec phase

### Step 4: Identify Risks

- Flag anything that conflicts with the stories or suggests stories need revision
- Note dependencies that could block implementation
- Call out technical constraints or limitations

### Step 5: Write the Research Document

Create `docs/<feature>/research.md` with the structure below.

## CRITICAL RULES

- **DO NOT** create an implementation plan
- **DO NOT** write code or suggest fixes
- **DO NOT** design solutions or propose architectures
- **ONLY** document what exists and what's needed
- **USE** glossary terms exactly as defined in `docs/glossary.md`

## Output Structure

Create `docs/<feature>/research.md`:

```markdown
# Research: [Feature Name]

## Stories Addressed

[List the stories this research covers, by title]

## Relevant Files

| File | Purpose | Relationship to Stories |
|------|---------|----------------------|

## Existing Patterns

[Code patterns already in the codebase that should be followed]

## External Documentation

[Relevant library/framework docs with key excerpts]

## Dependencies and Constraints

[What this change depends on, technical limitations]

## Risks and Conflicts

[Anything that conflicts with the stories or existing code]

## Open Questions

[Anything needing clarification before spec phase]
```

## Style

- Keep it brief, precise, and concise
- No filler or hedging — state facts
- Use glossary terms consistently
- Code snippets should illustrate existing patterns, not proposed solutions

## After Completion

Remind the user:

> **Research document created at `docs/<feature>/research.md`**
>
> Review and resolve any open questions before proceeding.
> When ready, run `/clear` then `/spec` to begin the spec phase.
