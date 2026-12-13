---
api_specs:
- filename: presify-io-discovery-api-openapi.yml
  format: yaml
  label: Presify Discovery API
  slug: presify-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presify-io/openapi/presify-io-discovery-api-openapi.yml
- filename: presify-io-documents-api-openapi.yml
  format: yaml
  label: Presify Documents API
  slug: presify-io-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presify-io/openapi/presify-io-documents-api-openapi.yml
- filename: presify-io-health-api-openapi.yml
  format: yaml
  label: Presify Health API
  slug: presify-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presify-io/openapi/presify-io-health-api-openapi.yml
- filename: presify-io-mcp-api-openapi.yml
  format: yaml
  label: Presify MCP API
  slug: presify-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presify-io/openapi/presify-io-mcp-api-openapi.yml
- filename: presify-io-oauth-api-openapi.yml
  format: yaml
  label: Presify OAuth API
  slug: presify-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presify-io/openapi/presify-io-oauth-api-openapi.yml
authorization_urls:
- https://app.presify.io/api/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Presify Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Presify publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Presify API on a user''s behalf.


  Tokens are issued from https://app.presify.io/api/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Presify
provider_slug: presify-io
schemes:
- description: OAuth 2.0 authorization code with PKCE (S256 required). Clients register at https://app.presify.io/api/oauth/register (dynamic client registration), or use the https URL of their Client ID Metadata Document as client_id with no registration; metadata at https://app.presify.io/.well-known/oauth-authorization-server. Revocation at https://app.presify.io/api/oauth/revoke.
  flows:
  - authorizationUrl: https://app.presify.io/api/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://app.presify.io/api/oauth/token
  name: oauth2
  source: openapi/presify-io-openapi.json
scope_count: 1
scope_names:
- presify:read
scopes:
- description: Read presence history the connected person may see in Presify. The only scope; every tool is read-only.
  flows:
  - authorizationCode
  scope: presify:read
slug: presify-io-scopes
source_filename: presify-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/presify-io-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/presify-io-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.presify.io/api/oauth/authorize\n    tokenUrl: https://app.presify.io/api/oauth/token\n  description: OAuth 2.0 authorization code with PKCE (S256 required). Clients register at https://app.presify.io/api/oauth/register\n    (dynamic client registration), or use the https URL of their Client ID Metadata Document\n    as client_id with no registration; metadata at https://app.presify.io/.well-known/oauth-authorization-server.\n    Revocation at https://app.presify.io/api/oauth/revoke.\nscopes:\n- scope: presify:read\n  description: Read presence history the connected person may see in Presify. The only scope;\n    every tool is read-only.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/presify-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/presify-io/scopes/presify-io-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Company
- Team
- Presence
- Monitoring
- Artificial Intelligence
token_bound: false
token_urls:
- https://app.presify.io/api/oauth/token
---
