# Module 18: Code Review & Iteration

| | |
|---|---|
| **Audience** | Technical (required), Business (overview) |
| **Prerequisites** | Module 10 |
| **Duration** | 45 min |

## Learning Objectives
By the end of this module, you will be able to:
1. Apply the merge/close/refine decision framework to Blitzy PRs
2. Use the refinement workflow to iterate on generated code
3. Resolve merge conflicts between Blitzy branches and target branches
4. Conduct effective code reviews of AI-generated code

## Key Concepts

### PR Review Workflow for Blitzy-Generated Code

Every Blitzy generation produces a pull request. Your team reviews it using your standard process, but with three explicit actions available: merge, close, or refine.

### Three Actions on a Blitzy PR

#### Merge

The code meets requirements, tests pass, and it is ready to integrate. Follow your standard team review process -- approvals, CI checks, and any other gates you normally require.

Merge when:
- The generated code aligns with your architecture.
- Tests cover the expected behavior.
- No significant issues remain.

#### Close

The code does not meet your needs and is not worth iterating on. Discard the PR and start fresh with a new, improved prompt.

Close when:
- The approach is fundamentally wrong (wrong architecture, wrong library, wrong pattern).
- Iterating would take longer than regenerating from scratch.
- Requirements have changed since the prompt was submitted.

#### Refine

The code is close but needs changes. Use Blitzy's refinement workflow to iterate without starting over.

Refine when:
- The overall approach is correct but specific details need adjustment.
- Edge cases are missing or handled incorrectly.
- Code style or conventions need updates.
- Test coverage is incomplete.

### Refinement Workflow

When you choose to refine:
1. Provide specific feedback through the platform describing what needs to change.
2. Blitzy generates updated code on the same branch, preserving the work already done.
3. Review the updated PR and repeat if needed.

Be specific in your feedback. "Fix the error handling" is less effective than "The /users endpoint should return a 404 when the user is not found, not a 500."

### Conflict Resolution

When Blitzy's branch conflicts with the target branch, you have three strategies:

- **Rebase:** Rebase the Blitzy branch onto the latest target branch. Best when conflicts are minor.
- **Merge target into Blitzy branch:** Merge the target branch into the Blitzy branch to incorporate recent changes. Best when you want to preserve Blitzy's commit history.
- **Re-generate:** Start a new generation against the latest codebase. Best when the target branch has changed significantly or conflicts are extensive.

### Code Review Best Practices for AI-Generated Code

AI-generated code requires the same scrutiny as human-written code, with extra attention to:

- **Architecture alignment:** Does the code follow your team's established patterns?
- **Edge cases:** AI may handle the happy path well but miss boundary conditions.
- **Test coverage:** Verify tests are meaningful, not just present. Check that they test behavior, not implementation.
- **Security:** Look for hardcoded credentials, SQL injection risks, improper input validation, and overly permissive access controls.

### When to Iterate vs. When to Manually Fix

Not every issue warrants a refinement cycle. Small tweaks -- a renamed variable, a minor formatting change, a one-line bug fix -- may be faster to fix manually in the PR branch. Reserve refinement for changes that affect multiple files or require rethinking a section of the implementation.

## Hands-on Exercise

Practice the review and refinement workflow on the Blitzy platform:

1. Open a Blitzy-generated PR (use a recent generation or create one for this exercise).
2. Review the code, checking for architecture alignment, edge cases, test coverage, and security.
3. Identify at least one area that could be improved.
4. Submit refinement feedback through the platform with specific, actionable instructions.
5. Review the updated PR after Blitzy processes your feedback.
6. If the PR has merge conflicts, resolve them using one of the three strategies covered above.

## Checkpoint
1. When should you close a Blitzy PR rather than refine it?
2. What information should you include in refinement feedback to get the best results?
3. What are the three strategies for resolving merge conflicts on a Blitzy branch?
4. What areas deserve extra attention when reviewing AI-generated code?
5. When is it more efficient to manually fix an issue rather than use the refinement workflow?

## Further Reading
- [Merge a PR](~/Lab/Work/Blitzy/archie-docs/pull-request-review/merge.mdx)
- [Close a PR](~/Lab/Work/Blitzy/archie-docs/pull-request-review/close.mdx)
- [Refine a PR](~/Lab/Work/Blitzy/archie-docs/pull-request-review/refine.mdx)
