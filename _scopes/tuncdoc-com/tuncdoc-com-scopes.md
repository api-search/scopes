---
api_specs:
- filename: tuncdoc-com-docs-api-openapi.yml
  format: yaml
  label: Tunc Doc Docs API
  slug: tuncdoc-com-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuncdoc-com/openapi/tuncdoc-com-docs-api-openapi.yml
- filename: tuncdoc-com-storage-api-openapi.yml
  format: yaml
  label: Tunc Doc Storage API
  slug: tuncdoc-com-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuncdoc-com/openapi/tuncdoc-com-storage-api-openapi.yml
- filename: tuncdoc-com-tool-api-openapi.yml
  format: yaml
  label: Tunc Doc Tool API
  slug: tuncdoc-com-tool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuncdoc-com/openapi/tuncdoc-com-tool-api-openapi.yml
authorization_urls:
- https://core.tunc.ai/oauth/authorize
description: ''
docs: https://tuncdoc.com/docs
flows:
- authorizationCode
- deviceAuthorization
kind: oauth-scopes
layout: scope
method: searched
name: Tunc Doc Scopes
name_suffix: OAuth Scopes
note: 'Scopes are shared Tunc Orb scopes. Docs error table: "Reading needs orb.read; creating, editing and Create Art need orb.write; deleting needs orb.delete." A 403 forbidden carries details.missing_scope.'
oauth_evidence: true
overview: 'Tunc Doc publishes 3 OAuth 2.0 scopes via the authorizationCode and deviceAuthorization flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Tunc Doc API on a user''s behalf.


  Tokens are issued from https://core.tunc.ai/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Tunc Doc
provider_slug: tuncdoc-com
schemes:
- description: Sign in with Tunc (OAuth 2.1 with PKCE, or the device flow).
  flows:
  - authorizationUrl: https://core.tunc.ai/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://core.tunc.ai/oauth/token
  - flow: deviceAuthorization
    tokenUrl: https://core.tunc.ai/oauth/token
  name: oauth
  source: openapi/tuncdoc-com-openapi.yml
scope_count: 3
scope_names:
- orb.delete
- orb.read
- orb.write
scopes:
- description: Delete docs, sheets and decks
  flows:
  - authorizationCode
  - deviceAuthorization
  scope: orb.delete
- description: Read docs, sheets and decks
  flows:
  - authorizationCode
  - deviceAuthorization
  scope: orb.read
- description: Create and edit docs, sheets and decks
  flows:
  - authorizationCode
  - deviceAuthorization
  scope: orb.write
slug: tuncdoc-com-scopes
source_filename: tuncdoc-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://tuncdoc.com/docs\nschemes:\n- name: oauth\n  source: openapi/tuncdoc-com-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://core.tunc.ai/oauth/authorize\n    tokenUrl: https://core.tunc.ai/oauth/token\n  - flow: deviceAuthorization\n    tokenUrl: https://core.tunc.ai/oauth/token\n  description: Sign in with Tunc (OAuth 2.1 with PKCE, or the device flow).\nscopes:\n- scope: orb.delete\n  description: Delete docs, sheets and decks\n  flows:\n  - authorizationCode\n  - deviceAuthorization\n  sources:\n  - openapi/tuncdoc-com-openapi.yml\n- scope: orb.read\n  description: Read docs, sheets and decks\n  flows:\n  - authorizationCode\n  - deviceAuthorization\n  sources:\n  - openapi/tuncdoc-com-openapi.yml\n- scope: orb.write\n  description: Create and edit docs, sheets and decks\n  flows:\n  - authorizationCode\n  - deviceAuthorization\n  sources:\n  - openapi/tuncdoc-com-openapi.yml\ndocs:\
  \ https://tuncdoc.com/docs\nnote: 'Scopes are shared Tunc Orb scopes. Docs error table: \"Reading needs orb.read; creating, editing and Create Art need orb.write; deleting needs orb.delete.\" A 403 forbidden carries details.missing_scope.'\n"
source_yaml_url: https://artifacts.apis.io/tuncdoc-com/scopes/tuncdoc-com-scopes.yml
summary_line: 3 scopes · authorizationCode/deviceAuthorization
tags:
- Company
- Documents
- Spreadsheets
- Presentations
- AI Agents
- MCP
- A2A
- Office Formats
token_bound: false
token_urls:
- https://core.tunc.ai/oauth/token
---
