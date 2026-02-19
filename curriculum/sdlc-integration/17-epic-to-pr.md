# Module 17: Epic to Merged PR

| | |
|---|---|
| **Audience** | Technical (required), Business (overview) |
| **Prerequisites** | Module 16 |
| **Duration** | 45 min |

## Learning Objectives
By the end of this module, you will be able to:
1. Decompose an epic into a sequence of Blitzy-ready work units
2. Order generations to respect dependencies
3. Execute a multi-step epic through sequential Blitzy generations
4. Maintain context and quality across multiple generations

## Key Concepts

### Breaking Epics Into Blitzy-Sized Work Units

Each Blitzy generation should be a well-scoped, self-contained unit of work. A generation that tries to do too much produces code that is harder to review and more likely to need rework. A generation that is too narrow wastes cycles on trivial changes.

The goal is to find work units that are meaningful on their own -- each one should produce a PR that could be reviewed, tested, and merged independently.

### Story Breakdown Strategy

Decompose epics along natural boundaries:

- **Data model:** Define schemas, migrations, and model relationships first.
- **API layer:** Build endpoints and business logic that operate on the data model.
- **UI components:** Create frontend components that consume the API.
- **Integrations:** Connect to external services or cross-cutting concerns last.

Each of these layers becomes one or more Blitzy generations, depending on complexity.

### Sequential Execution

Order matters. Foundational work must land before dependent work can begin.

A typical sequence:
1. Data models and database migrations
2. API endpoints and business logic
3. UI components and pages
4. Integration tests and end-to-end flows

Each generation builds on the merged result of the previous one. This means the next prompt can reference code that already exists in the repository.

### Managing Generation Dependencies

- Merge each Blitzy PR before starting the next generation for the same area of the codebase.
- If two generations touch different areas, they can run in parallel (see Module 16, Pattern 2).
- When a later generation depends on an earlier one, reference the merged code explicitly in your prompt so Blitzy has the right context.

### The Iterative Cycle

Each step in the sequence follows the same cycle:

**Prompt** -- Write a clear, scoped prompt for the next unit of work.
**AAP** -- Review the Automated Action Plan to confirm Blitzy's approach.
**Generate** -- Let Blitzy produce the code.
**Review** -- Review the PR using your team's standard process.
**Merge** -- Merge the PR into your target branch.
**Next prompt** -- Write the next prompt, now building on the merged code.

### Handling Scope That Spans Multiple Generations

For work that spans several generations:
- Maintain a running document of what has been completed and what remains.
- Reference previous generations in your prompts: "Building on the User model added in PR #42, add the authentication endpoints."
- Review the cumulative state of the codebase periodically, not just individual PRs.

## Hands-on Exercise

Take a real epic or large feature from your backlog and plan its execution through Blitzy:

1. Select an epic that involves at least 3 distinct layers (e.g., data, API, UI).
2. Break it into 3-5 sequential Blitzy generations. For each, write a one-sentence scope description.
3. Order the generations to respect dependencies. Draw the dependency chain.
4. Write the full prompt for the first generation.
5. For each subsequent generation, list what it depends on from the previous generation's output.

## Checkpoint
1. What makes a work unit "Blitzy-sized" -- what are the signs it is too large or too small?
2. Why should you merge each PR before starting the next generation in the same codebase area?
3. In what order should you typically sequence data model, API, and UI generations?
4. How do you maintain context across multiple sequential generations?
5. When can two generations safely run in parallel instead of sequentially?

## Further Reading
- [SDLC Integration](~/Lab/Work/Blitzy/archie-docs/sdlc-integration.mdx)
