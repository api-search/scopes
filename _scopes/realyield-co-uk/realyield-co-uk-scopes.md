---
api_specs:
- filename: realyield-co-uk-data-api-openapi.yml
  format: yaml
  label: RealYield Data API
  slug: realyield-co-uk-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realyield-co-uk/openapi/realyield-co-uk-data-api-openapi.yml
- filename: realyield-co-uk-mcp-api-openapi.yml
  format: yaml
  label: RealYield MCP API
  slug: realyield-co-uk-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realyield-co-uk/openapi/realyield-co-uk-mcp-api-openapi.yml
authorization_urls:
- https://clerk.realyield.co.uk/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: RealYield Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'RealYield publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the RealYield API on a user''s behalf.


  Tokens are issued from https://clerk.realyield.co.uk/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: RealYield
provider_slug: realyield-co-uk
schemes:
- description: 'OAuth 2.1 with PKCE (S256) through RealYield''s Clerk sign-in, registering by Client ID Metadata Document. Find the authorization server from https://www.realyield.co.uk/.well-known/oauth-protected-resource/mcp. Details: https://www.realyield.co.uk/auth.md. Clerk publishes the full metadata at https://clerk.realyield.co.uk/.well-known/oauth-authorization-server.'
  flows:
  - authorizationUrl: https://clerk.realyield.co.uk/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://clerk.realyield.co.uk/oauth/token
  name: mcpOAuth
  source: openapi/realyield-co-uk-openapi.json
scope_count: 1
scope_names:
- profile
scopes:
- description: Your RealYield account identity, used for rate limiting only.
  flows:
  - authorizationCode
  scope: profile
slug: realyield-co-uk-scopes
source_filename: realyield-co-uk-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/realyield-co-uk-openapi.json\nschemes:\n- name: mcpOAuth\n  source: openapi/realyield-co-uk-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://clerk.realyield.co.uk/oauth/authorize\n    tokenUrl: https://clerk.realyield.co.uk/oauth/token\n  description: 'OAuth 2.1 with PKCE (S256) through RealYield''s Clerk sign-in, registering by\n    Client ID Metadata Document. Find the authorization server from https://www.realyield.co.uk/.well-known/oauth-protected-resource/mcp.\n    Details: https://www.realyield.co.uk/auth.md. Clerk publishes the full metadata at https://clerk.realyield.co.uk/.well-known/oauth-authorization-server.'\nscopes:\n- scope: profile\n  description: Your RealYield account identity, used for rate limiting only.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/realyield-co-uk-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/realyield-co-uk/scopes/realyield-co-uk-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Calculators
- Guides
- Templates
- UK Landlords
- Property Yield
- Tax Guidance
- Tenancy Documents
token_bound: false
token_urls:
- https://clerk.realyield.co.uk/oauth/token
---
