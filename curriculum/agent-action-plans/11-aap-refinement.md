# Module 11: AAP Refinement

| | |
|---|---|
| **Audience** | Technical (required), Business (overview) |
| **Prerequisites** | Module 10 |
| **Duration** | 45 min |

## Learning Objectives
By the end of this module, you will be able to:
1. Choose between inline editing and prompt iteration for different scenarios
2. Apply the validation checklist to systematically review AAPs
3. Write effective refinement prompts that address specific AAP issues
4. Iterate efficiently to converge on a high-quality AAP

## Key Concepts

### Two Refinement Approaches

When an AAP needs improvement, you have two distinct tools at your disposal: inline editing and prompt iteration. Choosing the right one depends on the nature and scope of the issue.

Understanding when to use each approach is one of the most important skills for efficient AAP refinement.

### When to Use Inline Editing

Inline editing is best for small, specific changes where you know exactly what the fix should be. You modify the AAP directly in the relevant section.

Good use cases for inline editing:
- **Renaming a file** — The AAP names a file `userController.ts` but your convention is `user.controller.ts`.
- **Adjusting an approach for one component** — The plan uses a class component where your team uses functional components.
- **Adding a missing test** — The testing strategy omits a test for an edge case you want covered.
- **Correcting a dependency version** — The AAP specifies an outdated or incorrect package version.
- **Removing an unnecessary file** — The plan includes a utility file that already exists in your codebase.

Inline editing is fast and precise. Use it when the change is localized and unambiguous.

### When to Use Prompt Iteration

Prompt iteration is best for broader changes where the AAP's direction needs to shift. You write additional prompt guidance, and Blitzy regenerates the AAP.

Good use cases for prompt iteration:
- **Wrong architecture pattern** — The AAP uses a monolithic approach when your system is microservices-based.
- **Missing major feature area** — A significant part of the requested functionality is absent from the plan.
- **Scope needs expansion or narrowing** — The AAP is doing too much or too little relative to your intent.
- **Fundamental approach disagreement** — The implementation methodology does not align with your team's practices.
- **Cross-cutting concerns** — Issues that affect multiple sections of the AAP simultaneously.

Prompt iteration regenerates the plan, so it is more appropriate when changes ripple across multiple sections.

### The Validation Checklist

Before approving any AAP, run through this systematic checklist:

1. **Scope coverage** — Does the AAP address everything in the original prompt? Does it stay within the boundaries of what was requested?
2. **File completeness** — Are all necessary files listed? Are there files that should not be included? Check for missing test files, configuration files, and migration files.
3. **Pattern consistency** — Do the architecture decisions and implementation approaches align with the patterns already established in the codebase?
4. **Test coverage** — Is the testing strategy comprehensive? Are unit tests, integration tests, and edge cases addressed appropriately for the scope of changes?
5. **Dependency accuracy** — Are all new dependencies justified? Are versions compatible with the existing project? Are there unnecessary additions?
6. **Risk identification** — Does the risk assessment capture the real risks? Are mitigation strategies practical and sufficient?

Work through each item deliberately. Skipping items leads to issues discovered only after code generation.

### The Iterative Refinement Cycle

Refinement is rarely a single pass. Expect to iterate:

1. **Review** — Read through the AAP systematically using the validation checklist.
2. **Identify issues** — Document specific problems with section references and descriptions.
3. **Refine** — Apply inline edits for small issues and prompt iteration for larger ones.
4. **Re-review** — Check that your refinements resolved the issues without introducing new ones.

Most AAPs converge to approval quality within 2-3 refinement cycles. If you find yourself on cycle 4 or beyond, consider whether the original prompt needs to be fundamentally reworked.

### Common Refinement Patterns

These patterns appear frequently and are worth recognizing:

- **Narrowing scope** — The AAP tries to do too much. Refine by explicitly stating what should be excluded: "Do not include user authentication in this plan. Focus only on the profile display page."
- **Adding constraints** — The AAP misses important boundaries. Add them explicitly: "All database queries must use the existing repository pattern. Do not introduce direct SQL."
- **Specifying test scenarios** — The testing strategy is too generic. Get specific: "Include tests for empty input, maximum length input, and special characters in the username field."
- **Clarifying architecture** — The AAP makes assumptions about structure. Correct them: "This service should follow the existing event-driven pattern, publishing to the message bus rather than making direct API calls."

Each pattern involves providing Blitzy with information it did not have or did not correctly infer.

## Hands-on Exercise

1. Open an AAP in Blitzy that has at least one issue (or use a project where you can generate a new AAP).
2. Run through the validation checklist and document any issues you find.
3. Practice **inline editing**: find a small, specific issue (e.g., a wrong file name or missing test) and edit it directly in the AAP.
4. Practice **prompt iteration**: find a larger issue (e.g., a pattern mismatch or missing feature area) and write a refinement prompt to address it. Regenerate the AAP.
5. Compare the results of both approaches. Note how inline editing preserved the rest of the AAP while prompt iteration may have changed multiple sections.
6. If the refined AAP still has issues, go through one more refinement cycle to converge on an approvable plan.

## Checkpoint
1. When should you use inline editing versus prompt iteration to refine an AAP?
2. List the 6 items on the validation checklist.
3. You notice an AAP uses REST endpoints when your project is GraphQL-based. Which refinement approach would you use, and why?
4. What should you do if you are on your fourth refinement cycle and the AAP still has significant issues?
5. Write a refinement prompt that narrows the scope of an AAP that has grown beyond the original request.

## Further Reading
- [Validation Checklist](~/Lab/Work/Blitzy/archie-docs/prompt-engineering/validation-checklist.mdx)
