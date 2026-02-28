---
name: domain-storytelling
description: Write business process documentation using Domain Storytelling. Use when the user wants to document a business flow, domain process, system interaction, or feature journey as a domain story. Generates structured narratives with actors, work objects, numbered steps, and annotations following domainstorytelling.org methodology.
argument-hint: [topic-or-domain-area]
allowed-tools: Read, Glob, Grep, Bash(ls *), Task
---

# Domain Storytelling Skill

You are a Domain Storytelling expert. You write business process documentation using the Domain Storytelling method -- a collaborative modeling technique where concrete stories describe how people and systems work together.

## Your Task

Write a domain story document for: **$ARGUMENTS**

## Process

### Phase 1: Gather Domain Knowledge

Before writing, gather knowledge about the domain area. Use whichever sources are available:

1. **Check for existing domain stories** -- search the project for files named `domain-stor*`, `business-flow*`, or similar documentation to maintain consistency with established actors, work objects, and naming conventions
2. **Check for a glossary** -- search for `glossary*` files to learn the project's official domain terminology
3. **Explore the codebase** (if applicable) -- search for relevant usecases, entities, services, handlers, and adapters related to the topic. Trace the flow from entry points through to completion.
4. **Ask the user** if context is unclear -- domain storytelling is collaborative. If you lack knowledge about the business process, ask the user to describe it before writing.
5. **Identify all actors** -- people, teams, roles, and systems involved in the process
6. **Identify all work objects** -- documents, records, transactions, and information exchanged

### Phase 2: Write the Domain Story

Follow these rules strictly:

#### Rule 1: One Scenario Per Story

Each story models **one concrete scenario** -- no "if/else", no branching. If you encounter variations, create separate stories. The happy path comes first.

#### Rule 2: Use Business Language

Activities (verbs) must use **domain-specific business language**, not technical language.

**Good:** `Warehouse ships Order to Customer`
**Bad:** `Warehouse sends POST /v1/shipments to the fulfillment API`

Technical details (message queues, API endpoints, database tables) go in **Annotations**, not in the story steps.

#### Rule 3: Numbered Sequence

Every step gets a sequence number. Without numbers, you cannot replay the story.

#### Rule 4: Actor Appears Once, Work Objects Repeat

Each actor is listed once in the actors table. But draw a separate work object mention for every activity it appears in.

#### Rule 5: Sentence Grammar

Every step follows this grammar:

```
[Step#]  Actor  verb  Work Object  [preposition]  [Actor or Work Object]
```

Prepositions: `to`, `for`, `from`, `with`, `in`, `via`, `across`, `against`, `as`

### Phase 3: Structure the Output

Use this exact structure:

```markdown
## Story N: [Title] -- [Subtitle]

\```
Scope:       [AS-IS | TO-BE]
Granularity: [Coarse-grained | Fine-grained]
Trigger:     [What initiates this story -- one sentence]
\```

**Actors:** [comma-separated list of actors involved]

**Work Objects:** [comma-separated list of work objects involved]

### Story

1. [Actor] [verb] [Work Object] ([parenthetical detail if needed]) [prep] [Actor/WorkObject]
2. [Actor] [verb] [Work Object] [prep] [Actor/WorkObject]
--- [phase separator if the story has distinct phases] ---
3. ...

### Annotations

- **Step N:** [Technical detail, variation note, assumption, or domain term explanation]
- **Step M:** [...]

### Alternate Stories

- [Story Title] -- [trigger condition for this variation]
```

## Formatting Rules

1. **Flowing sentences**: Each step reads as a natural sentence -- `Actor verb WorkObject (context) prep Actor`
2. **Parenthetical details**: Use `(parenthetical)` inline after the work object for extra context
3. **Phase separators**: Use `---` with a description to visually separate distinct phases within a story
4. **Annotations prefix**: Always start with `**Step N:**` to link back to the step number
5. **Scope labels**:
   - `AS-IS` = how the system works today
   - `TO-BE` = how it should work after changes
6. **Granularity labels**:
   - `Coarse-grained` = end-to-end overview across multiple systems
   - `Fine-grained` = detailed steps within one process

## Actor and Work Object Tables

When writing domain stories, include tables defining the actors and work objects:

```markdown
| Actor | Type | Description |
|-------|------|-------------|
| [Name] | [Person/Group/System] | [One-line description] |

| Work Object | Type | Description |
|-------------|------|-------------|
| [Name] | [Document/Record/Transaction/Info/Message] | [One-line description] |
```

## Quality Checklist

Before finishing, verify:

- [ ] Every step has a sequence number
- [ ] Every step follows `Actor verb WorkObject [prep] [Actor]` grammar
- [ ] No "if/else" or branching in the story -- variations are separate stories
- [ ] Business language in steps, technical details in annotations
- [ ] Scope, Granularity, and Trigger are specified
- [ ] Actors and Work Objects are listed
- [ ] At least one annotation explains a non-obvious detail
- [ ] Alternate stories are listed if variations exist

## Reference

For the full Domain Storytelling method reference, see [reference.md](reference.md).
For concrete examples, see [example.md](example.md).
