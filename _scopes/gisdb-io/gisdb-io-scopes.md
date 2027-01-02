---
api_specs:
- filename: gisdb-io-gisdb-api-openapi.yml
  format: yaml
  label: GISDB Gisdb API
  slug: gisdb-io-gisdb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gisdb-io/openapi/gisdb-io-gisdb-api-openapi.yml
- filename: gisdb-io-mcp-api-openapi.yml
  format: yaml
  label: GISDB MCP API
  slug: gisdb-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gisdb-io/openapi/gisdb-io-mcp-api-openapi.yml
- filename: gisdb-io-oauth-api-openapi.yml
  format: yaml
  label: GISDB OAuth API
  slug: gisdb-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gisdb-io/openapi/gisdb-io-oauth-api-openapi.yml
authorization_urls:
- https://gisdb.io/oauth/authorize
description: ''
docs: https://gisdb.io/.well-known/oauth-protected-resource
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: GISDB Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'GISDB publishes 4 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the GISDB API on a user''s behalf.


  Tokens are issued from https://gisdb.io/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: GISDB
provider_slug: gisdb-io
schemes:
- description: Explicit account consent with an exact product audience and supported permissions.
  flows:
  - authorizationUrl: https://gisdb.io/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://gisdb.io/oauth/token
  name: oauth2
  source: openapi/gisdb-io-openapi.yml
scope_count: 4
scope_names:
- gisdb:billing
- gisdb:checkout
- gisdb:read
- gisdb:write
scopes:
- description: Manage the connected GISDB account's subscription billing
  flows:
  - authorizationCode
  scope: gisdb:billing
- description: Create checkout for an exact reviewed GISDB offer
  flows:
  - authorizationCode
  scope: gisdb:checkout
- description: Read the connected GISDB account's searches and orders
  flows:
  - authorizationCode
  scope: gisdb:read
- description: Save and update the connected GISDB account's searches
  flows:
  - authorizationCode
  scope: gisdb:write
slug: gisdb-io-scopes
source_filename: gisdb-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: openapi/gisdb-io-openapi.yml; https://gisdb.io/llms.txt; https://gisdb.io/.well-known/oauth-protected-resource\nschemes:\n- name: oauth2\n  source: openapi/gisdb-io-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://gisdb.io/oauth/authorize\n    tokenUrl: https://gisdb.io/oauth/token\n  description: Explicit account consent with an exact product audience and supported permissions.\nscopes:\n- scope: gisdb:billing\n  description: Manage the connected GISDB account's subscription billing\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gisdb-io-openapi.yml\n- scope: gisdb:checkout\n  description: Create checkout for an exact reviewed GISDB offer\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gisdb-io-openapi.yml\n- scope: gisdb:read\n  description: Read the connected GISDB account's searches and orders\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gisdb-io-openapi.yml\n\
  - scope: gisdb:write\n  description: Save and update the connected GISDB account's searches\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gisdb-io-openapi.yml\ndocs: https://gisdb.io/.well-known/oauth-protected-resource\nnotes:\n- 'Per-tool scopes from live tools/list: gisdb:read (get_search, list_saved_searches, get_order, get_lead_updates), gisdb:write (start/continue/save search, set_lead_updates), gisdb:checkout (create_checkout), gisdb:billing (open_billing_portal, cancel_subscription).'\ndocs_related:\n- https://gisdb.io/mcp/tools\n"
source_yaml_url: https://artifacts.apis.io/gisdb-io/scopes/gisdb-io-scopes.yml
summary_line: 4 scopes · authorizationCode
tags:
- Company
- Property Records
- Real Estate
- GIS
- Leads
- County Data
- MCP
token_bound: false
token_urls:
- https://gisdb.io/oauth/token
---
