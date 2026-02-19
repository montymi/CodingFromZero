# Module 3: The Blitzy Workflow

| | |
|---|---|
| **Audience** | All Executives |
| **Prerequisites** | Module 2: Navigation Essentials |
| **Duration** | 45 min |

## Learning Objectives

By the end of this module, you will be able to:
1. Distinguish between New Product and Existing Product workflows
2. List all phases in the end-to-end Blitzy lifecycle
3. Explain what happens during code generation
4. Describe the iterative improvement cycle

## Key Concepts

### Two Workflow Paths

Blitzy supports two primary workflows depending on whether you are starting from scratch or working with an existing codebase.

### New Product Workflow

When building something entirely new, the workflow follows this sequence:

1. **Generation Prompt** — You describe what you want to build in natural language. Be as specific as possible about features, technology choices, and constraints.
2. **AAP Review** — Blitzy produces an Agent Action Plan detailing every file it intends to create, the architecture it will follow, and the rationale behind each decision. You review, edit, or approve the plan before any code is written.
3. **Code Generation** — Blitzy autonomously generates the full codebase: application code, tests, configuration, and documentation.
4. **Pull Request** — The generated code is delivered as a standard pull request in your repository. Your team reviews it using your normal process.
5. **Project Guide** — Alongside the code, Blitzy produces a Project Guide, a living document that describes the architecture, setup instructions, and usage patterns of the generated project.

### Existing Product Workflow

When working with an existing codebase, an additional ingestion phase precedes generation:

1. **Ingestion Prompt** — You point Blitzy at your existing repository and describe what you want to change or add.
2. **Tech Spec Review** — Blitzy analyzes the codebase and produces a Technical Specification capturing its architecture, conventions, dependencies, and patterns. You review this specification for accuracy and completeness.
3. **Generation Prompt** — With the codebase understood, you describe the changes you want. Blitzy uses the Technical Specification to ensure generated code fits the existing project.
4. **AAP Review** — Blitzy presents its plan for modifying the codebase. You verify that the proposed changes align with your intent and existing architecture.
5. **Code Generation** — Blitzy generates the changes, respecting existing conventions and patterns.
6. **Pull Request** — Changes are delivered as a pull request showing exactly what was added, modified, or removed.
7. **Project Guide** — The Project Guide is updated to reflect the new state of the codebase.

### What Happens During Code Generation

Code generation is not a single step. Blitzy performs several activities in sequence:

- **Architecture Matching** — Generated code follows the architectural patterns identified during ingestion (or established in the AAP for new products). Folder structure, naming conventions, and design patterns are preserved.
- **Runtime Validation** — As code is generated, Blitzy runs automated checks to verify that the output compiles, passes linting rules, and satisfies test suites. Issues are corrected automatically before delivery.
- **Auto Documentation** — Blitzy generates inline documentation, API references, and updates to the Project Guide alongside the code itself.
- **PR Creation** — Once validation passes, Blitzy creates a pull request on a dedicated branch, ready for human review.

### The Iterative Cycle

Blitzy is designed for iterative development, not one-shot generation. The typical cycle is:

1. Generate a set of changes via a prompt.
2. Review and merge the resulting pull request.
3. Return to Blitzy with the next prompt, building on what was just merged.

Each generation builds on the current state of the repository, so teams can work incrementally: start with a core feature, merge it, then add the next layer of functionality.

### Branch Management

Every generation creates a branch with the naming convention `blitzy-<uuid>`. These branches are:

- Automatically created during generation
- Tied to a specific pull request
- Safe to delete after merging

This convention keeps generated work isolated from manual development and makes it easy to identify Blitzy-produced branches in your repository.

## Hands-on Exercise

1. Open the Blitzy Workspace and start the quickstart workflow for a new product.
2. Write a generation prompt describing a simple application (for example, a to-do list API).
3. When the Agent Action Plan appears, read through each proposed action. Note which files Blitzy intends to create and the rationale provided.
4. Approve the AAP and observe the code generation phase. Watch for status updates as Blitzy runs through architecture matching, runtime validation, and documentation.
5. When the pull request is created, open it and review the generated code, tests, and documentation.
6. Review the Project Guide that was produced alongside the code.

## Checkpoint

1. What is the key difference between the New Product and Existing Product workflows? Which additional phases does the Existing Product path include?
2. Name the four activities Blitzy performs during the code generation phase.
3. After merging a Blitzy pull request, what is the next step in the iterative development cycle?

## Further Reading

- [Quickstart Guide](~/Lab/Work/Blitzy/archie-docs/quickstart.mdx)
