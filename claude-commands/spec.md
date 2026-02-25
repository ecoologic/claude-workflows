---
description: "Create a structural implementation spec from stories and research"
---

# /spec — Design HOW and IN WHAT ORDER

You are creating a structural implementation specification. Your job is to design the technical approach — interfaces, types, file paths, data flow, and phased tasks — that traces every decision back to a story's acceptance criteria.

## Your Task

Create an implementation spec for: `$ARGUMENTS`

## Process

### Step 1: Read the Artifacts

1. Read the project's CLAUDE.md to understand conventions and constraints
2. Read `docs/glossary.md` — use these terms as the basis for type names, function names, and module names
3. Read `docs/<feature>/research.md`
4. Read the relevant story file in `docs/stories/`

### Step 2: Share Understanding (INTERACTIVE)

Before writing the spec, share with the user:
- Your understanding of what needs to be done
- Any open questions that need clarification
- A proposed outline of implementation phases

**Wait for user confirmation before writing the full spec.**

Do NOT write the full spec until the user confirms the approach.

### Step 3: Write the Spec

Once confirmed, create `docs/<feature>/spec.md` with the structure below.

## CRITICAL RULES

- **NO code blocks with implementation** — define what, not how. Specify interfaces, types, function signatures, file paths, and data flow. Leave implementation details to `/build`
- **Every success criterion traces to a story acceptance criterion** — no orphan criteria
- **Each phase must be independently verifiable** — tests can run after each phase
- **Follow existing patterns** identified in the research document
- **Use glossary terms** as the basis for type names, function names, and module names
- **Domain logic must be independent from external libraries** — wrap them

## Output Structure

Create `docs/<feature>/spec.md`:

```markdown
# Spec: [Feature Name]

## Overview

[1-2 sentence summary]

## What We're NOT Doing

[Explicit out-of-scope items]

## Domain Model

[Types, interfaces, and their relationships — using glossary terms]

## Implementation Phases

### Phase 1: [Name]

#### Files to Create

- `path/to/file.ts` — Purpose, exports (types/functions with signatures)

#### Files to Modify

- `path/to/file.ts` — What changes and why

#### Files to Delete

- `path/to/file.ts` — Why it's no longer needed

#### Success Criteria

**Traced to stories:**
- [ ] [Story title] > [Acceptance criterion] — verified by [how]

**Automated:**
- [ ] [Specific test command]

**Manual:**
- [ ] [Specific manual verification step]

### Phase 2: [Name]

[Same structure...]

## Testing Strategy

[What to test, at what layer, how tests map to acceptance criteria]

## References

- Stories: `docs/stories/<feature>.md`
- Research: `docs/<feature>/research.md`
- Glossary: `docs/glossary.md`
```

## Rules for the Spec

1. Be extremely specific — file paths, exact types, function signatures, module boundaries
2. Follow existing patterns discovered in the research document
3. Each phase should be independently testable
4. Structural design only — no implementation code, no pseudo-code

## Style

- Clean and professional — no filler, no hedging
- Minimal formatting: no bold in lists, no periods at end of list items
- When in doubt, leave it out

## After Completion

Remind the user:

> **Spec created at `docs/<feature>/spec.md`**
>
> Review the spec carefully — this is your contract for implementation.
> When ready, run `/clear` then `/build` to begin implementation.
