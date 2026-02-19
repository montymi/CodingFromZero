# Module 4: Prompt Fundamentals

| | |
|---|---|
| **Audience** | All Executives (required) |
| **Prerequisites** | Module 3 |
| **Duration** | 60 min |

## Learning Objectives
By the end of this module, you will be able to:
1. Recite and explain all 10 Golden Rules of Blitzy prompt engineering
2. Identify weak vs strong prompt patterns in real-world examples
3. Transform a vague prompt into a well-structured one using all 10 rules
4. Apply the OBJECTIVE / IN SCOPE / OUT OF SCOPE / CONSTRAINTS framework to any prompt

## Key Concepts

### The 10 Golden Rules of Blitzy Prompt Engineering

Effective prompts are the single biggest lever you have over the quality of Blitzy's output. These 10 rules, applied consistently, separate prompts that produce production-ready code from prompts that produce throwaway prototypes.

---

#### Rule 1: Objective Clarity

Use clear headers to structure your intent: **OBJECTIVE**, **IN SCOPE**, **OUT OF SCOPE**, **CONSTRAINTS**. Front-load critical constraints so Blitzy sees them before it begins planning.

**Weak prompt:**
> Add user authentication to the app.

**Strong prompt:**
> **OBJECTIVE:** Add email/password authentication to the Express API.
>
> **IN SCOPE:** Registration endpoint, login endpoint, JWT token issuance, password hashing with bcrypt.
>
> **OUT OF SCOPE:** OAuth/social login, password reset flow, account deletion.
>
> **CONSTRAINTS:** Must use existing User model in `src/models/user.ts`. Tokens expire after 24 hours. All passwords must be hashed before storage.

---

#### Rule 2: Scope Boundaries

Use inclusion/exclusion lists to define exactly what should and should not be touched. Label your lists as **"exhaustive"** (this is the complete list) or **"examples"** (representative but not complete).

**Weak prompt:**
> Update the API endpoints to return better errors.

**Strong prompt:**
> Update the following endpoints (exhaustive list):
> - `POST /api/users`
> - `GET /api/users/:id`
> - `PUT /api/users/:id`
>
> Do NOT modify any endpoints under `/api/admin`.
>
> Each endpoint must return structured error responses with `code`, `message`, and `details` fields.

---

#### Rule 3: Success Criteria

Specify measurable performance thresholds and include explicit validation steps so Blitzy knows what "done" looks like.

**Weak prompt:**
> Make the search faster.

**Strong prompt:**
> **Success Criteria:**
> - Search queries against the products table must return in under 200ms for datasets up to 100,000 rows.
> - Add a database index on `products.name` and `products.category`.
> - Validate by running `EXPLAIN ANALYZE` on the query and confirming an index scan is used.

---

#### Rule 4: Technology Stack

Include version numbers when compatibility matters. Point to specific files that define the current stack.

**Weak prompt:**
> Use React and Node for the frontend and backend.

**Strong prompt:**
> **Technology Stack:**
> - Frontend: React 18.2 with TypeScript 5.3 (see `frontend/package.json`)
> - Backend: Node.js 20 LTS with Express 4.18 (see `backend/package.json`)
> - Database: PostgreSQL 15 with Prisma 5.7 as ORM (see `backend/prisma/schema.prisma`)
> - Testing: Vitest 1.2 for unit tests, Playwright 1.40 for E2E

---

#### Rule 5: Constraints & Preservation

Use absolute language -- **DO NOT**, **MUST**, **NEVER** -- when a constraint is non-negotiable. Explain *why* when the reason is not obvious, so Blitzy does not "optimize away" the constraint.

**Weak prompt:**
> Try not to change the database schema if possible.

**Strong prompt:**
> **CONSTRAINTS:**
> - MUST NOT alter any existing database columns or drop tables. Reason: production data would be lost during migration.
> - MUST preserve backward compatibility with API v1 consumers.
> - NEVER store plaintext passwords. All passwords MUST be hashed with bcrypt (minimum 12 rounds).

---

#### Rule 6: Architectural Patterns

Point to code examples that demonstrate the patterns you want followed. Link to relevant documentation so Blitzy can match your existing conventions.

**Weak prompt:**
> Follow the existing patterns in the codebase.

**Strong prompt:**
> **Architectural Patterns:**
> - Follow the Controller-Service-Repository pattern used in `src/modules/orders/` as the reference implementation.
> - All new services must implement the `BaseService` interface defined in `src/core/base-service.ts`.
> - See architecture documentation in `docs/architecture.md` for the full module structure.

---

#### Rule 7: Error Handling & Edge Cases

Eliminate vagueness. Be explicitly specific about what should happen in failure scenarios. Use commands, not suggestions.

**Weak prompt:**
> Handle errors gracefully.

**Strong prompt:**
> **Error Handling:**
> - If the user provides an invalid email format, return HTTP 422 with error code `INVALID_EMAIL`.
> - If the database connection fails, retry 3 times with exponential backoff (1s, 2s, 4s), then throw `DatabaseConnectionError`.
> - If the uploaded file exceeds 10MB, reject immediately with HTTP 413. Do NOT attempt to read the file into memory.

---

#### Rule 8: File Organization

Make explicit decisions about where files go. No fallback options. State absolute requirements.

**Weak prompt:**
> Put the new code somewhere logical.

**Strong prompt:**
> **File Organization:**
> - Create the auth module at `src/modules/auth/`.
> - Files required: `auth.controller.ts`, `auth.service.ts`, `auth.repository.ts`, `auth.types.ts`.
> - Register the module in `src/app.module.ts`.
> - Place integration tests in `tests/integration/auth/`.
> - Do NOT create any files outside these directories.

---

#### Rule 9: Testing Requirements

Define coverage expectations. Specify test scenarios so Blitzy knows what to verify.

**Weak prompt:**
> Add some tests.

**Strong prompt:**
> **Testing Requirements:**
> - Unit tests for `AuthService` covering: successful registration, duplicate email rejection, successful login, invalid password rejection, token expiry.
> - Integration tests for `POST /api/auth/register` and `POST /api/auth/login`.
> - Minimum 90% line coverage for the auth module.
> - Use the existing test factories in `tests/factories/` for creating test data.

---

#### Rule 10: Dependencies & Build

Highlight build considerations and critical setup steps so the generated code actually runs.

**Weak prompt:**
> Install whatever packages are needed.

**Strong prompt:**
> **Dependencies & Build:**
> - Add `bcrypt@5.1` and `jsonwebtoken@9.0` to `backend/package.json`.
> - Add `JWT_SECRET` and `JWT_EXPIRY` to `.env.example` with placeholder values.
> - Update the Docker Compose file to pass these env vars to the backend container.
> - Run `npx prisma generate` after schema changes. Include this step in the README setup instructions.

---

### Putting It All Together

A well-structured prompt combines multiple rules into a single, coherent document. The **OBJECTIVE / IN SCOPE / OUT OF SCOPE / CONSTRAINTS** framework (Rule 1) acts as the skeleton, and the remaining rules fill in the detail. Not every prompt needs all 10 rules -- a simple bug fix may only need Rules 1, 5, 7, and 9 -- but knowing all 10 ensures you never leave critical information out.

## Hands-on Exercise

**Transform a Vague Prompt**

Starting prompt (intentionally weak):
> "Add user authentication to the app."

Your task:
1. Open a new prompt in the Blitzy platform.
2. Rewrite the prompt above applying all 10 Golden Rules. Use the OBJECTIVE / IN SCOPE / OUT OF SCOPE / CONSTRAINTS framework as your structure.
3. Include at least: a clear objective, explicit scope boundaries, measurable success criteria, a defined technology stack, non-negotiable constraints, architectural patterns to follow, error handling for at least 3 failure scenarios, file organization, testing requirements, and dependency/build steps.
4. Submit the prompt to Blitzy and review the resulting AAP (Agent Action Plan).
5. Compare the AAP quality against what you would expect from the original vague prompt.

## Checkpoint
1. What are the four headers recommended by Rule 1 (Objective Clarity) for structuring a prompt?
2. When defining scope boundaries (Rule 2), why is it important to label a list as "exhaustive" vs "examples"?
3. A colleague writes the constraint: "Try to keep the existing API working if you can." Which Golden Rule does this violate, and how would you fix it?
4. Why does Rule 4 (Technology Stack) recommend including version numbers and file paths?
5. Rule 7 says to use "commands not suggestions" for error handling. Rewrite this weak instruction as a strong one: "Errors should probably be logged somewhere."

## Further Reading
- [Golden Rules of Prompt Engineering](~/Lab/Work/Blitzy/archie-docs/prompt-engineering/golden-rules.mdx)
