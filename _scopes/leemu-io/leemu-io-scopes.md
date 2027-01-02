---
api_specs:
- filename: leemu-io-openapi-generated.yml
  format: yaml
  label: Leemu OKRs API
  slug: leemu-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leemu-io/openapi/_ae-authored/leemu-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://leemu.io/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Leemu Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Leemu publishes 15 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Leemu API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Leemu
provider_slug: leemu-io
schemes: []
scope_count: 15
scope_names:
- okr:read:own
- okr:read:team
- okr:read:company
- okr:write:own
- okr:write:team
- okr:write:company
- checkin:write:own
- checkin:write:team
- strategy:read
- strategy:write
- report:read:own
- report:read:team
- report:read:company
- admin:teams
- admin:members
scopes:
- description: ''
  flows: []
  scope: okr:read:own
- description: ''
  flows: []
  scope: okr:read:team
- description: ''
  flows: []
  scope: okr:read:company
- description: ''
  flows: []
  scope: okr:write:own
- description: ''
  flows: []
  scope: okr:write:team
- description: ''
  flows: []
  scope: okr:write:company
- description: ''
  flows: []
  scope: checkin:write:own
- description: ''
  flows: []
  scope: checkin:write:team
- description: ''
  flows: []
  scope: strategy:read
- description: ''
  flows: []
  scope: strategy:write
- description: ''
  flows: []
  scope: report:read:own
- description: ''
  flows: []
  scope: report:read:team
- description: ''
  flows: []
  scope: report:read:company
- description: ''
  flows: []
  scope: admin:teams
- description: ''
  flows: []
  scope: admin:members
slug: leemu-io-scopes
source_filename: leemu-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-25''

  method: probed

  source: https://app.leemu.io/.well-known/oauth-protected-resource

  docs: https://leemu.io/docs/mcp

  applies_to: MCP server https://app.leemu.io/api/mcp (OAuth). The REST v1 API uses API tokens with no documented scopes.

  scopes:

  - name: okr:read:own

  - name: okr:read:team

  - name: okr:read:company

  - name: okr:write:own

  - name: okr:write:team

  - name: okr:write:company

  - name: checkin:write:own

  - name: checkin:write:team

  - name: strategy:read

  - name: strategy:write

  - name: report:read:own

  - name: report:read:team

  - name: report:read:company

  - name: admin:teams

  - name: admin:members

  '
source_yaml_url: https://artifacts.apis.io/leemu-io/scopes/leemu-io-scopes.yml
summary_line: 15 scopes
tags:
- Company
- OKRs
- Goal Management
- Productivity
- MCP
- Artificial Intelligence
- Performance Management
token_bound: false
token_urls: []
---
