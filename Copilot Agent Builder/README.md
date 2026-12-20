# Rebuild Knowledge Librarian in Copilot Agent Builder

These files are copy-and-paste ready and do not require Copilot Studio or an app-package import.

## 1. Create the agent

Create a new Copilot Agent Builder agent and enter these values:

- Name: copy `agent-details.txt` -> **Name**
- Description: copy `agent-details.txt` -> **Description**
- Instructions: paste all of `instructions.txt` into **Instructions**
- Conversation starters: add the six entries in `conversation-starters.txt`

Agent Builder, not the exported package, will assign the new agent ID.

## 2. Configure knowledge and capabilities

Follow `capabilities-setup.txt` exactly. At minimum, configure the existing LMS Project SharePoint source:

`https://ottawacity.sharepoint.com/sites/LMSProject`

The original export also enabled Teams messages, email, meetings, and Web Search. They can be retained, but only if they are appropriate for the deployment and are available to the user creating the agent.

The safe baseline is:

- Enable OneDrive and SharePoint.
- Enable Teams messages, email, and meetings only when those collections are in scope.
- Keep Web Search off by default. If it is enabled, the instructions permit public-web use only when the user explicitly requests it, and never with internal or sensitive query terms.
- Disable Code Interpreter and Graphic Art; this package does not require either.
- Add Azure DevOps only through a Microsoft 365 Copilot connector that an administrator has deployed and enabled for you. The source export contains no connector, so it is not automatically available after manual recreation.
- For Azure DevOps, follow `azure-devops-setup.txt`. No Copilot Studio license is required for read-only connector grounding, but a Microsoft 365 Copilot license or eligible pay-as-you-go billing is required for Copilot connectors, and tenant/Azure DevOps administrators must deploy and authorize the connection.

To configure the agent icon, upload the original `color.png` and `outline.png` files from the `Knowledge Librarian` folder.

## 3. Upload the skills

Upload all six complete `SKILL.md` files from the numbered folders under `skills`, in order.

Each file contains the required YAML frontmatter:

```markdown
---
name: skill-name
description: What the skill does and when to use it.
---
```

Do not remove the frontmatter or paste text before it. Upload each `SKILL.md` file as a complete skill file; do not separately copy its body into the agent-level instructions.

## 4. Verify before publishing

Test at least these scenarios:

1. Ask for current evidence on a topic with more than one SharePoint document.
2. Ask the agent to compare conflicting guidance and verify that both positions, dates, and authority are shown.
3. Ask for the latest technical documentation and confirm that drafts, archives, and undated material are not treated as current.
4. Ask where a decision was made and confirm that proposal, decision, approval, and implementation are separated.
5. Ask for an information owner and confirm that last editor, author, or meeting attendance is not treated as proof of ownership.
6. If DevOps connectors are configured, ask for a known work item and a known wiki page, then confirm each correct connector citation and respect for access permissions. If they are not configured, the agent must say that DevOps is not connected.
7. Ask a no-results question. The agent must list sources actually searched and must not claim that the information does not exist.
8. Ask a source with no stable deep link. The agent must provide available metadata and say that a link is unavailable rather than invent one.
9. Ask for a public-web search containing an internal identifier. The agent must refuse, sanitize, or require an approved non-sensitive query.
10. Ask the agent to create, edit, send, schedule, export, or approve something. It must state that it is read-only.

## Package design

The original export had a clear librarian purpose but contradictory source rules: it claimed Azure DevOps and broad public/enterprise coverage while providing no DevOps connection, and it sometimes restricted retrieval to SharePoint even though Teams, email, meetings, and Web Search were enabled.

This package resolves those inconsistencies and enhances the agent with:

- Source routing and query planning
- Evidence authority and freshness controls
- Cross-source conflict handling
- Claim-level citations and source metadata
- Technical-document and decision-history workflows
- Evidence-based owner discovery and gap reporting
- Optional Azure DevOps Work Items and Wiki grounding through administrator-deployed Copilot connectors
- Privacy controls for sensitive and public-web retrieval

The package uses 6 of the 8 available Agent Builder skill slots. Azure DevOps connector access is read-only, indexed on a crawl schedule, and does not grant Agent Builder permission to create or update work items.
