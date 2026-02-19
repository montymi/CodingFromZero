# Module 5: Ingestion Prompts

| | |
|---|---|
| **Audience** | Technical (required), Business (overview) |
| **Prerequisites** | Module 4 |
| **Duration** | 45 min |

## Learning Objectives
By the end of this module, you will be able to:
1. Explain when and why codebase ingestion is needed
2. Write an effective ingestion prompt for a given codebase
3. Identify the key components that make an ingestion prompt effective
4. Use the Codebase Ingestion template as a starting point and customize it

## Key Concepts

### What Is Ingestion?

Ingestion is the process where Blitzy analyzes your existing codebase to build a deep understanding of its architecture, patterns, domain terminology, and conventions. Think of it as onboarding a new developer -- you need to explain how the codebase is organized, what patterns it follows, and what domain concepts it deals with before that developer can write code that fits in.

When Blitzy ingests a codebase, it uses your ingestion prompt to guide its understanding. The better your ingestion prompt, the more accurately Blitzy will generate code that matches your existing project.

### When to Use Ingestion (and When to Skip It)

**Use ingestion when:**
- You have an existing codebase that Blitzy needs to understand before generating new code
- Your project follows specific architectural patterns that must be preserved
- Your domain has specialized terminology (e.g., "claim" in insurance, "lot" in manufacturing)
- You have established conventions for file organization, naming, or error handling

**Skip ingestion when:**
- You are starting a brand new product from scratch with no existing code
- You are using the New Product template, which handles bootstrapping without prior context

### Components of a Good Ingestion Prompt

An effective ingestion prompt covers four areas:

#### 1. Architecture Description

Describe the high-level structure of your application. What layers exist? How do they interact?

**Weak:**
> The app has a frontend and backend.

**Strong:**
> Services follow a three-tier architecture (Controllers, Services, Repositories). Controllers handle HTTP request/response mapping. Services contain business logic. Repositories manage database access via Prisma ORM. Each tier only calls the tier directly below it -- controllers never access repositories directly.

#### 2. Organization Patterns

Explain how files and modules are organized. What naming conventions are used? Where do new features go?

**Weak:**
> Files are organized by feature.

**Strong:**
> Feature modules are organized by domain entity under `src/modules/`. Each module contains: `{entity}.controller.ts`, `{entity}.service.ts`, `{entity}.repository.ts`, `{entity}.types.ts`, and `{entity}.test.ts`. Shared utilities live in `src/core/`. Database models are defined in `prisma/schema.prisma`. Environment config is in `src/config/env.ts`.

#### 3. Domain Terminology

Define key terms that have specific meaning in your project. This prevents Blitzy from using generic terms where domain-specific language is expected.

**Weak:**
> This is a healthcare app.

**Strong:**
> Domain terminology:
> - **Encounter**: A single patient visit to a provider. Always has a start and end timestamp.
> - **Claim**: A billing request submitted to an insurer after an encounter. States: DRAFT, SUBMITTED, ADJUDICATED, PAID, DENIED.
> - **Provider**: A licensed healthcare professional. Identified by NPI number.
> - **Formulary**: The list of medications covered by a specific insurance plan.

#### 4. Technical Constraints

Call out any non-obvious technical decisions, legacy concerns, or constraints that affect how new code should be written.

**Weak:**
> We use TypeScript.

**Strong:**
> Technical constraints:
> - TypeScript strict mode is enabled. All types must be explicit -- no `any` types.
> - The database runs PostgreSQL 15. All migrations must be backward-compatible (no column drops without a two-phase migration).
> - Authentication uses JWTs issued by a third-party IdP (Auth0). The backend validates tokens but never issues them.
> - The frontend uses React Server Components. Client-side state is managed with Zustand, not Redux.

### The Codebase Ingestion Template

Blitzy provides a **Codebase Ingestion** template that gives you a structured starting point. The template includes sections for:
- Project overview and purpose
- Architecture and module structure
- Key patterns and conventions
- Domain terminology glossary
- Technical stack and constraints

Start with this template and fill in each section with details specific to your codebase. Remove sections that do not apply, and add sections for anything unique to your project.

### How Ingestion Feeds Into the Technical Specification

Once Blitzy completes ingestion, the understanding it builds is carried forward into every subsequent generation prompt. When you later ask Blitzy to add a feature, it will:
- Follow the architectural patterns you described
- Place files in the correct directories
- Use your domain terminology consistently
- Respect the technical constraints you defined

This is why investing time in a thorough ingestion prompt pays dividends across every future prompt.

### Common Mistakes

| Mistake | Why It Hurts | Fix |
|---|---|---|
| Being too vague about architecture | Blitzy guesses at structure and may create inconsistent patterns | Describe each layer, its responsibility, and how layers interact |
| Missing domain terminology | Blitzy uses generic names that confuse your team | Create an explicit glossary of domain terms with definitions |
| Skipping file organization details | New files end up in unexpected locations | Describe the directory structure and naming conventions |
| Omitting technical constraints | Generated code may violate project rules (e.g., using `any` in strict TS) | List every non-obvious constraint, especially strict-mode and compatibility rules |
| Copy-pasting a generic description | Blitzy gets a shallow understanding | Write specifically about *your* codebase, referencing real file paths and real patterns |

## Hands-on Exercise

**Write an Ingestion Prompt for a Codebase You Know**

1. Choose a codebase you are familiar with -- a current project, a side project, or an open-source repo you know well.
2. Open the Codebase Ingestion template in Blitzy.
3. Fill in each section:
   - **Architecture:** Describe the layers, how they interact, and where the boundaries are.
   - **Organization:** Describe the directory structure, naming conventions, and where new features go.
   - **Domain Terminology:** List at least 5 domain-specific terms with definitions.
   - **Technical Constraints:** List at least 3 non-obvious constraints.
4. Review your prompt against the "Common Mistakes" table above. Does it fall into any of those traps?
5. Submit the ingestion prompt to Blitzy and review the resulting understanding summary.

## Checkpoint
1. What is the purpose of codebase ingestion, and when should you skip it?
2. Name the four key components of a good ingestion prompt.
3. Why is it important to define domain terminology explicitly rather than assuming Blitzy will understand it from the code?
4. A colleague writes an ingestion prompt that says: "We use a standard MVC pattern." Why is this insufficient, and what would you add?
5. How does the quality of an ingestion prompt affect subsequent generation prompts?

## Further Reading
- [Ingestion Prompts](~/Lab/Work/Blitzy/archie-docs/prompt-engineering/ingestion.mdx)
