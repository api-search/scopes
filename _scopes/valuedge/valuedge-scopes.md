---
api_specs:
- filename: valuedge-mcp-api-openapi.yml
  format: yaml
  label: ValuEdge MCP API
  slug: valuedge-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valuedge/openapi/valuedge-mcp-api-openapi.yml
- filename: valuedge-well-known-api-openapi.yml
  format: yaml
  label: ValuEdge .well Known API
  slug: valuedge-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valuedge/openapi/valuedge-well-known-api-openapi.yml
authorization_urls:
- https://axmttnzfvzsfhcruhmce.supabase.co/auth/v1/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: ValuEdge Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'ValuEdge publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the ValuEdge API on a user''s behalf.


  Tokens are issued from https://axmttnzfvzsfhcruhmce.supabase.co/auth/v1/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ValuEdge
provider_slug: valuedge
schemes:
- flows:
  - authorizationUrl: https://axmttnzfvzsfhcruhmce.supabase.co/auth/v1/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://axmttnzfvzsfhcruhmce.supabase.co/auth/v1/oauth/token
  name: valuedgeOAuth
  source: openapi/valuedge-openapi.yml
scope_count: 2
scope_names:
- openid
- profile
scopes:
- description: Identify the signed-in ValuEdge account.
  flows:
  - authorizationCode
  scope: openid
- description: Authorize the connected client for supported ValuEdge account tools.
  flows:
  - authorizationCode
  scope: profile
slug: valuedge-scopes
source_filename: valuedge-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: derived\nsource: openapi/valuedge-openapi.yml\nschemes:\n- name: valuedgeOAuth\n  source: openapi/valuedge-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://axmttnzfvzsfhcruhmce.supabase.co/auth/v1/oauth/authorize\n    tokenUrl: https://axmttnzfvzsfhcruhmce.supabase.co/auth/v1/oauth/token\nscopes:\n- scope: openid\n  description: Identify the signed-in ValuEdge account.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/valuedge-openapi.yml\n- scope: profile\n  description: Authorize the connected client for supported ValuEdge account tools.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/valuedge-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/valuedge/scopes/valuedge-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Valuation
- Portfolio Tracking
- Stock Screener
token_bound: false
token_urls:
- https://axmttnzfvzsfhcruhmce.supabase.co/auth/v1/oauth/token
---
