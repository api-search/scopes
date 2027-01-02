---
api_specs:
- filename: peelaway-io-account-api-openapi.yml
  format: yaml
  label: Peelaway Account API
  slug: peelaway-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-account-api-openapi.yml
- filename: peelaway-io-auth-api-openapi.yml
  format: yaml
  label: Peelaway Auth API
  slug: peelaway-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-auth-api-openapi.yml
- filename: peelaway-io-billing-api-openapi.yml
  format: yaml
  label: Peelaway Billing API
  slug: peelaway-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-billing-api-openapi.yml
- filename: peelaway-io-dashboard-api-openapi.yml
  format: yaml
  label: Peelaway Dashboard API
  slug: peelaway-io-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-dashboard-api-openapi.yml
- filename: peelaway-io-drafts-api-openapi.yml
  format: yaml
  label: Peelaway Drafts API
  slug: peelaway-io-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-drafts-api-openapi.yml
- filename: peelaway-io-keys-api-openapi.yml
  format: yaml
  label: Peelaway Keys API
  slug: peelaway-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-keys-api-openapi.yml
- filename: peelaway-io-mcp-api-openapi.yml
  format: yaml
  label: Peelaway MCP API
  slug: peelaway-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-mcp-api-openapi.yml
- filename: peelaway-io-measurement-api-openapi.yml
  format: yaml
  label: Peelaway Measurement API
  slug: peelaway-io-measurement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-measurement-api-openapi.yml
- filename: peelaway-io-process-api-openapi.yml
  format: yaml
  label: Peelaway Process API
  slug: peelaway-io-process-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-process-api-openapi.yml
- filename: peelaway-io-profile-api-openapi.yml
  format: yaml
  label: Peelaway Profile API
  slug: peelaway-io-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-profile-api-openapi.yml
- filename: peelaway-io-profiles-api-openapi.yml
  format: yaml
  label: Peelaway Profiles API
  slug: peelaway-io-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-profiles-api-openapi.yml
- filename: peelaway-io-safety-api-openapi.yml
  format: yaml
  label: Peelaway Safety API
  slug: peelaway-io-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-safety-api-openapi.yml
- filename: peelaway-io-shares-api-openapi.yml
  format: yaml
  label: Peelaway Shares API
  slug: peelaway-io-shares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-shares-api-openapi.yml
- filename: peelaway-io-style-catalog-api-openapi.yml
  format: yaml
  label: Peelaway Style Catalog API
  slug: peelaway-io-style-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-style-catalog-api-openapi.yml
- filename: peelaway-io-webhooks-api-openapi.yml
  format: yaml
  label: Peelaway Webhooks API
  slug: peelaway-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peelaway-io/openapi/peelaway-io-webhooks-api-openapi.yml
authorization_urls:
- https://api.peelaway.io/auth/oauth2/authorize
description: ''
docs: https://peelaway.io/mcp
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Peelaway Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Peelaway publishes 5 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Peelaway API on a user''s behalf.


  Tokens are issued from https://api.peelaway.io/auth/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Peelaway
provider_slug: peelaway-io
schemes:
- description: OAuth 2.1 authorization for the canonical Peelaway MCP resource, with S256 PKCE and resource-bound access tokens.
  flows:
  - authorizationUrl: https://api.peelaway.io/auth/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://api.peelaway.io/auth/oauth2/token
  name: mcpOAuth
  source: openapi/peelaway-io-openapi.yml
scope_count: 5
scope_names:
- mcp:tools
- openid
- profile
- email
- offline_access
scopes:
- description: Create image edits and retrieve their status and results
  flows:
  - authorizationCode
  scope: mcp:tools
- description: OpenID Connect sign-in (advertised in authorization server metadata)
  flows: []
  scope: openid
- description: Profile claims (advertised in authorization server metadata)
  flows: []
  scope: profile
- description: Email claims (advertised in authorization server metadata)
  flows: []
  scope: email
- description: Refresh tokens (advertised in authorization server metadata)
  flows: []
  scope: offline_access
slug: peelaway-io-scopes
source_filename: peelaway-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- openapi/peelaway-io-openapi.yml\n- https://api.peelaway.io/.well-known/oauth-authorization-server/auth\n- https://mcp.peelaway.io/.well-known/oauth-protected-resource/mcp\nschemes:\n- name: mcpOAuth\n  source: openapi/peelaway-io-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.peelaway.io/auth/oauth2/authorize\n    tokenUrl: https://api.peelaway.io/auth/oauth2/token\n  description: OAuth 2.1 authorization for the canonical Peelaway MCP resource, with S256 PKCE and resource-bound access tokens.\nscopes:\n- scope: mcp:tools\n  description: Create image edits and retrieve their status and results\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/peelaway-io-openapi.yml\n- scope: openid\n  description: OpenID Connect sign-in (advertised in authorization server metadata)\n  sources:\n  - https://api.peelaway.io/.well-known/oauth-authorization-server/auth\n- scope: profile\n  description:\
  \ Profile claims (advertised in authorization server metadata)\n  sources:\n  - https://api.peelaway.io/.well-known/oauth-authorization-server/auth\n- scope: email\n  description: Email claims (advertised in authorization server metadata)\n  sources:\n  - https://api.peelaway.io/.well-known/oauth-authorization-server/auth\n- scope: offline_access\n  description: Refresh tokens (advertised in authorization server metadata)\n  sources:\n  - https://api.peelaway.io/.well-known/oauth-authorization-server/auth\ndocs: https://peelaway.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/peelaway-io/scopes/peelaway-io-scopes.yml
summary_line: 5 scopes · authorizationCode
tags:
- Company
- Image Editing
- Generative AI
- Background Removal
- Object Removal
- MCP
- Image Processing
- Webhook
token_bound: false
token_urls:
- https://api.peelaway.io/auth/oauth2/token
---
