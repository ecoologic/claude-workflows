---
description: "Break down a project into stories using DDD and user stories"
---

Read `agents/plan.md` and follow the process described there. The goal is:

> $ARGUMENTS

## Canonical Formats

### Glossary entry

```
- Term: Definition in one sentence
```

### Persona

```
## <Name>

- Goal: <what they want to achieve>
- Context: <relevant knowledge, environment, or constraints>

<One paragraph describing who they are and why they use the product>
```

### User story

Each part on its own dashed line, commas after the first two, no punctuation on the last:

```
## Story title

- As a <persona>,
- I want <capability>,
- so that <benefit>

### Acceptance criteria

- Criterion useful for implementation
- Another tech criterion detail
```

Rules:
- Stories are not numbered
- Heading level `##` for stories, `###` for acceptance criteria
- Acceptance criteria are observable and testable
- Use glossary terms exactly as defined

### Options

```
## Option A: <name>
### Pros
- List
### Cons
- List

## Option B: <name>
### Pros
- List
### Cons
- List
```

## Output Structure

```
docs/
  glossary.md
  stories/
    personas.md
    <feature-name>.md
```

## Style

- Artifacts are clean and professional — no filler, no hedging, no commentary inside the documents
- Minimal formatting: no bold in lists
- When in doubt, leave it out, keep it concise

## After Completion

Remind the user:

> **Planning artifacts created**
>
> Review the files in `docs/` and refine as needed.
> When ready, run `/clear` then `/research` to begin the research phase.
