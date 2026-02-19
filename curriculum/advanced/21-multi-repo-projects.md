# Module 21: Multi-Repo & Submodule Projects

| | |
|---|---|
| **Audience** | Technical Leaders |
| **Prerequisites** | Module 13 (Environment Configuration) |
| **Duration** | 30 min |

## Learning Objectives
By the end of this module, you will be able to:
1. Configure a Blitzy project with submodule dependencies
2. Plan a cross-repo generation strategy
3. Write prompts that reference interfaces from other repositories
4. Coordinate multi-repo changes effectively

## Key Concepts

### When Multi-Repo Projects Arise

Most teams eventually work across multiple repositories. Common scenarios include:

- **Microservices architectures** where each service lives in its own repo
- **Shared libraries** consumed by multiple applications
- **Monorepo-to-multi-repo transitions** where a codebase is being split apart
- **Frontend/backend separation** with separate repos for each layer
- **Platform teams** maintaining infrastructure repos consumed by product teams

In all of these cases, generating code in one repo requires awareness of interfaces, contracts, and patterns defined in another.

### Submodule Support in Blitzy

Blitzy supports Git submodules, which allows you to include dependent repositories within your primary project. This gives Blitzy visibility into code that lives outside your main repo.

**Configuring submodules:**
1. Navigate to your project's environment configuration in Blitzy.
2. Under repository settings, add submodule paths that your project depends on.
3. Blitzy will ingest the submodule code alongside your primary repo during the ingestion phase.
4. Submodule code becomes available as context for generation prompts.

**What gets ingested:** Blitzy treats submodule code as read-only context. It can reference types, interfaces, and patterns from submodules but will only generate code in the primary repository.

### Cross-Repo Coordination Strategies

When working across multiple repositories, the order in which you approach generation matters.

**Which repo to ingest first:**
- Start with the repo that defines the shared interfaces (API contracts, shared types, protocol definitions).
- Then configure repos that consume those interfaces as submodules or separate projects.
- This ensures Blitzy has the foundational types and contracts available when generating implementation code.

**Maintaining consistency:**
- Use the same domain terminology across all repos. If the shared library calls it a "Workspace," do not call it a "Project" in your prompts for consuming repos.
- Reference specific interface files in your prompts: "Implement the handler for the `WorkspaceService` interface defined in `shared-lib/src/interfaces/workspace.ts`."
- Generate changes in dependency order: shared libraries first, then consuming services.

### Prompt Strategies for Multi-Repo Work

When writing prompts that involve cross-repo concerns, be explicit about what lives where.

**Referencing interfaces from other repos:**
```
Implement the PaymentProcessor class in this repository.
It must implement the PaymentGateway interface defined in
the shared-contracts repo (src/interfaces/payment-gateway.ts).

The interface requires these methods:
- processPayment(amount: Money, source: PaymentSource): PaymentResult
- refundPayment(transactionId: string): RefundResult
- getTransactionStatus(transactionId: string): TransactionStatus

Use the error handling patterns established in shared-contracts/src/errors/.
```

**Specifying integration points:**
- Name the exact files, types, and methods from other repos.
- Do not assume Blitzy will discover cross-repo dependencies on its own.
- Include version or branch information if the other repo has multiple active versions.

### Limitations and Workarounds

**What Blitzy can do across repo boundaries:**
- Read and reference code from submodules
- Generate code that correctly implements interfaces from other repos
- Maintain type consistency with shared libraries

**What Blitzy cannot do across repo boundaries:**
- Generate code in multiple repos simultaneously in a single generation
- Automatically detect breaking changes across repos
- Run cross-repo test suites

**Workarounds:**
- For multi-repo changes, run separate generations for each repo in dependency order.
- For breaking change detection, use the Preserve Backward Compatibility booster (Module 20) and manually verify across repos.
- For cross-repo testing, include integration test specifications in your prompts and run them manually after generation.

### Best Practices

1. **Start with the core repo.** Identify which repository is the source of truth for shared interfaces and begin there.
2. **Maintain consistent domain terminology.** Create a shared glossary if needed and reference it in your prompts.
3. **Use shared specs.** If you have OpenAPI specs, protobuf definitions, or GraphQL schemas, point Blitzy at them explicitly.
4. **Generate in dependency order.** Shared libraries and contracts first, then consuming services.
5. **Keep submodule references up to date.** Stale submodule pointers mean Blitzy is working with outdated interfaces.
6. **Document cross-repo decisions.** When a generation touches multiple repos, note the coordination plan so teammates can follow the same approach.

## Hands-on Exercise

**If you have a multi-repo project:**
1. Open your primary project in Blitzy.
2. Navigate to environment configuration.
3. Add at least one submodule dependency.
4. Write a generation prompt that references an interface or type from the submodule.
5. Review the AAP to confirm Blitzy correctly incorporated the cross-repo context.

**If you do not have a multi-repo project:**
1. Design a cross-repo generation plan for a hypothetical microservices project with three repos: `api-gateway`, `user-service`, and `shared-contracts`.
2. Define which repo to ingest first and why.
3. Write a prompt for generating a new endpoint in `api-gateway` that calls `user-service`, referencing types from `shared-contracts`.
4. Identify which boosters (from Module 20) would be most valuable for this cross-repo scenario.

## Checkpoint
1. Why should you ingest the repo that defines shared interfaces before the repos that consume them?
2. What is one thing Blitzy cannot do across repo boundaries?
3. How should you reference interfaces from other repositories in your prompts?
4. What is the recommended order for generating changes across multiple repos?

## Further Reading
- [Submodules Configuration](~/Lab/Work/Blitzy/archie-docs/administration/submodules.mdx)
- [Environment Configuration](~/Lab/Work/Blitzy/archie-docs/administration/environments.mdx)
