# Module 16: Blitzy in Your Dev Workflow

| | |
|---|---|
| **Audience** | All Executives |
| **Prerequisites** | Module 3 |
| **Duration** | 60 min |

## Learning Objectives
By the end of this module, you will be able to:
1. Describe the 3 integration patterns and when to use each
2. Identify sprint items suitable for Blitzy acceleration
3. Plan a parallel project strategy for technical debt reduction
4. Measure the impact of Blitzy integration on team metrics

## Key Concepts

### How Blitzy Fits Into Your Existing SDLC

Blitzy augments your existing software development lifecycle -- it does not replace it. Your team keeps its current processes, tools, and review standards. Blitzy slots in as an accelerator for well-defined work, operating within the guardrails your team already has in place.

The three patterns below give you a framework for deciding how and where to integrate Blitzy into your workflow.

### Pattern 1: Sprint Acceleration

Use Blitzy to accelerate delivery within existing sprints. This is the most common starting point for teams new to Blitzy.

**How it works:**
- During sprint planning, identify items suitable for Blitzy: well-defined features, refactors, and test additions work best.
- Submit prompts early in the sprint so generated code is available for review mid-sprint.
- Review AAPs (Automated Action Plans) as they are produced, providing feedback before full generation.
- Merge Blitzy PRs at your normal sprint pace -- no need to rush the review process.

**Best suited for:** Teams with stable sprint cadences who want to increase throughput without changing their workflow.

### Pattern 2: Parallel Projects

Run multiple Blitzy generations concurrently to tackle work that would otherwise sit in the backlog.

**How it works:**
- Identify independent workstreams: technical debt reduction, cross-cutting changes (e.g., logging, error handling), or exploring alternative implementations.
- Submit multiple prompts targeting different areas of the codebase.
- Manage multiple PRs from Blitzy branches, reviewing and merging as each completes.

**Best suited for:** Teams with significant backlogs of well-understood work, or teams exploring multiple approaches to a problem.

### Pattern 3: Code Quality

Use Blitzy for systematic quality improvements across your codebase.

**How it works:**
- Target specific quality dimensions: add testing, fix security vulnerabilities, document code, or refactor legacy modules.
- Use a template-driven approach with Code Quality templates and boosters to ensure consistency.
- Work through the codebase methodically, module by module.

**Best suited for:** Teams preparing for audits, onboarding new members, or paying down accumulated technical debt.

### Choosing the Right Pattern

Consider your team's immediate priorities:
- **Shipping faster?** Start with Sprint Acceleration.
- **Clearing a backlog?** Use Parallel Projects.
- **Improving maintainability?** Apply Code Quality systematically.

Most teams begin with one pattern and adopt others as they gain confidence.

### Measuring Impact

Track these metrics to understand Blitzy's effect on your team:
- **Velocity changes:** Story points completed per sprint before and after adoption.
- **Code quality metrics:** Test coverage, static analysis findings, documentation coverage.
- **Developer satisfaction:** Survey your team on time spent on tedious vs. creative work.

## Hands-on Exercise

Audit your current sprint backlog and create an integration plan:

1. Open your team's current sprint board.
2. Identify 3 items suitable for **Sprint Acceleration** (well-defined, self-contained features or refactors).
3. Identify 3 items suitable for **Parallel Projects** (independent workstreams, tech debt, or cross-cutting concerns).
4. Identify 3 items suitable for **Code Quality** (testing gaps, documentation, security fixes).
5. For your next sprint, create a plan that applies at least one pattern. Define which items will use Blitzy, when prompts will be submitted, and who will review the generated PRs.

## Checkpoint
1. What are the three integration patterns, and when is each most appropriate?
2. What characteristics make a sprint item a good candidate for Blitzy acceleration?
3. How does the Parallel Projects pattern differ from Sprint Acceleration in terms of workflow?
4. What metrics should you track to measure the impact of Blitzy integration?

## Further Reading
- [SDLC Integration](~/Lab/Work/Blitzy/archie-docs/sdlc-integration.mdx)
