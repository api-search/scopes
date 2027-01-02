---
api_specs:
- filename: eno-vn-ads-api-openapi.yml
  format: yaml
  label: eno.vn Ads API
  slug: eno-vn-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-ads-api-openapi.yml
- filename: eno-vn-analytics-api-openapi.yml
  format: yaml
  label: eno.vn Analytics API
  slug: eno-vn-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-analytics-api-openapi.yml
- filename: eno-vn-listings-api-openapi.yml
  format: yaml
  label: eno.vn Listings API
  slug: eno-vn-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-listings-api-openapi.yml
- filename: eno-vn-media-api-openapi.yml
  format: yaml
  label: eno.vn Media API
  slug: eno-vn-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-media-api-openapi.yml
- filename: eno-vn-oauth-api-openapi.yml
  format: yaml
  label: eno.vn OAuth API
  slug: eno-vn-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-oauth-api-openapi.yml
- filename: eno-vn-sandbox-api-openapi.yml
  format: yaml
  label: eno.vn Sandbox API
  slug: eno-vn-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-sandbox-api-openapi.yml
- filename: eno-vn-shop-api-openapi.yml
  format: yaml
  label: eno.vn Shop API
  slug: eno-vn-shop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-shop-api-openapi.yml
- filename: eno-vn-status-api-openapi.yml
  format: yaml
  label: eno.vn Status API
  slug: eno-vn-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-status-api-openapi.yml
- filename: eno-vn-webhooks-api-openapi.yml
  format: yaml
  label: eno.vn Webhooks API
  slug: eno-vn-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: eno.vn Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'eno.vn publishes 5 OAuth 2.0 scopes via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the eno.vn API on a user''s behalf.


  Tokens are issued from https://eno.vn/api/v1/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: eno.vn
provider_slug: eno-vn
schemes:
- description: 'OAuth 2.0 client-credentials grant (RFC 6749 §4.4). `client_id` is the key prefix (the visible first 16 characters), `client_secret` is the full `eno_live_…` key. Credentials may be sent as HTTP Basic or as `client_id`/`client_secret` in the request body; `client_id` is optional in both forms and is verified against the key prefix when present. The token is a bearer JWT valid for 3600 seconds and is accepted anywhere the raw key is. Tokens are stateless: revoking the underlying key takes effect within the token lifetime. There is no authorization endpoint, no refresh token, no PKCE and no `jwks_uri` — the tokens are signed symmetrically and are opaque to clients by contract. Do not parse one; treat it as a string.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://eno.vn/api/v1/oauth/token
  name: oauth2
  source: openapi/eno-vn-openapi.json
scope_count: 5
scope_names:
- ads:write
- analytics:read
- listings:read
- listings:write
- media:write
scopes:
- description: Submit an ad creative for review and buy its run in the feed (x402). Never granted by default.
  flows:
  - clientCredentials
  scope: ads:write
- description: Read shop-level and per-listing view/lead analytics.
  flows:
  - clientCredentials
  scope: analytics:read
- description: Read your own listings, your storefront profile, and your webhook registrations.
  flows:
  - clientCredentials
  scope: listings:read
- description: Create, edit, delete, bulk-import and sync listings; set availability; edit the storefront profile; register and remove webhooks.
  flows:
  - clientCredentials
  scope: listings:write
- description: Upload images and receive a first-party URL to use in a listing.
  flows:
  - clientCredentials
  scope: media:write
slug: eno-vn-scopes
source_filename: eno-vn-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: derived\nsource: openapi/eno-vn-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/eno-vn-openapi.json\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://eno.vn/api/v1/oauth/token\n  description: 'OAuth 2.0 client-credentials grant (RFC 6749 §4.4). `client_id` is the key prefix\n    (the visible first 16 characters), `client_secret` is the full `eno_live_…` key. Credentials\n    may be sent as HTTP Basic or as `client_id`/`client_secret` in the request body; `client_id`\n    is optional in both forms and is verified against the key prefix when present. The token\n    is a bearer JWT valid for 3600 seconds and is accepted anywhere the raw key is. Tokens are\n    stateless: revoking the underlying key takes effect within the token lifetime. There is\n    no authorization endpoint, no refresh token, no PKCE and no `jwks_uri` — the tokens are\n    signed symmetrically and are opaque to clients by contract. Do not parse one; treat\
  \ it as\n    a string.'\nscopes:\n- scope: ads:write\n  description: Submit an ad creative for review and buy its run in the feed (x402). Never granted\n    by default.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/eno-vn-openapi.json\n- scope: analytics:read\n  description: Read shop-level and per-listing view/lead analytics.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/eno-vn-openapi.json\n- scope: listings:read\n  description: Read your own listings, your storefront profile, and your webhook registrations.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/eno-vn-openapi.json\n- scope: listings:write\n  description: Create, edit, delete, bulk-import and sync listings; set availability; edit the\n    storefront profile; register and remove webhooks.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/eno-vn-openapi.json\n- scope: media:write\n  description: Upload images and receive a first-party URL to use in a listing.\n  flows:\n  - clientCredentials\n\
  \  sources:\n  - openapi/eno-vn-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/eno-vn/scopes/eno-vn-scopes.yml
summary_line: 5 scopes · clientCredentials
tags:
- Company
- Marketplace
- Classifieds
- Vietnam
- Expat
token_bound: false
token_urls:
- https://eno.vn/api/v1/oauth/token
---
