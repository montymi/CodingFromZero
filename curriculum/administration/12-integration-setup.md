# Module 12: Integration Setup

| | |
|---|---|
| **Audience** | Technical (required) |
| **Prerequisites** | Module 2 |
| **Duration** | 30 min |

## Learning Objectives
By the end of this module, you will be able to:
1. Connect at least one source control platform to Blitzy
2. Configure repository access and permissions for an integration
3. Share an integration with team members
4. Troubleshoot common integration issues

## Key Concepts

### Supported Integrations
Blitzy supports the following source control and design platforms:
- **GitHub** — standard GitHub.com repositories
- **GitHub Enterprise Server** — self-hosted GitHub instances
- **GitLab Cloud** — GitLab SaaS repositories
- **GitLab Self-Managed** — on-premise GitLab installations
- **Azure DevOps** — Microsoft Azure DevOps repositories
- **Figma** — design-to-code workflows for translating designs into implementation

### Integration Setup Flow
The setup process follows a consistent pattern across all source control platforms:
1. Navigate to **Settings** in your Blitzy workspace
2. Select **Integrations** from the sidebar
3. Click **Connect** next to the platform you want to integrate
4. Complete the **OAuth** authorization flow to grant Blitzy access
5. **Select repositories** you want Blitzy to access

Each platform may have slight variations in the OAuth flow, but the overall pattern remains the same.

### Sharing Integrations
Once an integration is connected, team admins can share it with other team members:
- Open the integration from the Integrations page
- Click the **3-dot menu** next to the integration
- Select **Share** and choose the team members or teams to share with

This allows team members to use the integration without each needing to set up their own connection.

### Managing Integrations
From the Integrations page you can:
- **View status** — see whether each integration is active, disconnected, or has errors
- **Disconnect** — remove an integration when it is no longer needed
- **Reconnect** — re-authorize an integration if the OAuth token has expired or been revoked

### Troubleshooting Common Issues
- **OAuth failures** — ensure your browser allows popups and that you are logged into the correct account on the source control platform
- **Permission scoping** — verify that the OAuth app has been granted the necessary scopes (repository read/write, webhook access)
- **Repository visibility** — private repositories require explicit access grants; check that the integration has been authorized for the correct organization or group

### Figma Integration
The Figma integration enables design-to-code workflows. Connect your Figma account to allow Blitzy to reference design files during code generation, ensuring the output matches your design specifications.

## Hands-on Exercise
1. Navigate to **Settings → Integrations** in your Blitzy workspace
2. Connect a source control platform (GitHub, GitLab, or Azure DevOps)
3. Complete the OAuth authorization flow
4. Verify the connection shows as **Active** on the Integrations page
5. Select at least two repositories for Blitzy to access
6. Share the integration with a teammate using the 3-dot menu

## Checkpoint
1. What is the standard flow for connecting a source control integration in Blitzy?
2. How does a team admin share an integration with other team members?
3. What should you check if a private repository is not visible after connecting an integration?
4. What is the purpose of the Figma integration?

## Further Reading
- [GitHub Integration](~/Lab/Work/Blitzy/archie-docs/integrations/github.mdx)
- [GitLab Cloud Integration](~/Lab/Work/Blitzy/archie-docs/integrations/gitlab-cloud.mdx)
- [Azure DevOps Integration](~/Lab/Work/Blitzy/archie-docs/integrations/azure-devops.mdx)
- [Figma Integration](~/Lab/Work/Blitzy/archie-docs/integrations/figma.mdx)
- [Managing Integrations](~/Lab/Work/Blitzy/archie-docs/integrations/managing.mdx)
- [Troubleshooting Integrations](~/Lab/Work/Blitzy/archie-docs/integrations/troubleshooting.mdx)
