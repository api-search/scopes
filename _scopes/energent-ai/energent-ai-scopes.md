---
authorization_urls: []
description: OAuth scopes documented for the Energent remote MCP server (OAuth 2.1 with PKCE).
docs: https://www.energent.ai/en/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Energent.ai Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Energent.ai publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Energent.ai API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Energent.ai
provider_slug: energent-ai
schemes: []
scope_count: 2
scope_names:
- audit
- offline_access
scopes:
- description: Required scope for MCP clients to start and manage Energent audits (docs list "audit (required)").
  flows: []
  scope: audit
- description: Allows refresh tokens; docs state access tokens last 1 hour and refresh automatically, with a connection lasting up to 90 days.
  flows: []
  scope: offline_access
slug: energent-ai-scopes
source_filename: energent-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://www.energent.ai/en/docs/mcp\ndocs: https://www.energent.ai/en/docs/mcp\ndescription: OAuth scopes documented for the Energent remote MCP server (OAuth 2.1 with PKCE).\nscopes:\n- name: audit\n  required: true\n  description: Required scope for MCP clients to start and manage Energent audits (docs list \"audit (required)\").\n- name: offline_access\n  required: false\n  description: Allows refresh tokens; docs state access tokens last 1 hour and refresh automatically, with a connection lasting up to 90 days.\n"
source_yaml_url: https://artifacts.apis.io/energent-ai/scopes/energent-ai-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Data Analysis
- Document Extraction
- Quality Control
- Spreadsheets
- MCP
token_bound: false
token_urls: []
---
