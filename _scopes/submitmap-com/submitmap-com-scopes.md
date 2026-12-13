---
api_specs:
- filename: submitmap-com-mcp-api-openapi.yml
  format: yaml
  label: SubmitMap MCP API
  slug: submitmap-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/submitmap-com/openapi/submitmap-com-mcp-api-openapi.yml
authorization_urls:
- https://submitmap.com/api/oauth/authorize
description: ''
docs: https://submitmap.com/auth.md
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: SubmitMap Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'SubmitMap publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the SubmitMap API on a user''s behalf.


  Tokens are issued from https://submitmap.com/api/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: SubmitMap
provider_slug: submitmap-com
schemes:
- description: Dynamic client registration and PKCE (ADR 0021). See https://submitmap.com/auth.md.
  flows:
  - authorizationUrl: https://submitmap.com/api/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://submitmap.com/api/oauth/token
  name: oauth2
  source: openapi/submitmap-com-openapi.yml
scope_count: 1
scope_names:
- submitmap
scopes:
- description: 'Act on the maker''s own SubmitMap account. Per auth.md: every account call runs as that account under row level security; a token reaches one account and nothing else.'
  flows:
  - authorizationCode
  scope: submitmap
slug: submitmap-com-scopes
source_filename: submitmap-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://submitmap.com/auth.md\ndocs: https://submitmap.com/auth.md\nschemes:\n- name: oauth2\n  source: openapi/submitmap-com-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://submitmap.com/api/oauth/authorize\n    tokenUrl: https://submitmap.com/api/oauth/token\n  description: Dynamic client registration and PKCE (ADR 0021). See https://submitmap.com/auth.md.\nscopes:\n- scope: submitmap\n  description: \"Act on the maker's own SubmitMap account. Per auth.md: every account call runs as that account under row level security; a token reaches one account and nothing else.\"\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/submitmap-com-openapi.yml\n  - https://submitmap.com/auth.md\n"
source_yaml_url: https://artifacts.apis.io/submitmap-com/scopes/submitmap-com-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Company
- Startup Directories
- Product Launch
- Marketing
- MCP
- AI Agents
- Software-as-a-Service
token_bound: false
token_urls:
- https://submitmap.com/api/oauth/token
---
