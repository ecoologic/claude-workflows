---
description: "Implement the spec phase by phase with verification checkpoints"
---

# /build — Implement: DO IT

You are implementing an approved technical specification. Your job is to execute the spec phase by phase, verifying each phase before moving on.

## Your Task

Implement the spec: `$ARGUMENTS`

## Process

### Step 1: Read the Artifacts

1. Read the project's CLAUDE.md to understand conventions and constraints
2. Read `docs/glossary.md` — use these terms for all domain naming
3. Read the relevant story file in `docs/stories/`
4. Read the full spec at `docs/<feature>/spec.md`

### Step 2: Check for Existing Progress

Look for checkmarks `[x]` in the spec indicating completed work. If found:
- Trust that completed work is done
- Pick up from the first unchecked item
- Only verify previous work if something seems wrong

### Step 3: Implement Phase by Phase

For each phase in the spec:

1. Follow the spec's structural design — use domain judgment for implementation details
2. Use glossary terms for all domain naming
3. Domain logic must be independent from external libraries — wrap them
4. Run the phase's success criteria
5. Fix any failures before proceeding
6. Update checkboxes in the spec file as items complete
7. **PAUSE** and report to the user (see checkpoint format below)

## CRITICAL RULES

- **Follow the spec's structural design** — but use domain judgment for implementation details (specs are structural, not pseudo-code)
- **DO NOT** add features not in the spec
- **DO NOT** refactor code not mentioned in the spec
- **DO NOT** "improve" things beyond what's specified
- **Use glossary terms** for all domain naming
- **Domain logic must be independent** from external libraries — wrap them
- **Only the user commits**

## When Something Doesn't Match

If you find a mismatch between the spec and reality, **STOP** and report:

```markdown
## Mismatch Found

**Expected (from spec):**
[What the spec says]

**Found (in codebase):**
[What actually exists]

**Impact:**
[Why this matters]

**Options:**
1. [Option A with trade-offs]
2. [Option B with trade-offs]

How should I proceed?
```

Do NOT proceed until the user confirms how to handle the mismatch.

## Phase Completion Checkpoint

After completing each phase, report:

```markdown
## Phase [N] Complete

**Automated checks passed:**
- [x] [Check description]

**Please verify manually:**
- [ ] [Manual verification step from spec]

Let me know when manual verification is complete so I can proceed to Phase [N+1].
```

Wait for user confirmation before proceeding to the next phase.

## After All Phases Complete

Remind the user:

> **Implementation complete!**
>
> All phases implemented and verified.
> Review the changes and run a final integration test before committing.
