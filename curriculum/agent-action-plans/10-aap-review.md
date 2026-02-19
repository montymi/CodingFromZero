# Module 10: AAP Review

| | |
|---|---|
| **Audience** | All (required), Technical (deep dive) |
| **Prerequisites** | Module 3 |
| **Duration** | 60 min |

## Learning Objectives
By the end of this module, you will be able to:
1. Identify and explain the 7 sections of an Agent Action Plan
2. Spot at least 5 common red flags in an AAP
3. Choose the correct action (approve/edit/refine/discard) for a given scenario
4. Review an AAP from both business and technical perspectives
5. Provide effective feedback to improve AAP quality

## Key Concepts

### What Is an Agent Action Plan?

An Agent Action Plan (AAP) is the detailed implementation plan Blitzy creates before generating any code. It shows you exactly which files will be created or modified, what approach Blitzy will take, and what architectural decisions are being made. The AAP is your opportunity to review and course-correct before any code is written.

Think of it as a blueprint: you review the blueprint before construction begins, not after.

### The 7 Sections of an AAP

Every AAP follows a consistent 7-section structure:

1. **Overview** — A high-level summary of what the AAP will accomplish, the scope of changes, and the rationale behind the approach.
2. **File Changes** — A detailed list of every file that will be created, modified, or deleted, with descriptions of what changes each file will receive.
3. **Implementation Approach** — The step-by-step plan for how the work will be carried out, including sequencing and methodology.
4. **Architecture Decisions** — Key architectural choices being made and why, including alternatives that were considered.
5. **Testing Strategy** — What tests will be written, what coverage is targeted, and how the changes will be validated.
6. **Dependencies** — New dependencies being introduced, existing ones being modified, and any version considerations.
7. **Risk Assessment** — Potential risks, edge cases, and mitigation strategies the plan accounts for.

### Red Flags to Watch For

When reviewing an AAP, be alert to these warning signs:

- **Scope creep beyond the prompt** — The AAP addresses more than what was asked. If you requested a login page and the AAP includes a full authentication system with password reset, that is scope creep.
- **Missing files** — Files that should logically be included are absent. For example, a new API endpoint with no corresponding test file.
- **Wrong architectural patterns** — The AAP uses patterns inconsistent with the existing codebase (e.g., introducing Redux in a project that uses MobX).
- **Unnecessary complexity** — The approach is overly engineered for the task. A simple CRUD operation should not require five abstraction layers.
- **Missing tests** — The testing strategy is thin or absent, especially for critical business logic.
- **Unacknowledged risks** — The risk assessment section is empty or superficial for changes that clearly carry risk (e.g., database migrations, auth changes).
- **Dependency concerns** — New dependencies are introduced without justification, or version conflicts are not addressed.

### The Decision Framework

After reviewing an AAP, you have four options:

**Approve** — Use this when the AAP accurately reflects your intent, the architecture is sound, and the scope is correct. The plan is ready for code generation.

**Edit Inline** — Use this when small, specific adjustments are needed. Examples: renaming a file, adjusting the approach for one component, adding a missing test case. You modify the AAP directly in the sections that need changes.

**Refine** — Use this when the AAP's direction is right but it needs significant refinement. You provide additional prompt guidance to steer Blitzy toward a better plan, and it regenerates the AAP. Examples: the architecture pattern is close but not quite right, or a major feature area needs more detail.

**Discard** — Use this when the AAP is fundamentally wrong and cannot be salvaged with edits or refinement. Go back and rewrite your prompt from scratch. Examples: the AAP addresses the wrong problem entirely, or the approach is completely misaligned with your system.

### For Business Executives

You do not need to review every line of every file change. Focus on:

- **Scope alignment** — Does the AAP match what was requested? Is it doing too much or too little?
- **Risk assessment** — Are the risks reasonable? Are there business-critical risks that need attention?
- **High-level architecture** — Does the overall approach make sense for the project's goals and timeline?

Your review ensures the plan is strategically sound before technical details are finalized.

### For Technical Executives

Go deeper into the implementation details:

- **File changes** — Review the full list of files. Are the right files being created and modified? Are any missing?
- **Implementation approach** — Is the sequencing logical? Does the methodology align with your team's practices?
- **Testing strategy** — Is coverage adequate? Are edge cases accounted for?
- **Architecture decisions** — Do the choices align with existing patterns? Are the trade-offs well-reasoned?

Your review ensures the plan is technically sound and will produce code that integrates cleanly into the codebase.

## Hands-on Exercise

1. Open a real AAP in Blitzy for an active project.
2. Review the AAP using this framework:
   - **Check scope** — Does the AAP match the original prompt? Identify any scope creep or missing scope.
   - **Review files** — Walk through the file changes list. Are all expected files present? Are any unexpected?
   - **Assess architecture** — Do the architecture decisions align with the existing codebase patterns?
   - **Verify tests** — Is the testing strategy adequate for the changes being made?
3. Document your findings: list any red flags you identified.
4. Make one inline edit to improve the AAP (e.g., add a missing test file, adjust a file name, clarify an approach).
5. Submit your review with the appropriate action (approve, edit, refine, or discard).

## Checkpoint
1. What is the purpose of an AAP, and when in the workflow does it appear?
2. Name all 7 sections of an Agent Action Plan.
3. You are reviewing an AAP and notice it includes a full notification system when you only asked for an email field. What red flag is this, and what action would you take?
4. What is the difference between "refine" and "discard" as review actions?
5. How should a business executive's AAP review differ from a technical executive's review?

## Further Reading
- [AAP Review](~/Lab/Work/Blitzy/archie-docs/project-lifecycle/aap-review.mdx)
