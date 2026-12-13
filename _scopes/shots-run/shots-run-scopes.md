---
authorization_urls:
- https://shots.run/connect
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Shots Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Shots publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Shots API on a user''s behalf.


  Tokens are issued from https://shots.run/api/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Shots
provider_slug: shots-run
schemes:
- flows:
  - authorizationUrl: https://shots.run/connect
    flow: authorizationCode
    tokenUrl: https://shots.run/api/oauth2/token
  name: oauth2
  source: openapi/shots-run-openapi.json
scope_count: 1
scope_names:
- mcp
scopes:
- description: Access Shots MCP tools
  flows:
  - authorizationCode
  scope: mcp
slug: shots-run-scopes
source_filename: shots-run-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/shots-run-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/shots-run-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://shots.run/connect\n    tokenUrl: https://shots.run/api/oauth2/token\nscopes:\n- scope: mcp\n  description: Access Shots MCP tools\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shots-run-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/shots-run/scopes/shots-run-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Artificial Intelligence
- App Store
- Screenshot Generator
- Localization
- MCP
token_bound: false
token_urls:
- https://shots.run/api/oauth2/token
---
