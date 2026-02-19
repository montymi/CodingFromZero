# Module 19: Project Guides & Handoff

| | |
|---|---|
| **Audience** | All Executives |
| **Prerequisites** | Module 3 |
| **Duration** | 30 min |

## Learning Objectives
By the end of this module, you will be able to:
1. Locate and navigate Project Guide documentation
2. Extract key information for team handoff
3. Create a knowledge transfer plan using Project Guide content
4. Supplement auto-generated docs with team-specific context

## Key Concepts

### What Project Guides Are

Project Guides are comprehensive documentation automatically generated alongside your code. Every Blitzy generation produces not just code and tests, but a guide that explains what was built and why.

This documentation is created at generation time, so it reflects the actual implementation rather than an aspirational design doc.

### Project Guide Contents

A typical Project Guide includes:

- **Architecture decisions:** Why the code is structured the way it is, what patterns were used, and what tradeoffs were made.
- **File structure:** An overview of new and modified files, what each one does, and how they relate to each other.
- **Key components:** Detailed descriptions of the main classes, functions, and modules introduced or changed.
- **Testing instructions:** How to run the tests, what they cover, and how to verify the implementation works as expected.
- **Next steps:** Suggestions for follow-up work, known limitations, and areas that may need attention.

### Using Project Guides for Team Handoff

When a Blitzy-generated feature needs to be maintained by your team, the Project Guide serves as the starting point for knowledge transfer. Instead of asking "who wrote this and what were they thinking," the guide provides that context directly.

### Knowledge Transfer Workflow

1. **Review the Project Guide:** Read through the guide to understand the architecture and key decisions.
2. **Walkthrough with the team:** Use the guide as the basis for a team walkthrough session. Focus on areas the team will need to modify or extend.
3. **Update internal docs:** Incorporate relevant sections into your team's existing documentation (runbooks, architecture docs, onboarding guides).

### Living Documentation

Project Guides evolve with each generation. When you refine or extend a feature through additional Blitzy generations, the guide is updated to reflect the latest state. This means documentation stays current without manual effort.

### Best Practices

- **Treat guides as starting points.** They capture what Blitzy built, but your team has context that Blitzy does not -- business rules, operational concerns, team conventions.
- **Supplement with team-specific context.** Add notes about deployment procedures, monitoring, on-call responsibilities, and integration points with systems Blitzy does not know about.
- **Archive guides for reference.** Even after you have incorporated the content into your own docs, keep the original guide accessible for future reference.

## Hands-on Exercise

Review and plan a handoff using a Project Guide:

1. Open the Project Guide from a recent Blitzy generation in your workspace.
2. Read through each section and identify the 3 sections most useful for team handoff.
3. Note any gaps -- information your team would need that the guide does not cover.
4. Draft a brief knowledge transfer outline for your team:
   - What to read before the walkthrough
   - Key topics to cover in the live session
   - Action items for updating internal documentation

## Checkpoint
1. What types of information does a Project Guide typically contain?
2. How do Project Guides stay current across multiple generations?
3. What are the three steps in the knowledge transfer workflow?
4. Why should you supplement Project Guides with team-specific context?

## Further Reading
- [Project Guide Review](~/Lab/Work/Blitzy/archie-docs/project-lifecycle/project-guide-review.mdx)
