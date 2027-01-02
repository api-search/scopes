---
api_specs:
- filename: balirent-io-areas-api-openapi.yml
  format: yaml
  label: BaliRent Areas API
  slug: balirent-io-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balirent-io/openapi/balirent-io-areas-api-openapi.yml
- filename: balirent-io-models-api-openapi.yml
  format: yaml
  label: BaliRent Models API
  slug: balirent-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balirent-io/openapi/balirent-io-models-api-openapi.yml
- filename: balirent-io-offers-api-openapi.yml
  format: yaml
  label: BaliRent Offers API
  slug: balirent-io-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balirent-io/openapi/balirent-io-offers-api-openapi.yml
- filename: balirent-io-variants-api-openapi.yml
  format: yaml
  label: BaliRent Variants API
  slug: balirent-io-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balirent-io/openapi/balirent-io-variants-api-openapi.yml
authorization_urls:
- https://balirent.io/oauth/authorize
description: ''
docs: https://balirent.io/en/mcp
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: BaliRent Scopes
name_suffix: OAuth Scopes
note: 'Docs: "Searching is always allowed; booking can be left off." The scopes govern the MCP server; the REST API needs no token.'
oauth_evidence: true
overview: 'BaliRent publishes 3 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the BaliRent API on a user''s behalf.


  Tokens are issued from https://balirent.io/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: BaliRent
provider_slug: balirent-io
schemes:
- description: 'Sign-in for AI assistants on the MCP server https://balirent.io/mcp: authorization code with PKCE (S256), public clients, dynamic registration or client ID metadata documents. Metadata: https://balirent.io/.well-known/oauth-authorization-server. The read-only endpoints below need no token.'
  flows:
  - authorizationUrl: https://balirent.io/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://balirent.io/oauth/token
  name: oauth2
  source: openapi/balirent-io-openapi.yml
scope_count: 3
scope_names:
- bookings:read
- bookings:write
- offers:read
scopes:
- description: See the status of a booking by its code
  flows:
  - authorizationCode
  scope: bookings:read
- description: 'Book a vehicle with the name and phone you give, and cancel bookings. The assistant cannot pay: any prepayment you make yourself on the booking page'
  flows:
  - authorizationCode
  scope: bookings:write
- description: Search scooters and cars, see rental shops' offers and prices for your dates
  flows:
  - authorizationCode
  scope: offers:read
slug: balirent-io-scopes
source_filename: balirent-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://balirent.io/en/mcp\nschemes:\n- name: oauth2\n  source: openapi/balirent-io-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://balirent.io/oauth/authorize\n    tokenUrl: https://balirent.io/oauth/token\n  description: 'Sign-in for AI assistants on the MCP server https://balirent.io/mcp: authorization code with PKCE (S256), public clients, dynamic registration or client ID metadata documents. Metadata: https://balirent.io/.well-known/oauth-authorization-server. The read-only endpoints below need no token.'\nscopes:\n- scope: bookings:read\n  description: See the status of a booking by its code\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/balirent-io-openapi.yml\n  - https://balirent.io/en/mcp\n  mcp_tools:\n  - get_booking\n- scope: bookings:write\n  description: 'Book a vehicle with the name and phone you give, and cancel bookings. The assistant cannot pay: any prepayment\
  \ you make yourself on the booking page'\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/balirent-io-openapi.yml\n  - https://balirent.io/en/mcp\n  mcp_tools:\n  - create_booking\n  - cancel_booking\n- scope: offers:read\n  description: Search scooters and cars, see rental shops' offers and prices for your dates\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/balirent-io-openapi.yml\n  - https://balirent.io/en/mcp\n  mcp_tools:\n  - list_areas\n  - list_models\n  - search_offers\n  - get_variant\ndocs: https://balirent.io/en/mcp\nnote: 'Docs: \"Searching is always allowed; booking can be left off.\" The scopes govern the MCP server; the REST API needs no token.'\n"
source_yaml_url: https://artifacts.apis.io/balirent-io/scopes/balirent-io-scopes.yml
summary_line: 3 scopes · authorizationCode
tags:
- Company
- Travel
- Vehicle Rental
- Scooter Rental
- Car Rental
- Marketplace
- Bali
- Indonesia
- MCP
- Agents
token_bound: false
token_urls:
- https://balirent.io/oauth/token
---
