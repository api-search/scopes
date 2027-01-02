---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Prompt Expert Scopes
name_suffix: OAuth Scopes
note: Scope list read from the served protected-resource and authorization-server metadata; the provider publishes no separate scope reference page.
oauth_evidence: true
overview: 'Prompt Expert publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Prompt Expert API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Prompt Expert
provider_slug: promptexpert-io
schemes: []
scope_count: 2
scope_names:
- mcp
- offline_access
scopes:
- description: Access to the Prompt Expert MCP server (resource https://api.promptexpert.io/mcp), as listed in scopes_supported.
  flows: []
  scope: mcp
- description: Refresh tokens (refresh_token grant is advertised by the authorization server).
  flows: []
  scope: offline_access
slug: promptexpert-io-scopes
source_filename: promptexpert-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://api.promptexpert.io/.well-known/oauth-protected-resource\nscopes:\n  - name: mcp\n    description: Access to the Prompt Expert MCP server (resource https://api.promptexpert.io/mcp), as listed in scopes_supported.\n    resource: https://api.promptexpert.io/mcp\n  - name: offline_access\n    description: Refresh tokens (refresh_token grant is advertised by the authorization server).\n    resource: https://api.promptexpert.io/mcp\nnote: Scope list read from the served protected-resource and authorization-server metadata; the provider publishes no separate scope reference page.\n"
source_yaml_url: https://artifacts.apis.io/promptexpert-io/scopes/promptexpert-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Artificial Intelligence
- Prompt Engineering
- MCP
- Generative AI
- Productivity
- Browser Extension
token_bound: false
token_urls: []
---
