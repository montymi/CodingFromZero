# Module 9: Reviewing & Refining Specs

| | |
|---|---|
| **Audience** | Technical Leaders |
| **Prerequisites** | Module 8 |
| **Duration** | 45 min |

## Learning Objectives
By the end of this module, you will be able to:
1. Identify common gaps and inaccuracies in generated tech specs
2. Develop a systematic review checklist for spec validation
3. Refine specs by updating ingestion prompts and re-ingesting
4. Add domain-specific context that Blitzy cannot infer automatically

## Key Concepts

### Why Spec Review Matters

Garbage in, garbage out. The technical specification is the foundation Blitzy uses to generate code, so any inaccuracy or gap in the spec will propagate into the generated output. A spec that misidentifies your architecture pattern will produce code that follows the wrong pattern. A spec missing a critical constraint will generate code that violates it.

Investing time in spec review pays dividends across every generation cycle that follows.

### Common Gaps to Look For

When reviewing a tech spec, watch for these frequent issues:

- **Missing architectural patterns** — The spec may capture surface-level structure but miss deeper patterns like CQRS, event sourcing, or domain-driven design boundaries.
- **Incorrect domain terminology** — Automated ingestion can misinterpret or omit business-specific terms, especially when the codebase uses abbreviations or internal jargon.
- **Outdated conventions** — If the codebase has evolved over time, the spec might reflect legacy conventions alongside current ones without distinguishing between them.
- **Missing constraints** — Performance requirements, compliance rules, and compatibility mandates are often implicit in a codebase and may not be captured automatically.
- **Incomplete dependency mapping** — Internal dependencies between modules may be partially captured, especially when dependency injection or dynamic imports are used.

### Adding Domain Context

Some knowledge cannot be inferred from code alone. You will need to manually add:

- **Business rules** — Logic that drives decisions in the system but may not be explicitly documented in code comments.
- **Team conventions** — Agreements your team has made that are not enforced by linters or formatters (e.g., "we never use inheritance for X").
- **Compliance requirements** — Regulatory or security constraints that must be respected (e.g., PII handling, data residency).
- **Historical context** — Why certain architectural decisions were made, which informs future generation.

This domain context bridges the gap between what Blitzy can observe in code and what your team knows implicitly.

### The Refinement Workflow

Spec refinement follows a clear cycle:

1. **Identify a gap** — Find a section that is incomplete, inaccurate, or missing context.
2. **Update the ingestion prompt** — Add or revise the ingestion prompt to guide Blitzy toward capturing the missing information.
3. **Re-ingest** — Run the ingestion process again with the updated prompt.
4. **Verify the spec update** — Check the updated spec to confirm the gap has been addressed.

This cycle can be repeated as many times as needed. Each iteration should produce a more accurate spec.

### Best Practices for Spec Review

- **Review specs with your team** — No single person knows every aspect of a codebase. Have different team members review the sections most relevant to their expertise.
- **Compare against the actual codebase** — Do not review specs in isolation. Have the codebase open alongside the spec to verify claims.
- **Iterate, do not perfect** — Aim for meaningful improvement each cycle rather than trying to make the spec perfect in one pass.
- **Document your review** — Keep notes on what you changed and why, so future reviewers understand the refinement history.

### When to Re-Ingest vs When to Refine Prompts

Not every gap requires a full re-ingestion:

- **Re-ingest when** the codebase itself has changed significantly, when you have added substantial new ingestion prompt content, or when the spec is broadly inaccurate.
- **Refine prompts when** you need to address a specific section, add targeted domain context, or correct a narrow misunderstanding.

A good rule of thumb: if you are changing more than two sections, re-ingest. If you are adjusting one or two specific areas, refine the prompts and re-ingest only those sections if the platform supports it.

## Hands-on Exercise

1. Open the Technical Specification for a real project in Blitzy.
2. Create a review checklist with the following 5 items:
   - Does the architecture overview match the actual system design?
   - Are all major design patterns correctly identified?
   - Is the domain terminology accurate and complete?
   - Are constraints (performance, compliance, compatibility) captured?
   - Does the testing approach reflect your team's actual practices?
3. Walk through the spec using your checklist.
4. Identify at least 2 gaps — areas where the spec is incomplete or inaccurate.
5. For each gap, write updated ingestion prompt content that would address the issue.
6. If time permits, re-ingest with your updated prompts and verify the spec has improved.

## Checkpoint
1. Why does spec quality directly affect code generation quality?
2. Name 3 common types of gaps found in auto-generated tech specs.
3. What kind of domain context must be added manually because Blitzy cannot infer it from code?
4. Describe the 4-step refinement workflow for improving a tech spec.
5. When should you re-ingest the full codebase versus refining specific prompts?

## Further Reading
- [Tech Spec Review](~/Lab/Work/Blitzy/archie-docs/project-lifecycle/tech-spec-review.mdx)
