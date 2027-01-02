---
authorization_urls: []
description: ''
docs: https://harbormarket.ai/connect
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Harbor Scopes
name_suffix: OAuth Scopes
note: Scope names verbatim from scopes_supported; the provider publishes no per-scope descriptions. The consent screen lets the person choose what the agent may do (security page). A 403 means the token lacks the needed scope (SKILL.md troubleshooting).
oauth_evidence: true
overview: 'Harbor publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Harbor API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Harbor
provider_slug: harbormarket-ai
schemes: []
scope_count: 3
scope_names:
- mcp
- mcp:read
- mcp:write
scopes:
- description: Scope advertised by the Harbor MCP protected resource (general MCP access).
  flows: []
  scope: mcp
- description: Read access through the Harbor MCP server (advertised in scopes_supported).
  flows: []
  scope: mcp:read
- description: Write access through the Harbor MCP server (advertised in scopes_supported).
  flows: []
  scope: mcp:write
slug: harbormarket-ai-scopes
source_filename: harbormarket-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://harbormarket.ai/.well-known/oauth-protected-resource\ndocs: https://harbormarket.ai/connect\nscopes:\n- name: mcp\n  description: Scope advertised by the Harbor MCP protected resource (general MCP access).\n- name: mcp:read\n  description: Read access through the Harbor MCP server (advertised in scopes_supported).\n- name: mcp:write\n  description: Write access through the Harbor MCP server (advertised in scopes_supported).\nnote: Scope names verbatim from scopes_supported; the provider publishes no per-scope descriptions. The consent screen lets the person choose what the agent may do (security page). A 403 means the token\n  lacks the needed scope (SKILL.md troubleshooting).\n"
source_yaml_url: https://artifacts.apis.io/harbormarket-ai/scopes/harbormarket-ai-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Marketplace
- AI Agents
- MCP
- Agentic Commerce
- Freelancing
- E-Commerce
- Payments
token_bound: false
token_urls: []
---
