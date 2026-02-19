# Module 14: Teams, Roles & Permissions

| | |
|---|---|
| **Audience** | Business Executives (required) |
| **Prerequisites** | Module 2 |
| **Duration** | 30 min |

## Learning Objectives
By the end of this module, you will be able to:
1. Create a team and add members with appropriate roles
2. Explain the RBAC model and available permission levels
3. Configure SSO for enterprise authentication
4. Share projects with appropriate access controls

## Key Concepts

### Team Management
Teams are the organizational unit in Blitzy for grouping users and managing access:
- **Creating teams** — set up teams that reflect your organization's structure (e.g., by department, project, or function)
- **Adding and removing members** — invite users by email or from your organization's directory
- **Team structure** — teams can be organized hierarchically or flat depending on your needs

### Role-Based Access Control (RBAC)
Blitzy uses RBAC to govern what users can do within the platform. Each role has a defined set of permissions:
- Roles determine who can create projects, who can view or edit them, and who can manage workspace settings
- Permissions are cumulative — higher roles inherit the permissions of lower roles
- Assign the minimum role necessary for each team member's responsibilities

### SSO Configuration
For enterprise security, Blitzy supports Single Sign-On (SSO):
- SSO enables your team to authenticate using your organization's identity provider
- Once configured, users log in with their corporate credentials rather than separate Blitzy passwords
- SSO simplifies onboarding and offboarding by centralizing access control

### Project Sharing
Projects in Blitzy can be shared within and across teams:
- Share a project with an individual or an entire team
- Set the access level when sharing (view, edit, or manage)
- Shared projects appear in the recipient's project list for easy access

### Permission Model
The permission model governs the following actions:
- **Project creation** — who can create new projects in the workspace
- **View and edit access** — who can see and modify project contents
- **Settings management** — who can change workspace and integration settings
- **Team administration** — who can add/remove members and manage roles

### Best Practices
- **Principle of least privilege** — grant only the permissions each user needs to do their job
- **Organize teams by function** — align team structure with how your organization works
- **Review permissions periodically** — as roles change, update access accordingly
- **Use SSO** for organizations with more than a handful of users to simplify access management

## Hands-on Exercise
1. Navigate to team management in your Blitzy workspace
2. **Create a new team** with a descriptive name
3. **Add a team member** and assign them an appropriate role
4. **Share a project** with the team and set the access level
5. Review the **permission model** by checking what each role can and cannot do

## Checkpoint
1. What are the key actions involved in creating and managing a team in Blitzy?
2. How does the RBAC model determine what a user can do?
3. What is the benefit of configuring SSO for your organization?
4. When sharing a project, what access levels are available?
5. Why is the principle of least privilege important for team permissions?

## Further Reading
- [Teams](~/Lab/Work/Blitzy/archie-docs/administration/teams.mdx)
- [SSO](~/Lab/Work/Blitzy/archie-docs/administration/sso.mdx)
