# Module 2: Navigation Essentials

| | |
|---|---|
| **Audience** | All Executives |
| **Prerequisites** | Module 1: Platform Overview |
| **Duration** | 30 min |

## Learning Objectives

By the end of this module, you will be able to:
1. Navigate between Workspace and Knowledge Base modes
2. Locate key platform features: project list, settings, integrations
3. Explain when to use Workspace vs Knowledge Base
4. Create a new project from the Workspace

## Key Concepts

### The Two Modes

Blitzy's interface is organized around two distinct modes, accessible via a toggle in the UI. Each mode serves a different purpose in your workflow.

### Workspace

The Workspace is where you execute workflows and manage jobs. This is the action-oriented side of the platform. In the Workspace you can:

- **Create generations** — Start new code generation jobs by writing prompts and configuring parameters.
- **Review pull requests** — Inspect the code Blitzy has produced and approve, request changes, or reject it.
- **Monitor jobs** — Track the status of active and completed generation runs.
- **Manage projects** — View your project list, create new projects, and access project details.

Use the Workspace when you need to do something: start a generation, check on a running job, or review output.

### Knowledge Base

The Knowledge Base is where you browse and review technical specifications. This is the reference-oriented side of the platform. In the Knowledge Base you can:

- **Search specifications** — Find Technical Specifications by keyword, project, or date.
- **Compare branches** — View differences between specification versions to understand how the architecture has evolved.
- **Understand architecture** — Read through the structured documentation Blitzy has produced about your codebase's patterns, dependencies, and conventions.

Use the Knowledge Base when you need to understand something: review how Blitzy interpreted your codebase, look up architectural decisions, or compare specification revisions.

### Toggling Between Modes

A toggle control in the top-level navigation switches between Workspace and Knowledge Base. Your context (selected project, filters) is preserved when you switch, so you can move back and forth without losing your place.

### When to Use Each Mode

| Task | Mode |
|---|---|
| Start a new generation | Workspace |
| Review a pull request | Workspace |
| Check job status | Workspace |
| Read a Technical Specification | Knowledge Base |
| Compare spec branches | Knowledge Base |
| Research codebase architecture | Knowledge Base |
| Create a new project | Workspace |
| Browse project history | Knowledge Base |

### Project List and Project Details

From the Workspace, the project list shows all projects you have access to. Selecting a project opens its detail view, where you can see recent generations, open pull requests, and project-level settings.

### Settings and Integrations

The settings area, accessible from the navigation, is where you configure:

- Repository connections (GitHub, GitLab, Bitbucket)
- Team member access and roles
- Notification preferences
- API keys and external integrations

## Hands-on Exercise

1. Open the Blitzy platform and locate the Workspace/Knowledge Base toggle.
2. Start in the Workspace. Browse the project list and note the information displayed for each project.
3. Switch to the Knowledge Base. Observe how the interface changes and what information is now available.
4. Switch back to the Workspace.
5. Create a new test project using the "New Project" action. Give it a descriptive name.
6. Navigate to the settings area and review the available configuration options.

## Checkpoint

1. What is the primary purpose of the Workspace, and how does it differ from the Knowledge Base?
2. You need to check whether a generation job has finished. Which mode do you navigate to?
3. Where in the platform would you go to connect a new GitHub repository?

## Further Reading

- [Workspace Guide](~/Lab/Work/Blitzy/archie-docs/platform/workspace.mdx)
- [Knowledge Base Guide](~/Lab/Work/Blitzy/archie-docs/platform/knowledge-base.mdx)
