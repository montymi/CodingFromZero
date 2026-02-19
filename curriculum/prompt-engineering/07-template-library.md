# Module 7: Template Library

| | |
|---|---|
| **Audience** | All Executives |
| **Prerequisites** | Module 4 |
| **Duration** | 30 min |

## Learning Objectives
By the end of this module, you will be able to:
1. Navigate the template library and find relevant templates for any task
2. Distinguish between templates and boosters and explain when each is used
3. Select appropriate templates for common development tasks
4. Combine templates with boosters for enhanced, more comprehensive results

## Key Concepts

### What Are Templates?

Templates are pre-built prompt structures for common development tasks. Instead of writing a generation prompt from scratch every time, you start with a template that already includes the recommended sections, placeholder text, and guidance for what to fill in.

Templates save time and enforce consistency. They ensure you do not forget critical sections (like testing requirements or error handling) that are easy to overlook when writing prompts from scratch.

### Template Categories

Blitzy organizes templates into three categories based on the type of work they support.

#### Feature & Product Development

These templates are for building new things.

| Template | Use When | Key Sections |
|---|---|---|
| **New Product** | Starting a project from scratch with no existing codebase | Tech stack selection, architecture decisions, project scaffolding |
| **New Feature** | Adding functionality to an existing backend or full-stack codebase | Primary objective, integration points, data model changes |
| **New Frontend Feature** | Adding UI components, pages, or client-side functionality | Component hierarchy, state management, design specs |
| **User Story Generation** | Generating user stories from high-level requirements | Persona definitions, acceptance criteria, story mapping |

**When to choose New Feature vs New Frontend Feature:** Use New Feature when the work involves backend logic, API changes, or full-stack changes. Use New Frontend Feature when the work is purely UI -- new components, pages, or client-side interactions with no backend changes.

#### Code Quality & Maintenance

These templates are for improving and maintaining existing code.

| Template | Use When | Key Sections |
|---|---|---|
| **Bug Fix** | Fixing a defect with known symptoms or reproduction steps | Current behavior, expected behavior, reproduction steps |
| **Refactor** | Restructuring code without changing external behavior | Scope of change, preservation constraints, migration plan |
| **Fix Security Vulnerabilities** | Addressing known security issues (CVEs, audit findings) | Vulnerability details, severity, remediation requirements |
| **Add Testing** | Writing tests for existing untested or under-tested code | Coverage targets, test scenarios, test infrastructure |

**When to choose Bug Fix vs Refactor:** Use Bug Fix when something is broken and needs to produce a different result. Use Refactor when the code works correctly but needs structural improvement (readability, performance, maintainability).

#### Documentation & Onboarding

These templates are for understanding and documenting code.

| Template | Use When | Key Sections |
|---|---|---|
| **Codebase Ingestion** | Onboarding Blitzy to an existing codebase (see Module 5) | Architecture, patterns, domain terminology, constraints |
| **Document Code** | Generating documentation for existing code | Audience, scope, format, detail level |

### What Are Boosters?

Boosters are additional prompt modifiers that enhance the quality and thoroughness of a generation. While a template defines *what* you are building, a booster defines *how thoroughly* Blitzy should analyze and validate the work.

Think of boosters as checklists that Blitzy runs alongside the main generation task. They add depth without changing the core objective.

### Available Boosters

| Booster | What It Does |
|---|---|
| **Enforce Code Style** | Ensures generated code follows your project's style guide, linting rules, and naming conventions |
| **Map User Journeys** | Traces how users interact with the feature end-to-end, identifying gaps in the flow |
| **Analyze Performance Impact** | Evaluates the performance implications of the change (query complexity, memory usage, response times) |
| **Catalog Security Vulnerabilities** | Scans for potential security issues in the generated code (injection, auth bypass, data exposure) |
| **Assess Change Risks** | Identifies what could break as a result of the change and flags high-risk areas |
| **Preserve Backward Compatibility** | Verifies that existing APIs, contracts, and integrations remain functional |
| **Require Test Coverage** | Enforces minimum test coverage thresholds and validates test quality |
| **Document Code Explainability** | Generates inline documentation and explanatory comments for complex logic |
| **Identify Workflow Gaps** | Detects missing steps in business workflows (e.g., missing approval step, unhandled state transition) |
| **Document API Consumer Paths** | Maps how external consumers use your APIs and ensures changes do not break their integrations |

### Combining Templates with Boosters

Templates and boosters are designed to work together. A template defines the task; boosters add layers of analysis and validation.

**Example: New Feature + Boosters**

You want to add a payment processing feature. You start with the **New Feature** template and add:
- **Catalog Security Vulnerabilities** -- because payment processing involves sensitive financial data
- **Require Test Coverage** -- because payment logic must be thoroughly tested
- **Assess Change Risks** -- because integrating with a new payment provider could affect existing checkout flows

The result is a prompt that not only describes the feature but also ensures Blitzy proactively addresses security, testing, and risk.

**Example: Refactor + Boosters**

You want to refactor a monolithic service into microservices. You start with the **Refactor** template and add:
- **Preserve Backward Compatibility** -- because existing API consumers must not break
- **Analyze Performance Impact** -- because splitting a service introduces network calls
- **Document API Consumer Paths** -- because you need to understand who depends on what before making changes

### Choosing the Right Combination

Use this decision process:

1. **Pick the template** that matches your task type (feature, bug fix, refactor, etc.).
2. **Ask: what could go wrong?** Add boosters that address those risks.
3. **Ask: what quality attributes matter most?** Add boosters that enforce those attributes.
4. **Keep it focused.** Two to three boosters per prompt is typical. Adding every booster dilutes focus.

### Customizing Templates

Templates are starting points, not rigid forms. Customize them by:

- **Removing sections** that do not apply to your task (e.g., remove the "Data Model Changes" section if your feature does not touch the database)
- **Adding sections** for concerns specific to your project (e.g., "Accessibility Requirements" for a frontend feature)
- **Rewriting placeholder text** with specific details from your project and domain
- **Applying the Golden Rules** from Module 4 to strengthen every section

The goal is a prompt that is specific to your task, not a generic template with blanks filled in.

## Hands-on Exercise

**Explore and Apply the Template Library**

1. Open the template library in Blitzy.
2. Browse all available templates. Read the description and section headers for each one.
3. Choose a template that matches a real task from your current project (or invent a realistic scenario).
4. Fill in the template with specific details. Apply the Golden Rules from Module 4 to each section.
5. Select at least one booster that addresses a risk or quality concern for your task. Add it to the prompt.
6. Review the complete prompt. Does it cover the objective, scope, constraints, and success criteria?
7. Submit the prompt to Blitzy and review the resulting AAP.

## Checkpoint
1. What is the difference between a template and a booster?
2. You need to fix a security vulnerability in your authentication module. Which template would you use, and which booster would you add?
3. When would you choose the New Product template over the New Feature template?
4. A colleague adds all 10 boosters to a single prompt. Why might this be counterproductive?
5. Name three boosters you would combine with the Refactor template when splitting a monolithic service, and explain why each is relevant.

## Further Reading
- [Templates Overview](~/Lab/Work/Blitzy/archie-docs/templates.mdx)
- [Template Subdirectories](~/Lab/Work/Blitzy/archie-docs/templates/)
