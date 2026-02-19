# Module 20: Advanced Prompt Patterns

| | |
|---|---|
| **Audience** | Technical Leaders |
| **Prerequisites** | Module 7 (Template Library), Module 11 (AAP Refinement) |
| **Duration** | 60 min |

## Learning Objectives
By the end of this module, you will be able to:
1. Write effective prompts for migrations and framework upgrades
2. Handle cross-cutting concerns that span multiple modules
3. Combine templates with boosters for comprehensive code generation
4. Select the right booster combination for different project needs

## Key Concepts

### Beyond Basic Feature Development

Most prompt guidance focuses on straightforward feature work: describe what you want, pick a template, generate code. But real-world projects involve migrations, cross-cutting concerns, and scenarios where a single template is not enough. This module covers the advanced patterns that handle these complex cases.

### Migration Prompts

Migrations -- database migrations, framework upgrades, API version migrations -- require prompts that are more structured than typical feature prompts because they involve transforming existing code rather than creating new code.

**Key principles for migration prompts:**
- **Specify source and target states explicitly.** Do not say "upgrade the database." Say "migrate from PostgreSQL 14 with schema X to PostgreSQL 16 with schema Y."
- **Define a rollback strategy.** Every migration prompt should include what happens if the migration fails partway through. Blitzy can generate rollback scripts if you ask for them.
- **Include data validation.** Specify how to verify that data integrity is preserved after the migration. Request validation queries or test suites that confirm correctness.

**Example migration prompt structure:**
```
Migrate [component] from [source state] to [target state].

Source: [version, schema, or framework details]
Target: [version, schema, or framework details]

Requirements:
- Preserve all existing [data/functionality/API contracts]
- Generate rollback scripts for each migration step
- Include validation checks that confirm [specific correctness criteria]
- Handle [specific edge cases relevant to this migration]
```

### Cross-Cutting Concerns

Cross-cutting concerns are patterns that span multiple modules in your codebase: logging, authentication, error handling, monitoring, caching. These are difficult to prompt for because they touch many files and must remain consistent.

**Key principles for cross-cutting prompts:**
- **Reference existing patterns.** If your codebase already has a logging pattern, tell Blitzy exactly where it is and to follow it.
- **Specify all affected areas exhaustively.** Do not assume Blitzy will find every place that needs updating. List the modules, services, or layers that should be modified.
- **Use boosters for consistency.** The Enforce Code Style Patterns booster is particularly valuable here -- it ensures the cross-cutting concern is implemented the same way everywhere.

### Multi-Template Combinations

The most powerful technique in Blitzy prompt engineering is stacking a primary template with multiple boosters. A booster augments the primary template's output with additional analysis, checks, or documentation.

**Effective combinations:**

| Primary Template | Boosters | Use Case |
|---|---|---|
| New Feature | Require Test Coverage + Enforce Code Style + Assess Change Risks | Feature development with full quality gates |
| Refactor | Preserve Backward Compatibility + Analyze Performance Impact | Safe refactoring with measurable outcomes |
| Bug Fix | Catalog Security Vulnerabilities + Document Code Explainability | Thorough bug resolution with security awareness |

### Available Boosters (10 Total)

1. **Enforce Code Style Patterns** -- Ensures generated code follows your project's style conventions
2. **Map User Journeys** -- Traces how changes affect end-user workflows
3. **Analyze Performance Impact** -- Evaluates performance implications of generated code
4. **Catalog Security Vulnerabilities** -- Identifies potential security issues in the generation
5. **Assess Change Risks** -- Evaluates the risk profile of proposed changes
6. **Preserve Backward Compatibility** -- Ensures changes do not break existing interfaces
7. **Require Test Coverage** -- Generates tests alongside implementation code
8. **Document Code Explainability** -- Produces clear documentation for generated code
9. **Identify Workflow Gaps** -- Finds missing steps or edge cases in workflows
10. **Document API Consumer Paths** -- Maps how API consumers will interact with changes

### When to Use Which Booster: A Decision Framework

Ask these questions to select the right boosters:

- **Is this a public-facing API change?** Add Preserve Backward Compatibility and Document API Consumer Paths.
- **Is this performance-sensitive code?** Add Analyze Performance Impact.
- **Does this touch authentication, payments, or user data?** Add Catalog Security Vulnerabilities.
- **Is the team unfamiliar with this area of the codebase?** Add Document Code Explainability and Assess Change Risks.
- **Is this going through formal code review?** Add Require Test Coverage and Enforce Code Style Patterns.
- **Does this affect user-facing workflows?** Add Map User Journeys and Identify Workflow Gaps.

As a general rule, use 2-3 boosters per generation. More than 3 can dilute focus and increase generation time without proportional benefit.

### Prompt Layering

For the most complex scenarios, build your prompt incrementally:

1. **Start with the core task.** Write a clear prompt for the primary template.
2. **Add context.** Include relevant codebase context, constraints, and requirements.
3. **Layer in boosters.** Select boosters based on the decision framework above.
4. **Review and trim.** Remove any redundant instructions -- boosters already handle certain checks, so you do not need to duplicate them in your prompt text.

## Hands-on Exercise

Design a multi-template prompt for one of the following scenarios (pick the one closest to your work):

1. **Scenario A:** Adding a new REST endpoint that requires authentication, input validation, database access, and test coverage.
2. **Scenario B:** Refactoring a legacy service to use a new framework while preserving all existing API contracts.
3. **Scenario C:** Fixing a security vulnerability that spans multiple services.

**Steps:**
1. Choose a primary template from the Blitzy template library.
2. Select 2-3 boosters from the list above using the decision framework.
3. Write the full prompt, including migration/cross-cutting details if applicable.
4. Submit the prompt to Blitzy and review the AAP.
5. Now remove the boosters and submit the same core prompt without them.
6. Compare the two AAPs: What did the boosters add? What quality improvements do you see?

## Checkpoint
1. What three elements should every migration prompt include?
2. Why is it important to specify all affected areas exhaustively when prompting for cross-cutting concerns?
3. When would you use the Preserve Backward Compatibility booster versus the Assess Change Risks booster?
4. What is the recommended maximum number of boosters per generation, and why?
5. Describe the prompt layering process in your own words.

## Further Reading
- [Analyze Performance Impact](~/Lab/Work/Blitzy/archie-docs/templates/boosters/analyze-performance-impact.mdx)
- [Assess Change Risks](~/Lab/Work/Blitzy/archie-docs/templates/boosters/assess-change-risks.mdx)
- [Catalog Security Vulnerabilities](~/Lab/Work/Blitzy/archie-docs/templates/boosters/catalog-security-vulnerabilities.mdx)
- [Document API Consumer Paths](~/Lab/Work/Blitzy/archie-docs/templates/boosters/document-api-consumer-paths.mdx)
- [Document Code Explainability](~/Lab/Work/Blitzy/archie-docs/templates/boosters/document-code-explainability.mdx)
- [Enforce Code Style Patterns](~/Lab/Work/Blitzy/archie-docs/templates/boosters/enforce-code-style-patterns.mdx)
- [Identify Workflow Gaps](~/Lab/Work/Blitzy/archie-docs/templates/boosters/identify-workflow-gaps.mdx)
- [Map User Journeys](~/Lab/Work/Blitzy/archie-docs/templates/boosters/map-user-journeys.mdx)
- [Preserve Backward Compatibility](~/Lab/Work/Blitzy/archie-docs/templates/boosters/preserve-backward-compatibility.mdx)
- [Require Test Coverage](~/Lab/Work/Blitzy/archie-docs/templates/boosters/require-test-coverage.mdx)
