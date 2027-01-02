---
api_specs:
- filename: serpwiz-com-account-api-openapi.yml
  format: yaml
  label: SerpWiz Account API
  slug: serpwiz-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-account-api-openapi.yml
- filename: serpwiz-com-batches-api-openapi.yml
  format: yaml
  label: SerpWiz Batches API
  slug: serpwiz-com-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-batches-api-openapi.yml
- filename: serpwiz-com-google-api-openapi.yml
  format: yaml
  label: SerpWiz Google API
  slug: serpwiz-com-google-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-google-api-openapi.yml
- filename: serpwiz-com-rank-tracker-api-openapi.yml
  format: yaml
  label: SerpWiz Rank Tracker API
  slug: serpwiz-com-rank-tracker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-rank-tracker-api-openapi.yml
- filename: serpwiz-com-google-maps-api-openapi.yml
  format: yaml
  label: SerpWiz Google Maps API
  slug: serpwiz-com-google-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-google-maps-api-openapi.yml
- filename: serpwiz-com-google-search-api-openapi.yml
  format: yaml
  label: SerpWiz Google Search API
  slug: serpwiz-com-google-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-google-search-api-openapi.yml
- filename: serpwiz-com-payments-api-openapi.yml
  format: yaml
  label: SerpWiz Payments API
  slug: serpwiz-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-payments-api-openapi.yml
- filename: serpwiz-com-rank-api-openapi.yml
  format: yaml
  label: SerpWiz Rank API
  slug: serpwiz-com-rank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-rank-api-openapi.yml
authorization_urls:
- https://serpwiz.com/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: SerpWiz Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'SerpWiz publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the SerpWiz API on a user''s behalf.


  Tokens are issued from https://serpwiz.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: SerpWiz
provider_slug: serpwiz-com
schemes:
- description: 'OAuth 2.1 authorization code with PKCE (S256); clients can register themselves at https://serpwiz.com/oauth/register (RFC 7591). Metadata: https://serpwiz.com/.well-known/oauth-authorization-server'
  flows:
  - authorizationUrl: https://serpwiz.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://serpwiz.com/oauth/token
  name: OAuth2
  source: openapi/serpwiz-com-openapi.json
scope_count: 1
scope_names:
- api
scopes:
- description: Run Google Search and Maps queries (billed to the account), manage batches and read the account balance and usage.
  flows:
  - authorizationCode
  scope: api
slug: serpwiz-com-scopes
source_filename: serpwiz-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: derived\nsource: openapi/serpwiz-com-openapi.json\nschemes:\n- name: OAuth2\n  source: openapi/serpwiz-com-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://serpwiz.com/oauth/authorize\n    tokenUrl: https://serpwiz.com/oauth/token\n  description: 'OAuth 2.1 authorization code with PKCE (S256); clients can register themselves\n    at https://serpwiz.com/oauth/register (RFC 7591). Metadata: https://serpwiz.com/.well-known/oauth-authorization-server'\nscopes:\n- scope: api\n  description: Run Google Search and Maps queries (billed to the account), manage batches and\n    read the account balance and usage.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/serpwiz-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/serpwiz-com/scopes/serpwiz-com-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Search
- Google
- Real-Time
- SERP
- Search API
- Maps API
- Real‑time Data
- Developer Tools
- AI Agents
- Pricing
token_bound: false
token_urls:
- https://serpwiz.com/oauth/token
---
