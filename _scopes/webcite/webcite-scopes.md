---
api_specs:
- filename: webcite-check-quotes-api-openapi.yml
  format: yaml
  label: Webcite Check quotes API
  slug: webcite-check-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-check-quotes-api-openapi.yml
- filename: webcite-figures-and-conflicts-api-openapi.yml
  format: yaml
  label: Webcite Figures and conflicts API
  slug: webcite-figures-and-conflicts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-figures-and-conflicts-api-openapi.yml
- filename: webcite-parse-documents-api-openapi.yml
  format: yaml
  label: Webcite Parse documents API
  slug: webcite-parse-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-parse-documents-api-openapi.yml
- filename: webcite-retained-sources-api-openapi.yml
  format: yaml
  label: Webcite Retained sources API
  slug: webcite-retained-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-retained-sources-api-openapi.yml
- filename: webcite-saved-citations-api-openapi.yml
  format: yaml
  label: Webcite Saved citations API
  slug: webcite-saved-citations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-saved-citations-api-openapi.yml
- filename: webcite-search-sources-api-openapi.yml
  format: yaml
  label: Webcite Search sources API
  slug: webcite-search-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-search-sources-api-openapi.yml
- filename: webcite-upload-api-openapi.yml
  format: yaml
  label: Webcite Upload API
  slug: webcite-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-upload-api-openapi.yml
- filename: webcite-verify-claims-api-openapi.yml
  format: yaml
  label: Webcite Verify claims API
  slug: webcite-verify-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-verify-claims-api-openapi.yml
authorization_urls:
- https://api.webcite.co/api/v1/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Webcite Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Webcite publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Webcite API on a user''s behalf.


  Tokens are issued from https://api.webcite.co/api/v1/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Webcite
provider_slug: webcite
schemes:
- description: 'OAuth 2.0 authorization code flow with PKCE (S256) for the hosted MCP server at https://api.webcite.co/mcp. Clients register dynamically or use a Client ID Metadata Document. Discovery: https://api.webcite.co/.well-known/oauth-authorization-server. The REST operations here take the x-api-key header.'
  flows:
  - authorizationUrl: https://api.webcite.co/api/v1/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.webcite.co/api/v1/oauth/token
  name: oauth2
  source: openapi/webcite-openapi.json
scope_count: 1
scope_names:
- webcite:mcp
scopes:
- description: Use the Webcite MCP tools, billed to your account like an API key.
  flows:
  - authorizationCode
  scope: webcite:mcp
slug: webcite-scopes
source_filename: webcite-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/webcite-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/webcite-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.webcite.co/api/v1/oauth/authorize\n    tokenUrl: https://api.webcite.co/api/v1/oauth/token\n  description: 'OAuth 2.0 authorization code flow with PKCE (S256) for the hosted MCP server\n    at https://api.webcite.co/mcp. Clients register dynamically or use a Client ID Metadata\n    Document. Discovery: https://api.webcite.co/.well-known/oauth-authorization-server. The\n    REST operations here take the x-api-key header.'\nscopes:\n- scope: webcite:mcp\n  description: Use the Webcite MCP tools, billed to your account like an API key.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/webcite-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/webcite/scopes/webcite-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Artificial Intelligence
- Fact Checking
- Document Parsing
- Evidence
token_bound: false
token_urls:
- https://api.webcite.co/api/v1/oauth/token
---
