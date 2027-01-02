---
authorization_urls: []
description: ''
docs: https://fortunest.ai/docs/mcp.html
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Fortunest Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Fortunest publishes 12 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Fortunest API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Fortunest
provider_slug: fortunest-ai
schemes: []
scope_count: 12
scope_names:
- assistant:spend
- connectors:sync
- context:read
- dashboard:control
- dashboard:read
- memory:write
- notes:write
- portfolio:read
- portfolio:write
- settings:write
- social:read
- social:write
scopes:
- description: ''
  flows: []
  scope: assistant:spend
- description: ''
  flows: []
  scope: connectors:sync
- description: ''
  flows: []
  scope: context:read
- description: ''
  flows: []
  scope: dashboard:control
- description: ''
  flows: []
  scope: dashboard:read
- description: ''
  flows: []
  scope: memory:write
- description: ''
  flows: []
  scope: notes:write
- description: ''
  flows: []
  scope: portfolio:read
- description: ''
  flows: []
  scope: portfolio:write
- description: ''
  flows: []
  scope: settings:write
- description: ''
  flows: []
  scope: social:read
- description: ''
  flows: []
  scope: social:write
slug: fortunest-ai-scopes
source_filename: fortunest-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://fortunest.ai/docs/mcp.html\n- https://app.fortunest.ai/.well-known/oauth-authorization-server\ndocs: https://fortunest.ai/docs/mcp.html\nauthorization_server: https://app.fortunest.ai\nscopes:\n- name: assistant:spend\n  documented: true\n  advertised_in: scopes_supported (authorization-server + protected-resource metadata)\n- name: connectors:sync\n  documented: true\n  advertised_in: scopes_supported (authorization-server + protected-resource metadata)\n- name: context:read\n  documented: true\n  advertised_in: scopes_supported (authorization-server + protected-resource metadata)\n- name: dashboard:control\n  documented: true\n  advertised_in: scopes_supported (authorization-server + protected-resource metadata)\n- name: dashboard:read\n  documented: true\n  advertised_in: scopes_supported (authorization-server + protected-resource metadata)\n- name: memory:write\n  documented: true\n  advertised_in: scopes_supported\
  \ (authorization-server + protected-resource metadata)\n- name: notes:write\n  documented: true\n  advertised_in: scopes_supported (authorization-server + protected-resource metadata)\n- name: portfolio:read\n  documented: true\n  advertised_in: scopes_supported (authorization-server + protected-resource metadata)\n- name: portfolio:write\n  documented: true\n  advertised_in: scopes_supported (authorization-server + protected-resource metadata)\n- name: settings:write\n  documented: true\n  advertised_in: scopes_supported (authorization-server + protected-resource metadata)\n- name: social:read\n  documented: true\n  advertised_in: scopes_supported (authorization-server + protected-resource metadata)\n- name: social:write\n  documented: true\n  advertised_in: scopes_supported (authorization-server + protected-resource metadata)\nnotes:\n- A smart asset search uses Fortunest’s paid AI, so it needs assistant:spend and an approval.\n- 'The docs give a read-only scope set for Claude Code:\
  \ context:read portfolio:read dashboard:read.'\n"
source_yaml_url: https://artifacts.apis.io/fortunest-ai/scopes/fortunest-ai-scopes.yml
summary_line: 12 scopes
tags:
- Company
- Portfolio Tracking
- Investing
- Personal Finance
- Artificial Intelligence
- MCP
- Cryptocurrency
- Fintech
token_bound: false
token_urls: []
---
