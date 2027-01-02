---
api_specs:
- filename: indexone-io-api-keys-api-openapi.yml
  format: yaml
  label: Index One API Keys API
  slug: indexone-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-api-keys-api-openapi.yml
- filename: indexone-io-authentication-api-openapi.yml
  format: yaml
  label: Index One Authentication API
  slug: indexone-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-authentication-api-openapi.yml
- filename: indexone-io-backtests-api-openapi.yml
  format: yaml
  label: Index One Backtests API
  slug: indexone-io-backtests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-backtests-api-openapi.yml
- filename: indexone-io-data-query-api-openapi.yml
  format: yaml
  label: Index One Data Query API
  slug: indexone-io-data-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-data-query-api-openapi.yml
- filename: indexone-io-datasets-api-openapi.yml
  format: yaml
  label: Index One Datasets API
  slug: indexone-io-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-datasets-api-openapi.yml
- filename: indexone-io-deliveries-api-openapi.yml
  format: yaml
  label: Index One Deliveries API
  slug: indexone-io-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-deliveries-api-openapi.yml
- filename: indexone-io-execution-engine-api-openapi.yml
  format: yaml
  label: Index One Execution Engine API
  slug: indexone-io-execution-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-execution-engine-api-openapi.yml
- filename: indexone-io-executions-api-openapi.yml
  format: yaml
  label: Index One Executions API
  slug: indexone-io-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-executions-api-openapi.yml
- filename: indexone-io-teams-api-openapi.yml
  format: yaml
  label: Index One Teams API
  slug: indexone-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-teams-api-openapi.yml
- filename: indexone-io-users-api-openapi.yml
  format: yaml
  label: Index One Users API
  slug: indexone-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-users-api-openapi.yml
- filename: indexone-io-workflows-api-openapi.yml
  format: yaml
  label: Index One Workflows API
  slug: indexone-io-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indexone-io/openapi/indexone-io-workflows-api-openapi.yml
authorization_urls: []
description: ''
docs: https://indexone.io/docs/mcp/connect
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Index One Scopes
name_suffix: OAuth Scopes
note: The REST API uses team API keys (x-api-key) and raw Cognito id tokens, not OAuth scopes.
oauth_evidence: true
overview: 'Index One publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Index One API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Index One
provider_slug: indexone-io
schemes: []
scope_count: 1
scope_names:
- https://mcp.indexone.io/mcp
scopes:
- description: Access to the Index One MCP server as the signed-in user (OAuth 2.1 authorization code + PKCE S256; token endpoint https://auth.indexone.io/oauth2/token).
  flows: []
  scope: https://mcp.indexone.io/mcp
slug: indexone-io-scopes
source_filename: indexone-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mcp.indexone.io/.well-known/oauth-authorization-server; https://mcp.indexone.io/.well-known/oauth-protected-resource\ndocs: https://indexone.io/docs/mcp/connect\nscopes:\n- name: https://mcp.indexone.io/mcp\n  description: Access to the Index One MCP server as the signed-in user (OAuth 2.1 authorization code + PKCE S256; token endpoint https://auth.indexone.io/oauth2/token).\n  surface: mcp\nnote: The REST API uses team API keys (x-api-key) and raw Cognito id tokens, not OAuth scopes.\n"
source_yaml_url: https://artifacts.apis.io/indexone-io/scopes/indexone-io-scopes.yml
summary_line: 1 scope
tags:
- Indices
- Index Calculation
- Backtesting
- Financial Data
- Investment Management
- ETFs
- MCP
- Fintech
token_bound: false
token_urls: []
---
