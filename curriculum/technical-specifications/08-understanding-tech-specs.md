# Module 8: Understanding Tech Specs

| | |
|---|---|
| **Audience** | Technical Leaders |
| **Prerequisites** | Module 5 |
| **Duration** | 45 min |

## Learning Objectives
By the end of this module, you will be able to:
1. Navigate the Knowledge Base to find and browse technical specifications
2. Identify the 9 sections of a technical specification
3. Explain how specs relate to ingestion prompts and code generation quality
4. Use spec content to write better generation prompts

## Key Concepts

### What Is a Technical Specification?

A Technical Specification is a comprehensive knowledge base document that Blitzy generates after ingesting your codebase. It captures the essential characteristics of your project — architecture, patterns, conventions, and constraints — so that Blitzy can generate code that fits naturally into your existing system.

Think of it as Blitzy's understanding of your project, written down in a structured format you can review and refine.

### The 9-Section Format

Every technical specification follows a consistent 9-section structure:

1. **Architecture Overview** — High-level system design, major components, and how they interact. This section captures the "big picture" of your codebase.
2. **Patterns** — Recurring design patterns Blitzy has identified (e.g., repository pattern, service layers, event-driven communication).
3. **Conventions** — Coding style, naming conventions, file naming, and structural norms your team follows.
4. **Constraints** — Technical limitations, compatibility requirements, performance boundaries, and hard rules the system must respect.
5. **Domain Terminology** — Business and domain-specific terms used in the codebase, mapped to their meanings and usage contexts.
6. **File Organization** — Directory structure, module boundaries, and where different types of code live.
7. **Dependencies** — External libraries, internal packages, and their roles within the system.
8. **Testing Approach** — Testing frameworks in use, test organization, coverage expectations, and testing patterns.
9. **Deployment Considerations** — Build processes, environment configurations, CI/CD patterns, and deployment targets.

### How the Knowledge Base Stores and Presents Specs

The Knowledge Base is the central repository where all technical specifications live. Each project has its own spec, and specs are versioned alongside your project iterations. You can access the Knowledge Base from the project dashboard and browse specs by project.

Specs are presented section-by-section with collapsible panels, making it easy to jump to the area you need without scrolling through the entire document.

### Navigating Specs

Effective navigation is key to getting value from specs:

- **Searching** — Use the Knowledge Base search to find specific terms, patterns, or conventions across your spec.
- **Browsing sections** — Expand and collapse individual sections to focus on what matters for your current task.
- **Comparing branches** — When working with multiple branches, compare specs side-by-side to understand how different branches have diverged architecturally.

### How Specs Evolve Over Time

Technical specifications are not static. They persist across iterations and improve as Blitzy processes more of your codebase and receives better ingestion prompts. Each re-ingestion can refine and deepen the spec, capturing nuances that earlier passes may have missed.

This means your first spec is a starting point, not a final product. Plan to revisit and refine it.

### Ingestion Quality and Spec Quality

The quality of your technical specification is directly tied to the quality of your ingestion process. If Blitzy ingests only a partial codebase or receives vague ingestion prompts, the resulting spec will have gaps. Conversely, thorough ingestion with clear, detailed prompts produces specs that accurately reflect your system.

Key factors that affect spec quality:
- Completeness of the ingested codebase
- Clarity of ingestion prompts
- Presence of existing documentation in the repo
- Consistency of the codebase itself

### Using Specs to Inform Generation Prompts

One of the most powerful uses of a tech spec is as a reference when writing generation prompts. Before asking Blitzy to generate code, review the relevant spec sections to:

- Confirm the architectural patterns Blitzy will follow
- Verify that conventions are correctly captured
- Identify constraints that should be respected
- Reference domain terminology to use precise language in your prompt

This creates a feedback loop: better specs lead to better prompts, which lead to better generated code.

## Hands-on Exercise

1. Open an existing project in Blitzy and navigate to the Knowledge Base.
2. Locate the project's Technical Specification.
3. Expand each of the 9 sections and read through the content.
4. For each section, note whether the content accurately reflects your understanding of the project.
5. Identify one area where the spec could be refined — perhaps a missing pattern, an incorrect convention, or an incomplete dependency list.
6. Write a brief note (2-3 sentences) describing what is missing or inaccurate and how you would improve it.

## Checkpoint
1. What is a Technical Specification in Blitzy, and when is it generated?
2. Name at least 5 of the 9 sections in a tech spec.
3. How does the quality of ingestion prompts affect the resulting tech spec?
4. Why would you review a tech spec before writing a generation prompt?
5. How do specs change over time as a project evolves?

## Further Reading
- [Knowledge Base](~/Lab/Work/Blitzy/archie-docs/platform/knowledge-base.mdx)
- [Tech Spec Review](~/Lab/Work/Blitzy/archie-docs/project-lifecycle/tech-spec-review.mdx)
