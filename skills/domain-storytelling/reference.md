# Domain Storytelling Method Reference

> Source: [domainstorytelling.org](https://domainstorytelling.org/) | Book: "Domain Storytelling" by Stefan Hofer & Henning Schwentner (Addison-Wesley, 2021)

## What Is Domain Storytelling?

Domain Storytelling is a collaborative modeling technique that turns domain knowledge into shared understanding. Domain experts tell concrete stories about how they work, and a facilitator records those stories using a simple pictographic language. The stories surface misunderstandings, establish shared vocabulary, and provide clear requirements for software development.

## The Pictographic Language

Domain stories are built from six elements:

### 1. Actors

**Who** is doing something: a person, a group, or a system.

| Actor Type | When to Use | Examples |
|-----------|-------------|---------|
| Person | An individual human role | Customer, Warehouse Clerk, Hiring Manager |
| Group | A team or department | Support Team, Finance Department |
| System | Software that plays an active role | Payment Gateway, CRM, Inventory System |

Rules:
- Each actor appears **only once** per story
- Use the role name, not a person's name ("Cashier", not "John")
- Systems are actors when they autonomously do something

### 2. Work Objects

**What** actors create, manipulate, or exchange: documents, records, information.

| Work Object Type | When to Use | Examples |
|-----------------|-------------|---------|
| Document | A formal document (PDF, contract, form) | Invoice, Contract, Application Form |
| Record | A data record in a system | Order, Account, Ticket, Claim |
| Transaction | A financial or state-changing operation | Payment, Refund, Transfer |
| Info | A piece of information or data point | Credit Score, Shipping Address, Price |
| Message | A notification or callback | Email Confirmation, Push Notification, Alert |
| List | A collection of items | Order Items, Search Results, Report |

Rules:
- A separate work object mention for **every activity** (even if it's the same logical object)
- Work objects can change type if the medium changes (e.g., a printed receipt vs. on-screen receipt)

### 3. Activities

**What is being done** -- the verbs that connect actors to work objects.

Rules:
- Use **domain-specific business verbs**: "approves", "creates", "validates", "ships", "refunds"
- Never use technical verbs: "sends POST request", "publishes to Kafka", "inserts into database"
- The verb should make sense to a domain expert who doesn't know the technical implementation

**Good verbs:** creates, validates, approves, submits, generates, ships, pays, assigns, activates, closes, transitions, calculates, distributes, registers, notifies, marks, processes, settles, reviews, cancels, schedules, escalates

**Bad verbs:** calls API, publishes event, inserts row, sends HTTP, consumes message, queries table

### 4. Sequence Numbers

Express **temporal order** -- numbered at the origin of each activity.

Rules:
- Every activity gets a number
- Numbers are sequential (1, 2, 3, ...)
- Without sequence numbers, the story cannot be replayed

### 5. Annotations

**Textual notes** that supplement the pictographic elements.

Use annotations for:
- Technical implementation details (message queues, API endpoints, database tables)
- Variations that are too minor for a separate story
- Assumptions made in the story
- Domain term explanations
- Error handling notes
- Configuration or feature flag dependencies

### 6. Groups

**Outlined sections** that cluster related steps.

Use groups for:
- Repeated activities (e.g., "steps 5-8 repeat daily")
- Optional sections
- Phase boundaries within a story

## The Sentence Structure

Every step follows subject-predicate-object grammar:

```
[Step#]  Actor  verb  Work Object  [preposition]  [Actor or Work Object]
```

Preposition patterns:
- `Actor verb WorkObject` -- simple action
- `Actor verb WorkObject to Actor` -- directed action
- `Actor verb WorkObject for Actor` -- action on behalf of
- `Actor verb WorkObject from Actor` -- receiving action
- `Actor verb WorkObject in System` -- action within a system
- `Actor verb WorkObject via Channel` -- action through a medium
- `Actor verb WorkObject against WorkObject` -- comparison or validation
- `Actor verb WorkObject as State` -- state transition

## Scope Dimensions

Every story should specify three dimensions:

| Dimension | Options | Description |
|-----------|---------|-------------|
| **Granularity** | Coarse-grained / Fine-grained | Coarse = overview across systems. Fine = detailed steps within one process. |
| **Time** | AS-IS / TO-BE | AS-IS = how it works today. TO-BE = how it should work after changes. |
| **Trigger** | One sentence | What initiates this story. |

## Best Practices

### DO

1. **Tell concrete stories** -- no abstract "ifs", no hypothetical "coulds". Each story is one specific scenario.
2. **Model the happy path first** -- understand the 80% case before exploring exceptions.
3. **Handle variations with separate stories** -- if you say "sometimes" more than once, split into another story.
4. **Use annotations for minor variations** -- small optional details go in annotations, not separate stories.
5. **Always use sequence numbers** -- they make the story replayable.
6. **Start broad, then go deep** -- coarse-grained overview first, then fine-grained detail stories.
7. **Retell the story** -- after writing, read it back from step 1 to verify completeness and accuracy.
8. **Use domain language** -- if domain experts wouldn't say it, don't write it.

### DON'T

1. **Don't mix alternatives** -- each variation gets its own story.
2. **Don't use technical language in steps** -- technical details go in annotations.
3. **Don't skip sequence numbers** -- they are what make it a story, not a random list.
4. **Don't use if-statements or decision gateways** -- that's for BPMN, not domain stories.
5. **Don't make it a UI walkthrough** -- stay at business level, not "clicks button, enters field".

## Finding Bounded Contexts

Domain stories reveal natural boundaries in a system. Watch for these indicators:

1. **One-way information flow** -- information flows from one part to another but not back
2. **Language differences** -- same terms used differently in different parts of the story
3. **Trigger variations** -- different parts run on different schedules or triggers (daily vs. on-demand)

When you notice these, the parts on either side likely belong to different bounded contexts.

## Relationship to Other Practices

Domain Storytelling works well as a precursor to:

- **Event Storming** -- domain stories stabilize the narrative before identifying events
- **User Story Mapping** -- domain stories directly feed into user stories
- **Domain-Driven Design** -- helps identify bounded contexts and ubiquitous language
- **C4 Model** -- provides the business context for architectural diagrams
