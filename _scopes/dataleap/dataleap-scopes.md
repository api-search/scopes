---
authorization_urls: []
description: ''
docs: https://docs.dataleap.ai/developer/authentication#scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Dataleap Scopes
name_suffix: OAuth Scopes
note: These are Dataleap API key / MCP key scopes, not OAuth 2.0 scopes; Dataleap documents no OAuth flow.
oauth_evidence: true
overview: 'Dataleap publishes 14 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Dataleap API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Dataleap
provider_slug: dataleap
schemes: []
scope_count: 14
scope_names:
- cost_usage:read
- agents:read
- compliance_activities:read
- compliance_org_data:read
- compliance_user_data:read
- app_activity:read
- members:read
- teams:read
- teams:write
- agents:read
- budgets:read
- budgets:write
- agent_controls:read
- agent_controls:write
scopes:
- description: Your organization's cost and usage data (Get Cost and Usage).
  flows: []
  scope: cost_usage:read
- description: Every agent's purpose, owner, status, triggers, apps, and daily run counts. Never the agent's instructions. Covers List Agents, List Agent Runs, List Runs and List Apps.
  flows: []
  scope: agents:read
- description: Admin, security, and tool-call events, for a SIEM. Never a tool's input or output.
  flows: []
  scope: compliance_activities:read
- description: The organization
  flows: []
  scope: compliance_org_data:read
- description: Every setup chat and run, with its messages, tool inputs, and tool results, for eDiscovery.
  flows: []
  scope: compliance_user_data:read
- description: Integration Activity metadata, for a SIEM. Being replaced by Compliance activities.
  flows: []
  scope: app_activity:read
- description: The member list.
  flows: []
  scope: members:read
- description: Every team.
  flows: []
  scope: teams:read
- description: Change any team's members.
  flows: []
  scope: teams:write
- description: Every agent, run and app in the organization.
  flows: []
  scope: agents:read
- description: Budgets, usage and requests.
  flows: []
  scope: budgets:read
- description: Change budgets, decide requests.
  flows: []
  scope: budgets:write
- description: Tool policies and access requests.
  flows: []
  scope: agent_controls:read
- description: Allow or block tools, decide requests, turn any agent on or off.
  flows: []
  scope: agent_controls:write
slug: dataleap-scopes
source_filename: dataleap-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-15''

  method: searched

  source: https://docs.dataleap.ai/developer/authentication

  docs: https://docs.dataleap.ai/developer/authentication#scopes

  name: Dataleap API key and MCP key scopes

  note: These are Dataleap API key / MCP key scopes, not OAuth 2.0 scopes; Dataleap documents no OAuth flow.

  scopes:

  - {name: ''cost_usage:read'', key: api, group: Usage, description: Your organization''s cost and usage data (Get Cost and Usage).}

  - {name: ''agents:read'', key: api, group: Usage, description: ''Every agent''''s purpose, owner, status, triggers, apps, and daily run counts. Never the agent''''s instructions. Covers List Agents, List Agent Runs, List Runs and List Apps.''}

  - {name: ''compliance_activities:read'', key: api, group: Compliance, description: ''Admin, security, and tool-call events, for a SIEM. Never a tool''''s input or output.''}

  - {name: ''compliance_org_data:read'', key: api, group: Compliance, description: The organization, its active members, and its roles with what each grants.}

  - {name: ''compliance_user_data:read'', key: api, group: Compliance, description: ''Every setup chat and run, with its messages, tool inputs, and tool results, for eDiscovery.''}

  - {name: ''app_activity:read'', key: api, group: Legacy, deprecated: true, description: ''Integration Activity metadata, for a SIEM. Being replaced by Compliance activities.''}

  - {name: ''members:read'', key: mcp, description: The member list., plan: ''Pro, Max, Enterprise'', source: https://docs.dataleap.ai/developer/mcp-server}

  - {name: ''teams:read'', key: mcp, description: Every team., plan: ''Pro, Max, Enterprise'', source: https://docs.dataleap.ai/developer/mcp-server}

  - {name: ''teams:write'', key: mcp, description: Change any team''s members., plan: ''Pro, Max, Enterprise'', source: https://docs.dataleap.ai/developer/mcp-server}

  - {name: ''agents:read'', key: mcp, description: ''Every agent, run and app in the organization.'', plan: Enterprise, source: https://docs.dataleap.ai/developer/mcp-server}

  - {name: ''budgets:read'', key: mcp, description: ''Budgets, usage and requests.'', plan: Enterprise, source: https://docs.dataleap.ai/developer/mcp-server}

  - {name: ''budgets:write'', key: mcp, description: ''Change budgets, decide requests.'', plan: Enterprise, source: https://docs.dataleap.ai/developer/mcp-server}

  - {name: ''agent_controls:read'', key: mcp, description: Tool policies and access requests., plan: Enterprise, source: https://docs.dataleap.ai/developer/mcp-server}

  - {name: ''agent_controls:write'', key: mcp, description: ''Allow or block tools, decide requests, turn any agent on or off.'', plan: Enterprise, source: https://docs.dataleap.ai/developer/mcp-server}

  '
source_yaml_url: https://artifacts.apis.io/dataleap/scopes/dataleap-scopes.yml
summary_line: 14 scopes
tags:
- Company
- AI Agents
- Agentic Automation
- Enterprise
- MCP
- Workflow Automation
- Compliance
token_bound: false
token_urls: []
---
