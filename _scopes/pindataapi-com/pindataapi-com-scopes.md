---
api_specs:
- filename: pindataapi-com-airbnb-boutique-stays-markets-api-openapi.yml
  format: yaml
  label: PinData API Airbnb Boutique Stays & Markets API
  slug: pindataapi-com-airbnb-boutique-stays-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pindataapi-com/openapi/pindataapi-com-airbnb-boutique-stays-markets-api-openapi.yml
- filename: pindataapi-com-creator-boards-profiles-api-openapi.yml
  format: yaml
  label: PinData API Creator Boards & Profiles API
  slug: pindataapi-com-creator-boards-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pindataapi-com/openapi/pindataapi-com-creator-boards-profiles-api-openapi.yml
- filename: pindataapi-com-pinterest-visual-pins-palette-api-openapi.yml
  format: yaml
  label: PinData API Pinterest Visual Pins & Palette API
  slug: pindataapi-com-pinterest-visual-pins-palette-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pindataapi-com/openapi/pindataapi-com-pinterest-visual-pins-palette-api-openapi.yml
- filename: pindataapi-com-system-telemetry-api-openapi.yml
  format: yaml
  label: PinData API System & Telemetry API
  slug: pindataapi-com-system-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pindataapi-com/openapi/pindataapi-com-system-telemetry-api-openapi.yml
- filename: pindataapi-com-visual-discovery-api-openapi.yml
  format: yaml
  label: PinData API Visual Discovery API
  slug: pindataapi-com-visual-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pindataapi-com/openapi/pindataapi-com-visual-discovery-api-openapi.yml
authorization_urls:
- https://mcp.pindataapi.com/oauth/authorize
description: ''
docs: https://pindataapi.com/mcp
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: PinData API Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'PinData API publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the PinData API API on a user''s behalf.


  Tokens are issued from https://mcp.pindataapi.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: PinData API
provider_slug: pindataapi-com
schemes:
- flows:
  - authorizationUrl: https://mcp.pindataapi.com/oauth/authorize
    flow: authorizationCode
    pkce: S256
    registrationUrl: https://mcp.pindataapi.com/oauth/register
    revocationUrl: https://mcp.pindataapi.com/oauth/revoke
    tokenUrl: https://mcp.pindataapi.com/oauth/token
  name: oauth2
scope_count: 1
scope_names:
- mcp:tools:read
scopes:
- description: Read-only scope for the PinData remote MCP server tools (the MCP guide describes it as "Read-Only Scope (mcp:tools:read)").
  flows:
  - authorizationCode
  scope: mcp:tools:read
slug: pindataapi-com-scopes
source_filename: pindataapi-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://mcp.pindataapi.com/.well-known/oauth-authorization-server\ndocs: https://pindataapi.com/mcp\nschemes:\n- name: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://mcp.pindataapi.com/oauth/authorize\n    tokenUrl: https://mcp.pindataapi.com/oauth/token\n    registrationUrl: https://mcp.pindataapi.com/oauth/register\n    revocationUrl: https://mcp.pindataapi.com/oauth/revoke\n    pkce: S256\nscopes:\n- scope: mcp:tools:read\n  description: Read-only scope for the PinData remote MCP server tools (the MCP guide describes it as \"Read-Only Scope (mcp:tools:read)\").\n  flows: [authorizationCode]\n  sources:\n  - https://mcp.pindataapi.com/.well-known/oauth-authorization-server\n  - https://api.pindataapi.com/.well-known/oauth-protected-resource\nnotes: OAuth applies to the MCP surface; the REST API uses x-api-key or Bearer pn_live_ keys (or keyless x402). The OpenAPI declares no oauth2 securityScheme,\
  \ only a Bearer scheme that also accepts an OAuth 2.1 token issued by mcp.pindataapi.com.\n"
source_yaml_url: https://artifacts.apis.io/pindataapi-com/scopes/pindataapi-com-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Company
- Pinterest
- Visual Search
- Color Palettes
- Short-Term Rental
- Travel Data
- MCP
- x402
- Web Data
token_bound: false
token_urls:
- https://mcp.pindataapi.com/oauth/token
---
