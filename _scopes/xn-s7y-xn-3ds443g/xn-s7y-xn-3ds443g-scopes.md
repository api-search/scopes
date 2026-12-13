---
api_specs:
- filename: xn-s7y-xn-3ds443g-analytics-api-openapi.yml
  format: yaml
  label: Arasaka Oy Analytics API
  slug: xn-s7y-xn-3ds443g-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xn-s7y-xn-3ds443g/openapi/xn-s7y-xn-3ds443g-analytics-api-openapi.yml
- filename: xn-s7y-xn-3ds443g-campaign-packs-api-openapi.yml
  format: yaml
  label: Arasaka Oy Campaign packs API
  slug: xn-s7y-xn-3ds443g-campaign-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xn-s7y-xn-3ds443g/openapi/xn-s7y-xn-3ds443g-campaign-packs-api-openapi.yml
- filename: xn-s7y-xn-3ds443g-discovery-api-openapi.yml
  format: yaml
  label: Arasaka Oy Discovery API
  slug: xn-s7y-xn-3ds443g-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xn-s7y-xn-3ds443g/openapi/xn-s7y-xn-3ds443g-discovery-api-openapi.yml
- filename: xn-s7y-xn-3ds443g-links-api-openapi.yml
  format: yaml
  label: Arasaka Oy Links API
  slug: xn-s7y-xn-3ds443g-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xn-s7y-xn-3ds443g/openapi/xn-s7y-xn-3ds443g-links-api-openapi.yml
- filename: xn-s7y-xn-3ds443g-mcp-api-openapi.yml
  format: yaml
  label: Arasaka Oy MCP API
  slug: xn-s7y-xn-3ds443g-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xn-s7y-xn-3ds443g/openapi/xn-s7y-xn-3ds443g-mcp-api-openapi.yml
- filename: xn-s7y-xn-3ds443g-oauth-api-openapi.yml
  format: yaml
  label: Arasaka Oy OAuth API
  slug: xn-s7y-xn-3ds443g-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xn-s7y-xn-3ds443g/openapi/xn-s7y-xn-3ds443g-oauth-api-openapi.yml
authorization_urls:
- https://xn--s7y.xn--3ds443g/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Arasaka Oy Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Arasaka Oy publishes 6 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Arasaka Oy API on a user''s behalf.


  Tokens are issued from https://xn--s7y.xn--3ds443g/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Arasaka Oy
provider_slug: xn-s7y-xn-3ds443g
schemes:
- description: 'Authorization code + PKCE S256 for a public client (no client secret). Token endpoint auth method is `none`. Flows are authorization code and refresh only: no client-credentials grant, no implicit grant, and no device code. An omitted scope grants `links:read` only. `links:disable` is granted only when explicitly requested. `analytics:read` is granted only when explicitly requested. Access tokens are sent as `Authorization: Bearer` on `POST /mcp` only and are bound to the canonical MCP resource. REST `/v1` does not accept them.'
  flows:
  - authorizationUrl: https://xn--s7y.xn--3ds443g/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://xn--s7y.xn--3ds443g/oauth/token
  name: oauth2
  source: openapi/xn-s7y-xn-3ds443g-openapi.json
scope_count: 6
scope_names:
- analytics:read
- batches:create
- links:create
- links:disable
- links:read
- links:update
scopes:
- description: Read aggregate click statistics for your links
  flows:
  - authorizationCode
  scope: analytics:read
- description: Create a sync batch of short links
  flows:
  - authorizationCode
  scope: batches:create
- description: Create short links
  flows:
  - authorizationCode
  scope: links:create
- description: Disable links you own
  flows:
  - authorizationCode
  scope: links:disable
- description: Read links you own
  flows:
  - authorizationCode
  scope: links:read
- description: Update links you own
  flows:
  - authorizationCode
  scope: links:update
slug: xn-s7y-xn-3ds443g-scopes
source_filename: xn-s7y-xn-3ds443g-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/xn-s7y-xn-3ds443g-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/xn-s7y-xn-3ds443g-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://xn--s7y.xn--3ds443g/oauth/authorize\n    tokenUrl: https://xn--s7y.xn--3ds443g/oauth/token\n  description: 'Authorization code + PKCE S256 for a public client (no client secret). Token\n    endpoint auth method is `none`. Flows are authorization code and refresh only: no client-credentials\n    grant, no implicit grant, and no device code. An omitted scope grants `links:read` only.\n    `links:disable` is granted only when explicitly requested. `analytics:read` is granted only\n    when explicitly requested. Access tokens are sent as `Authorization: Bearer` on `POST /mcp`\n    only and are bound to the canonical MCP resource. REST `/v1` does not accept them.'\nscopes:\n- scope: analytics:read\n  description: Read aggregate click statistics for\
  \ your links\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/xn-s7y-xn-3ds443g-openapi.json\n- scope: batches:create\n  description: Create a sync batch of short links\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/xn-s7y-xn-3ds443g-openapi.json\n- scope: links:create\n  description: Create short links\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/xn-s7y-xn-3ds443g-openapi.json\n- scope: links:disable\n  description: Disable links you own\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/xn-s7y-xn-3ds443g-openapi.json\n- scope: links:read\n  description: Read links you own\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/xn-s7y-xn-3ds443g-openapi.json\n- scope: links:update\n  description: Update links you own\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/xn-s7y-xn-3ds443g-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/xn-s7y-xn-3ds443g/scopes/xn-s7y-xn-3ds443g-scopes.yml
summary_line: 6 scopes · authorizationCode
tags:
- Company
- Short Links
- QR Codes
- Finland
token_bound: false
token_urls:
- https://xn--s7y.xn--3ds443g/oauth/token
---
