---
api_specs:
- filename: listings-api-analytics-api-openapi.yml
  format: yaml
  label: Listings API Analytics API
  slug: listings-api-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listings-api/openapi/listings-api-analytics-api-openapi.yml
- filename: listings-api-connected-accounts-api-openapi.yml
  format: yaml
  label: Listings API Connected Accounts API
  slug: listings-api-connected-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listings-api/openapi/listings-api-connected-accounts-api-openapi.yml
- filename: listings-api-listings-api-openapi.yml
  format: yaml
  label: Listings API Listings API
  slug: listings-api-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listings-api/openapi/listings-api-listings-api-openapi.yml
- filename: listings-api-locations-api-openapi.yml
  format: yaml
  label: Listings API Locations API
  slug: listings-api-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listings-api/openapi/listings-api-locations-api-openapi.yml
- filename: listings-api-posts-api-openapi.yml
  format: yaml
  label: Listings API Posts API
  slug: listings-api-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listings-api/openapi/listings-api-posts-api-openapi.yml
- filename: listings-api-reviews-api-openapi.yml
  format: yaml
  label: Listings API Reviews API
  slug: listings-api-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listings-api/openapi/listings-api-reviews-api-openapi.yml
- filename: listings-api-supporting-apis-api-openapi.yml
  format: yaml
  label: Listings API Supporting APIs API
  slug: listings-api-supporting-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listings-api/openapi/listings-api-supporting-apis-api-openapi.yml
- filename: listings-api-day-pass-api-openapi.yml
  format: yaml
  label: Listings API Day pass API
  slug: listings-api-day-pass-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listings-api/openapi/listings-api-day-pass-api-openapi.yml
- filename: listings-api-social-api-openapi.yml
  format: yaml
  label: Listings API Social API
  slug: listings-api-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listings-api/openapi/listings-api-social-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.listingsapi.com/docs/authentication
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Listings API Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Listings API publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Listings API API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Listings API
provider_slug: listings-api
schemes: []
scope_count: 2
scope_names:
- read
- write
scopes:
- description: 'Read access - every lookup and report: locations, listings and citations, reviews, posts, analytics. Mirrors the "Read" access level on API keys.'
  flows: []
  scope: read
- description: Write access - create/update locations, reply to reviews, publish posts, connect accounts. Mirrors the "Write" access level on API keys.
  flows: []
  scope: write
slug: listings-api-scopes
source_filename: listings-api-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-09-03'\nmethod: probed\nsource: https://listingsapi.com/.well-known/oauth-authorization-server, https://listingsapi.com/.well-known/oauth-protected-resource, https://docs.listingsapi.com/docs/authentication, https://github.com/listings-api/listingsapi-mcp (README)\ndocs: https://docs.listingsapi.com/docs/authentication\noauth:\n  applies_to: MCP server (https://listingsapi.com/mcp) only; the REST API authenticates with static API keys.\n  issuer: https://listingsapi.com\n  authorization_endpoint: https://listingsapi.com/oauth/authorize\n  token_endpoint: https://listingsapi.com/oauth/token\n  registration_endpoint: https://listingsapi.com/oauth/register\n  revocation_endpoint: https://listingsapi.com/oauth/revoke\n  grant_types: [authorization_code, refresh_token]\n  pkce: S256\n  token_endpoint_auth: none\nscopes:\n  - name: read\n    description: >-\n      Read access - every lookup and report: locations, listings and citations, reviews,\n      posts, analytics.\
  \ Mirrors the \"Read\" access level on API keys.\n  - name: write\n    description: >-\n      Write access - create/update locations, reply to reviews, publish posts, connect\n      accounts. Mirrors the \"Write\" access level on API keys.\nnotes: >-\n  scopes_supported [read, write] comes from the provider's own RFC 8414 discovery document.\n  API keys carry the same two access levels (Read or Write), chosen at key creation in the\n  dashboard; OAuth consent on the MCP server materialises as an API key named after the client.\n  A key with Read access covers every lookup; writes need Write access (403 on a write means a\n  Read-only key).\n"
source_yaml_url: https://artifacts.apis.io/listings-api/scopes/listings-api-scopes.yml
summary_line: 2 scopes
tags:
- Business Listings
- Local SEO
- Location
- Reviews
- Google Business Profile
- Analytics
- Citation Management
- Local Marketing
- Social publishing
- MCP
- Agent-Native
token_bound: false
token_urls: []
---
