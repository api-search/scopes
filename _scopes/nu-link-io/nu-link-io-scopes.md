---
api_specs:
- filename: nu-link-io-advertisers-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network Advertisers API
  slug: nu-link-io-advertisers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-advertisers-api-openapi.yml
- filename: nu-link-io-brands-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network Brands API
  slug: nu-link-io-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-brands-api-openapi.yml
- filename: nu-link-io-catalog-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network Catalog API
  slug: nu-link-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-catalog-api-openapi.yml
- filename: nu-link-io-channels-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network Channels API
  slug: nu-link-io-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-channels-api-openapi.yml
- filename: nu-link-io-direct-brands-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network Direct Brands API
  slug: nu-link-io-direct-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-direct-brands-api-openapi.yml
- filename: nu-link-io-links-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network Links API
  slug: nu-link-io-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-links-api-openapi.yml
- filename: nu-link-io-oauth-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network OAuth API
  slug: nu-link-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-oauth-api-openapi.yml
- filename: nu-link-io-registrations-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network Registrations API
  slug: nu-link-io-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-registrations-api-openapi.yml
- filename: nu-link-io-transactions-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network Transactions API
  slug: nu-link-io-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-transactions-api-openapi.yml
- filename: nu-link-io-well-known-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network .well Known API
  slug: nu-link-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-well-known-api-openapi.yml
authorization_urls: []
description: ''
docs: https://nu-link.io/developers/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Nulink Affiliate Network Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares bearer schemes only (no oauth2 securityScheme), but the docs document OAuth 2.1 Authorization Code + PKCE (S256) with RFC 7591 Dynamic Client Registration, and operation descriptions name the scopes. Account API tokens (nlt_) carry all four publisher scopes; OAuth tokens (nlo_) carry user-consented scopes; brand tokens (nlb_) carry brand scopes.
oauth_evidence: true
overview: 'Nulink Affiliate Network publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Nulink Affiliate Network API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Nulink Affiliate Network
provider_slug: nu-link-io
schemes: []
scope_count: 7
scope_names:
- read:advertisers
- read:channels
- write:links
- read:transactions
- brand:partnerships
- brand:conversions
- brand:promo_codes
scopes:
- description: List permitted advertisers (GET /api/v1/advertisers).
  flows: []
  scope: read:advertisers
- description: List the account's promotional channels (GET /api/v1/channels).
  flows: []
  scope: read:channels
- description: Create affiliate tracking links (POST /api/v1/links).
  flows: []
  scope: write:links
- description: Query attributed transactions and USD commissions (GET /api/v1/transactions).
  flows: []
  scope: read:transactions
- description: Brand partnership review (named in the OpenAPI operation summaries).
  flows: []
  scope: brand:partnerships
- description: Approve, modify, or reverse a conversion.
  flows: []
  scope: brand:conversions
- description: Create brand promo codes.
  flows: []
  scope: brand:promo_codes
slug: nu-link-io-scopes
source_filename: nu-link-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://nu-link.io/llms-full.txt\ndocs: https://nu-link.io/developers/\nnote: The OpenAPI declares bearer schemes only (no oauth2 securityScheme), but the docs document OAuth 2.1 Authorization Code + PKCE (S256) with RFC 7591 Dynamic Client Registration, and operation descriptions name the scopes. Account API tokens (nlt_) carry all four publisher scopes; OAuth tokens (nlo_) carry user-consented scopes; brand tokens (nlb_) carry brand scopes.\nscopes:\n- name: read:advertisers\n  description: List permitted advertisers (GET /api/v1/advertisers).\n  token_types: [nlt_, nlo_]\n  operations: [listAdvertisers]\n- name: read:channels\n  description: List the account's promotional channels (GET /api/v1/channels).\n  token_types: [nlt_, nlo_]\n  operations: [listChannels]\n- name: write:links\n  description: Create affiliate tracking links (POST /api/v1/links).\n  token_types: [nlt_, nlo_]\n  operations: [createLink]\n- name: read:transactions\n\
  \  description: Query attributed transactions and USD commissions (GET /api/v1/transactions).\n  token_types: [nlt_, nlo_]\n  operations: [listTransactions]\n- name: brand:partnerships\n  description: Brand partnership review (named in the OpenAPI operation summaries).\n  token_types: [nlb_]\n  source: openapi/nu-link-io-openapi.yml\n- name: brand:conversions\n  description: Approve, modify, or reverse a conversion.\n  token_types: [nlb_]\n  operations: [modifyBrandConversionPublic]\n  source: openapi/nu-link-io-openapi.yml\n- name: brand:promo_codes\n  description: Create brand promo codes.\n  token_types: [nlb_]\n  source: openapi/nu-link-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/nu-link-io/scopes/nu-link-io-scopes.yml
summary_line: 7 scopes
tags:
- Company
- Affiliate Marketing
- Advertising
- Publishers
- Link Tracking
- Commissions
- MCP
- Model Context Protocol
- AI Agents
- eCommerce
token_bound: false
token_urls: []
---
