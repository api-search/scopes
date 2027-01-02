---
authorization_urls: []
description: ''
docs: https://agentxray.ai/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: AgentXray Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'AgentXray publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the AgentXray API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AgentXray
provider_slug: agentxray-ai
schemes: []
scope_count: 2
scope_names:
- mcp:read
- mcp:write
scopes:
- description: Read tools over the MCP connector (measured profit, ads, stock, listings, account health).
  flows: []
  scope: mcp:read
- description: Prepare drafts (draft_* tools) that a person approves in the browser; the docs say drafting is enabled on the consent screen ("Also let it prepare drafts").
  flows: []
  scope: mcp:write
slug: agentxray-ai-scopes
source_filename: agentxray-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://agentxray.ai/.well-known/oauth-protected-resource\n- https://agentxray.ai/.well-known/oauth-authorization-server\ndocs: https://agentxray.ai/docs/mcp\nscopes:\n- name: mcp:read\n  description: Read tools over the MCP connector (measured profit, ads, stock, listings, account health).\n- name: mcp:write\n  description: Prepare drafts (draft_* tools) that a person approves in the browser; the docs say drafting is enabled\n    on the consent screen (\"Also let it prepare drafts\").\n"
source_yaml_url: https://artifacts.apis.io/agentxray-ai/scopes/agentxray-ai-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Amazon
- E-Commerce
- Marketplace Sellers
- Advertising
- MCP
- Analytics
- AI Agents
token_bound: false
token_urls: []
---
