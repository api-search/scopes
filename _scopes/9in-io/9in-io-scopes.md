---
api_specs:
- filename: 9in-io-sessions-api-openapi.yml
  format: yaml
  label: 9in Sessions API
  slug: 9in-io-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/9in-io/openapi/9in-io-sessions-api-openapi.yml
- filename: 9in-io-users-api-openapi.yml
  format: yaml
  label: 9in Users API
  slug: 9in-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/9in-io/openapi/9in-io-users-api-openapi.yml
authorization_urls: []
description: ''
docs: https://9in.io/docs/reference/management-api/
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: searched
name: 9in Scopes
name_suffix: OAuth Scopes
note: Tenant APIs define their own custom scopes (up to 100 per tenant); those are customer-defined and not listed here.
oauth_evidence: true
overview: '9in publishes 6 OAuth 2.0 scopes via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the 9in API on a user''s behalf.


  Tokens are issued from https://{tenant}.9in.app/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: 9in
provider_slug: 9in-io
schemes:
- description: A confidential application with management scopes. Authenticate to the token endpoint with HTTP Basic (client_id:client_secret).
  flows:
  - flow: clientCredentials
    tokenUrl: https://{tenant}.9in.app/oauth/token
  name: clientCredentials
  source: openapi/9in-io-openapi.yml
scope_count: 6
scope_names:
- management:sessions:write
- management:users:read
- management:users:write
- openid
- offline_access
- console
scopes:
- description: End sessions
  flows:
  - clientCredentials
  scope: management:sessions:write
- description: List, search and read users and their sessions
  flows:
  - clientCredentials
  scope: management:users:read
- description: Create, update, import, block and delete users; create login links
  flows:
  - clientCredentials
  scope: management:users:write
- description: Include openid for an ID token (default scope on the authorize endpoint)
  flows:
  - authorizationCode
  scope: openid
- description: Include offline_access for a refresh token
  flows:
  - authorizationCode
  scope: offline_access
- description: Scope the 9in MCP server (https://app.9in.io/mcp) advertises in its protected resource metadata and WWW-Authenticate challenge
  flows:
  - authorizationCode
  scope: console
slug: 9in-io-scopes
source_filename: 9in-io-scopes.yml
source_heading: OAuth Scopes
source_url: openapi/9in-io-openapi.yml
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://9in.io/docs/reference/management-api.md\nschemes:\n- name: clientCredentials\n  source: openapi/9in-io-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://{tenant}.9in.app/oauth/token\n  description: A confidential application with management scopes. Authenticate to the token endpoint with HTTP Basic (client_id:client_secret).\nscopes:\n- scope: management:sessions:write\n  description: End sessions\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/9in-io-openapi.yml\n- scope: management:users:read\n  description: List, search and read users and their sessions\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/9in-io-openapi.yml\n- scope: management:users:write\n  description: Create, update, import, block and delete users; create login links\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/9in-io-openapi.yml\n- scope: openid\n  description: Include openid for an ID token\
  \ (default scope on the authorize endpoint)\n  flows:\n  - authorizationCode\n  sources:\n  - https://9in.io/docs/reference/endpoints.md\n- scope: offline_access\n  description: Include offline_access for a refresh token\n  flows:\n  - authorizationCode\n  sources:\n  - https://9in.io/docs/reference/endpoints.md\n- scope: console\n  description: Scope the 9in MCP server (https://app.9in.io/mcp) advertises in its protected resource metadata and WWW-Authenticate challenge\n  flows:\n  - authorizationCode\n  sources:\n  - https://app.9in.io/.well-known/oauth-protected-resource\ndocs: https://9in.io/docs/reference/management-api/\nsources:\n- openapi/9in-io-openapi.yml\n- https://9in.io/docs/reference/management-api.md\n- https://9in.io/docs/reference/endpoints.md\n- https://app.9in.io/.well-known/oauth-protected-resource\nnote: Tenant APIs define their own custom scopes (up to 100 per tenant); those are customer-defined and not listed here.\n"
source_yaml_url: https://artifacts.apis.io/9in-io/scopes/9in-io-scopes.yml
summary_line: 6 scopes · clientCredentials
tags:
- Authentication
- Identity
- OAuth
- OpenID Connect
- SSO
- Passkeys
- MCP
- Developer Tools
- User Management
- Company
token_bound: false
token_urls:
- https://{tenant}.9in.app/oauth/token
---
