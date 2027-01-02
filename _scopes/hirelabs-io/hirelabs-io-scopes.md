---
authorization_urls: []
description: ''
docs: https://hirelabs.io/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Hirelabs Scopes
name_suffix: OAuth Scopes
note: Scope identifiers come from scopes_supported in the protected-resource and authorization-server metadata (both HTTP 200). Descriptions are the consent wording on the docs page, paired by order and meaning; the docs do not print the identifiers beside them.
oauth_evidence: true
overview: 'Hirelabs publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Hirelabs API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Hirelabs
provider_slug: hirelabs-io
schemes: []
scope_count: 4
scope_names:
- talent:read
- match:run
- roles:write
- chat:write
scopes:
- description: See your roles, AI search matches, the profiles they open and your chats
  flows: []
  scope: talent:read
- description: Run AI searches for your roles (they use your plan's searches)
  flows: []
  scope: match:run
- description: Add roles, save people and update applicants
  flows: []
  scope: roles:write
- description: Start chats and send messages for you
  flows: []
  scope: chat:write
slug: hirelabs-io-scopes
source_filename: hirelabs-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://hirelabs.io/.well-known/oauth-protected-resource/mcp\ndocs: https://hirelabs.io/docs/mcp\nnote: Scope identifiers come from scopes_supported in the protected-resource and authorization-server metadata (both HTTP 200). Descriptions are the consent wording on the docs page, paired by order and\n  meaning; the docs do not print the identifiers beside them.\nscopes:\n- name: talent:read\n  description: See your roles, AI search matches, the profiles they open and your chats\n  source: https://hirelabs.io/.well-known/oauth-authorization-server\n- name: match:run\n  description: Run AI searches for your roles (they use your plan's searches)\n  source: https://hirelabs.io/.well-known/oauth-authorization-server\n- name: roles:write\n  description: Add roles, save people and update applicants\n  source: https://hirelabs.io/.well-known/oauth-authorization-server\n- name: chat:write\n  description: Start chats and send messages\
  \ for you\n  source: https://hirelabs.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/hirelabs-io/scopes/hirelabs-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Recruiting
- Hiring
- iGaming
- Web3
- Talent Search
- Artificial Intelligence
- MCP
token_bound: false
token_urls: []
---
