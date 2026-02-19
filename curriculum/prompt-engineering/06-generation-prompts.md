# Module 6: Generation Prompts

| | |
|---|---|
| **Audience** | All (overview), Technical (deep dive) |
| **Prerequisites** | Module 4 |
| **Duration** | 60 min |

## Learning Objectives
By the end of this module, you will be able to:
1. Write generation prompts for features, bug fixes, and refactors
2. Structure prompts using the recommended framework (Primary Objective, Technical Stack, Key Features, Success Criteria)
3. Select the appropriate template for different types of work
4. Iterate on prompts based on AAP feedback

## Key Concepts

### What Generation Prompts Do

Generation prompts tell Blitzy what to build, fix, or change. Where ingestion prompts (Module 5) teach Blitzy about your codebase, generation prompts give it a specific task. Every time you want Blitzy to write code -- whether it is a new feature, a bug fix, a refactor, or a test suite -- you write a generation prompt.

### Prompt Structure

A well-structured generation prompt follows a consistent framework:

#### Primary Objective
A clear, concise statement of what you want done. This is the single most important sentence in your prompt.

> **Primary Objective:** Add a CSV export endpoint to the reports module that allows users to download filtered report data as a `.csv` file.

#### Technical Stack
Relevant technologies, versions, and file references. Pull this from your ingestion context or state it explicitly.

> **Technical Stack:** Node.js 20, Express 4.18, TypeScript 5.3. The reports module lives at `src/modules/reports/`. CSV generation should use the `fast-csv` library (v5.0).

#### Key Features
A detailed breakdown of what the implementation must include. Use numbered lists for clarity.

> **Key Features:**
> 1. New endpoint `GET /api/reports/:id/export` that accepts query parameters for date range and status filters.
> 2. Stream the CSV response (do not buffer the entire file in memory).
> 3. Include column headers matching the report field names.
> 4. Apply the same authorization rules as the existing `GET /api/reports/:id` endpoint.

#### Success Criteria
Measurable outcomes that define when the work is complete.

> **Success Criteria:**
> - Endpoint returns HTTP 200 with `Content-Type: text/csv` and `Content-Disposition: attachment`.
> - A report with 50,000 rows exports in under 5 seconds.
> - Unit tests cover: valid export, unauthorized access, invalid report ID, empty result set.
> - Integration test confirms end-to-end export with a seeded database.

### Types of Generation Work

Generation prompts cover a wide range of tasks. The structure above applies to all of them, but the emphasis shifts depending on the type of work.

#### New Features
The most common type. Emphasize the Primary Objective, Key Features, and File Organization. Reference architectural patterns from your ingestion prompt so the new feature fits into the existing codebase.

**Example opening:**
> **OBJECTIVE:** Add real-time notification support using WebSockets.
>
> **IN SCOPE:** WebSocket server setup, notification events for order status changes, client-side listener integration.
>
> **OUT OF SCOPE:** Push notifications (mobile), email notifications, notification preferences UI.

#### Bug Fixes
Emphasize the current (broken) behavior, the expected (correct) behavior, and reproduction steps. Include any error messages or stack traces.

**Example opening:**
> **OBJECTIVE:** Fix the race condition in `OrderService.processPayment()` that causes duplicate charges when users double-click the submit button.
>
> **Current Behavior:** Two payment intents are created in Stripe when the endpoint receives concurrent requests for the same order.
>
> **Expected Behavior:** Only one payment intent is created. The second request should return the existing payment intent.
>
> **Reproduction:** Send two concurrent `POST /api/orders/:id/pay` requests with the same order ID. Observe two Stripe charges.

#### Refactors
Emphasize what should change and what must stay the same. Refactors are high-risk for unintended side effects, so constraints and preservation rules (Golden Rule 5) are critical.

**Example opening:**
> **OBJECTIVE:** Refactor the notification system from polling to event-driven architecture.
>
> **CONSTRAINTS:**
> - MUST preserve all existing API contracts. No endpoint signatures change.
> - MUST maintain backward compatibility with mobile clients on version 2.x.
> - All existing tests must continue to pass without modification.

#### Testing
Emphasize coverage targets, test scenarios, and test infrastructure (factories, fixtures, mocks).

**Example opening:**
> **OBJECTIVE:** Add comprehensive unit and integration tests for the payments module.
>
> **Coverage Target:** 95% line coverage for `src/modules/payments/`.
>
> **Test Scenarios (exhaustive):**
> 1. Successful payment creation
> 2. Payment with insufficient funds
> 3. Payment with expired card
> 4. Refund of a completed payment
> 5. Partial refund
> 6. Payment for a cancelled order (should reject)

#### Documentation
Emphasize audience, scope, and format.

**Example opening:**
> **OBJECTIVE:** Generate API documentation for all endpoints in the orders module.
>
> **Audience:** Frontend developers consuming the API.
>
> **Format:** OpenAPI 3.1 spec in YAML. Include request/response examples for every endpoint.

### Building on Existing Architecture

When your codebase has been ingested, your generation prompts should reference the patterns Blitzy already knows. This keeps generated code consistent with the rest of the project.

- Reference specific modules as examples: "Follow the same pattern used in `src/modules/orders/`."
- Use domain terminology from your ingestion prompt: "Create a new Encounter entity" rather than "Create a new visit record."
- Point to existing utilities: "Use the `ApiError` class from `src/core/errors.ts` for error responses."

### Available Templates

Blitzy provides templates for common generation tasks. Each template pre-fills the prompt structure with relevant sections:

| Template | Use When |
|---|---|
| **New Feature** | Adding functionality to an existing codebase |
| **New Product** | Bootstrapping an entirely new project |
| **New Frontend Feature** | Adding UI components or pages |
| **Bug Fix** | Fixing a defect with known reproduction steps |
| **Refactor** | Restructuring code without changing behavior |
| **Add Testing** | Writing tests for existing code |
| **Document Code** | Generating documentation for existing code |

Start with the template closest to your task, then customize it using the Golden Rules from Module 4.

### Iterating on Generation

Your first generation prompt rarely produces a perfect result. Iteration is expected and efficient:

1. **Submit** your generation prompt and review the AAP (Agent Action Plan).
2. **Evaluate** the AAP against your success criteria. Does it address every requirement?
3. **Refine** the prompt if the AAP misses something. Common refinements:
   - Adding missing constraints you forgot
   - Clarifying ambiguous requirements
   - Adding explicit error handling for edge cases
   - Specifying file locations more precisely
4. **Resubmit** and review again. Most prompts converge in 1-2 iterations.

The goal is not to write a perfect prompt on the first try. The goal is to iterate quickly until the AAP matches your expectations.

## Hands-on Exercise

**Write Three Generation Prompts**

Write one prompt for each of the following scenarios. Use the OBJECTIVE / IN SCOPE / OUT OF SCOPE / CONSTRAINTS framework and apply the Golden Rules from Module 4.

**Scenario 1 -- New Feature:**
> Your e-commerce application needs a wishlist feature. Users should be able to add products to a wishlist, view their wishlist, and remove items. The wishlist should persist across sessions.

**Scenario 2 -- Bug Fix:**
> Users report that the search results page shows stale data after updating a product. The product edit saves correctly to the database, but the search index is not refreshed until the next scheduled reindex (every 6 hours).

**Scenario 3 -- Refactor:**
> The `UserService` class has grown to 800 lines and handles authentication, profile management, preferences, and notification settings. It needs to be split into focused services.

Steps:
1. Write all three prompts in a text editor.
2. Choose one of the three prompts and submit it to Blitzy.
3. Review the resulting AAP. Does it address all your requirements?
4. Refine the prompt if needed and resubmit.
5. Note what you changed between iterations and why.

## Checkpoint
1. What are the four sections of the recommended generation prompt framework?
2. When writing a bug fix prompt, what three things should you always include?
3. Why is it important to reference existing architectural patterns in a generation prompt?
4. A colleague submits a generation prompt and the AAP misses a critical edge case. What should they do?
5. You need to split a monolithic service into smaller services without changing any API behavior. Which template would you start with, and which Golden Rules are most critical?

## Further Reading
- [Generation Prompts](~/Lab/Work/Blitzy/archie-docs/prompt-engineering/generation.mdx)
