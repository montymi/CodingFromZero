# Module 1: Platform Overview

| | |
|---|---|
| **Audience** | All Executives |
| **Prerequisites** | None |
| **Duration** | 30-45 min |

## Learning Objectives

By the end of this module, you will be able to:
1. Explain what Blitzy is and its core value proposition
2. Identify at least 3 use cases relevant to your organization
3. Describe the human-in-the-loop model and why it matters
4. Articulate the ROI case for AI-Native development

## Key Concepts

### What Is Blitzy?

Blitzy is an AI-Native development platform that turns months of engineering work into days. Rather than replacing developers, Blitzy augments engineering teams by autonomously generating production-quality code while keeping humans in control at every decision point.

### Use Cases

Blitzy addresses four primary categories of engineering work:

- **Greenfield Products** — Stand up entirely new applications from a natural-language prompt. Blitzy generates architecture, code, tests, and documentation from scratch.
- **Legacy Modernization** — Ingest an existing codebase and incrementally modernize it. Blitzy understands the current architecture and generates changes that respect existing conventions.
- **Technical Debt** — Target specific areas of technical debt (outdated dependencies, missing tests, poor abstractions) and generate focused improvements.
- **Cross-Codebase Changes** — Apply sweeping changes (library upgrades, API migrations, design-system rollouts) across large or multiple repositories consistently.

### What Makes Blitzy Different

Four capabilities distinguish Blitzy from other AI coding tools:

1. **Codebase Understanding** — Blitzy ingests your entire codebase and builds a deep model of its architecture, patterns, and conventions before generating a single line of code.
2. **Autonomous Generation** — Rather than suggesting snippets, Blitzy generates complete, production-ready features including code, tests, and documentation.
3. **Convention Matching** — Generated code follows the naming conventions, folder structures, and architectural patterns already present in your project.
4. **Living Artifacts** — Technical Specifications, Agent Action Plans, and Project Guides are continuously updated artifacts that stay in sync with the codebase.

### The Human-in-the-Loop Model

Blitzy is designed so that humans review and approve at every critical stage:

- **Technical Specification Review** — After ingesting a codebase, Blitzy produces a Technical Specification. Engineers review it for accuracy before any generation begins.
- **Agent Action Plan (AAP) Review** — Before generating code, Blitzy presents a detailed plan of what it intends to build. Stakeholders approve, edit, or reject individual items.
- **Pull Request Review** — All generated code is delivered as a standard pull request. Teams use their normal review and merge process.

This model ensures that AI accelerates delivery without sacrificing oversight or quality.

### ROI Discussion

The return on investment from AI-Native development comes from several reinforcing factors:

- **Time Savings** — Tasks that previously took weeks of engineering effort can be completed in hours or days.
- **Developer Productivity** — Engineers spend less time on boilerplate and repetitive work, freeing them for higher-value design and architecture decisions.
- **Reduced Technical Debt** — Because Blitzy generates code that follows existing conventions and includes tests, teams accumulate less unintentional debt over time.

### Key Platform Concepts

Familiarize yourself with these terms, which appear throughout the platform:

- **Ingestion** — The process of Blitzy reading and understanding an existing codebase.
- **Technical Specification** — A structured document Blitzy produces after ingestion, capturing the architecture, dependencies, and conventions of a project.
- **Agent Action Plan (AAP)** — A step-by-step plan Blitzy creates before generating code, detailing what files it will create or modify and why.
- **Project Guide** — A living reference document generated alongside code that describes the project's architecture, setup, and usage.
- **Runtime Validation** — Automated checks Blitzy performs during generation to verify that produced code compiles, passes tests, and meets quality gates.

## Hands-on Exercise

1. Log into the Blitzy platform.
2. Explore the landing page and read through the available project templates.
3. Review the list of use cases presented on the platform.
4. Identify which use cases (greenfield, legacy modernization, technical debt, cross-codebase changes) are most relevant to your team's current priorities.
5. Write down 2-3 specific projects in your organization that could benefit from Blitzy.

## Checkpoint

1. In your own words, what problem does Blitzy solve and how does it differ from a code-completion tool?
2. At which three stages does a human review and approve Blitzy's output?
3. Name two use cases from the list above that apply to a project your team is currently working on, and explain why.

## Further Reading

- [Introduction to Blitzy](~/Lab/Work/Blitzy/archie-docs/introduction.mdx)
- [Documentation Index](~/Lab/Work/Blitzy/archie-docs/index.mdx)
