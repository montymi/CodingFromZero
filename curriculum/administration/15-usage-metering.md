# Module 15: Usage Metering & Cost

| | |
|---|---|
| **Audience** | Business Executives |
| **Prerequisites** | Module 14 |
| **Duration** | 30 min |

## Learning Objectives
By the end of this module, you will be able to:
1. Navigate the usage metering dashboard
2. Interpret key usage metrics and cost drivers
3. Identify at least 3 strategies to optimize Blitzy usage costs
4. Create a basic usage report for stakeholder communication

## Key Concepts

### Usage Metering Dashboard
The usage metering dashboard is your central view for understanding how your team uses Blitzy:
- Access it from **Settings → Usage** in your workspace
- The dashboard displays usage over configurable time periods
- Filter by team, project, or individual user to drill into specifics

### Understanding Usage Metrics
Key metrics tracked by Blitzy include:
- **Generations** — the number of code generation requests made
- **Tokens** — the total input and output tokens consumed across generations
- **Compute time** — the processing time used for building, testing, and validating generated code

Each metric contributes to overall cost, and understanding the breakdown helps identify optimization opportunities.

### Cost Tracking
Costs accumulate based on usage volume. The primary cost drivers are:
- **Number of generations** — more iterations on a task means higher cost
- **Prompt and output size** — larger contexts and longer outputs consume more tokens
- **Validation complexity** — full end-to-end validation with databases and services uses more compute time than basic checks

The dashboard provides a cost breakdown so you can see exactly where spend is concentrated.

### Optimization Strategies
Reduce costs without sacrificing quality by:
- **Improving prompt quality** — better, more specific prompts lead to correct results in fewer iterations
- **Using templates** — reusable templates reduce the need to regenerate similar code
- **Managing scope** — break large tasks into smaller, focused generations rather than one large request
- **Choosing appropriate validation levels** — use full validation only when necessary
- **Reviewing team usage patterns** — identify outliers and provide guidance on efficient usage

### Budgeting and Planning
When planning a team rollout, estimate costs by:
- Reviewing historical usage from pilot teams
- Multiplying per-user averages by the expected number of users
- Adding a buffer for ramp-up as new users learn effective prompting

### Reporting
Usage data can be exported and shared with stakeholders:
- Export usage reports from the dashboard in standard formats
- Include key metrics, trends, and cost breakdowns
- Use reports to justify continued investment or to flag areas for optimization

## Hands-on Exercise
1. Navigate to **Settings → Usage** in your Blitzy workspace
2. Review your team's usage over the past period
3. Identify the **top cost drivers** (which projects, users, or generation types consume the most)
4. Draft a **3-point optimization plan** based on what you observe (e.g., improve prompts for high-iteration tasks, consolidate redundant generations, adjust validation levels)

## Checkpoint
1. Where do you find the usage metering dashboard in Blitzy?
2. What are the three key usage metrics tracked by Blitzy?
3. Name three strategies for optimizing Blitzy usage costs.
4. How does prompt quality affect usage costs?
5. What information should a usage report for stakeholders include?

## Further Reading
- [Usage Metering](~/Lab/Work/Blitzy/archie-docs/administration/usage-metering.mdx)
