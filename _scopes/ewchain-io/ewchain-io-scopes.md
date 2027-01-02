---
api_specs:
- filename: ewchain-io-account-api-openapi.yml
  format: yaml
  label: ewchain.io Account API
  slug: ewchain-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ewchain-io/openapi/ewchain-io-account-api-openapi.yml
- filename: ewchain-io-auth-api-openapi.yml
  format: yaml
  label: ewchain.io Auth API
  slug: ewchain-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ewchain-io/openapi/ewchain-io-auth-api-openapi.yml
- filename: ewchain-io-data-api-openapi.yml
  format: yaml
  label: ewchain.io Data API
  slug: ewchain-io-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ewchain-io/openapi/ewchain-io-data-api-openapi.yml
- filename: ewchain-io-health-api-openapi.yml
  format: yaml
  label: ewchain.io Health API
  slug: ewchain-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ewchain-io/openapi/ewchain-io-health-api-openapi.yml
- filename: ewchain-io-mcp-api-openapi.yml
  format: yaml
  label: ewchain.io MCP API
  slug: ewchain-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ewchain-io/openapi/ewchain-io-mcp-api-openapi.yml
- filename: ewchain-io-oauth-api-openapi.yml
  format: yaml
  label: ewchain.io OAuth API
  slug: ewchain-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ewchain-io/openapi/ewchain-io-oauth-api-openapi.yml
- filename: ewchain-io-safc-v1-api-openapi.yml
  format: yaml
  label: ewchain.io SAFc v1 API
  slug: ewchain-io-safc-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ewchain-io/openapi/ewchain-io-safc-v1-api-openapi.yml
authorization_urls:
- https://ewchain.io/oauth/authorize
description: ''
docs: https://ewchain.io/mcp
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: ewchain.io Scopes
name_suffix: OAuth Scopes
note: Single scope; the MCP page states every tool is read-only with scope mcp:read, and AS metadata scopes_supported lists only mcp:read.
oauth_evidence: true
overview: 'ewchain.io publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the ewchain.io API on a user''s behalf.


  Tokens are issued from https://ewchain.io/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ewchain.io
provider_slug: ewchain-io
schemes:
- description: OAuth 2.1 access token obtained via authorization_code + PKCE. AI clients can register dynamically using RFC 7591.
  flows:
  - authorizationUrl: https://ewchain.io/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://ewchain.io/oauth/token
  name: bearerOAuth
  source: openapi/ewchain-io-openapi.yml
scope_count: 1
scope_names:
- mcp:read
scopes:
- description: Read-only access to public ewchain.io data via the MCP server and API.
  flows:
  - authorizationCode
  scope: mcp:read
slug: ewchain-io-scopes
source_filename: ewchain-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://ewchain.io/.well-known/oauth-authorization-server\n- https://ewchain.io/mcp\n- openapi/ewchain-io-openapi.yml\nschemes:\n- name: bearerOAuth\n  source: openapi/ewchain-io-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://ewchain.io/oauth/authorize\n    tokenUrl: https://ewchain.io/oauth/token\n  description: OAuth 2.1 access token obtained via authorization_code + PKCE. AI clients\n    can register dynamically using RFC 7591.\nscopes:\n- scope: mcp:read\n  description: Read-only access to public ewchain.io data via the MCP server and API.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/ewchain-io-openapi.yml\ndocs: https://ewchain.io/mcp\nnote: Single scope; the MCP page states every tool is read-only with scope mcp:read,\n  and AS metadata scopes_supported lists only mcp:read.\n"
source_yaml_url: https://artifacts.apis.io/ewchain-io/scopes/ewchain-io-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Company
- Energy
- Blockchain
- Web3
- Staking
- Tokenomics
- Sustainability
- MCP
- Open Data
token_bound: false
token_urls:
- https://ewchain.io/oauth/token
---
