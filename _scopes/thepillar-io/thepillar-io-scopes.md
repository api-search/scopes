---
api_specs:
- filename: thepillar-io-leases-api-openapi.yml
  format: yaml
  label: The Pillar Leases API
  slug: thepillar-io-leases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepillar-io/openapi/thepillar-io-leases-api-openapi.yml
- filename: thepillar-io-prices-api-openapi.yml
  format: yaml
  label: The Pillar Prices API
  slug: thepillar-io-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepillar-io/openapi/thepillar-io-prices-api-openapi.yml
- filename: thepillar-io-windows-api-openapi.yml
  format: yaml
  label: The Pillar Windows API
  slug: thepillar-io-windows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepillar-io/openapi/thepillar-io-windows-api-openapi.yml
authorization_urls:
- https://thepillar.io/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: The Pillar Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'The Pillar publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the The Pillar API on a user''s behalf.


  Tokens are issued from https://thepillar.io/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: The Pillar
provider_slug: thepillar-io
schemes:
- description: Agent sign-in (OAuth 2.1 with PKCE). The person signs in with an email code, saves a card and sets a monthly limit.
  flows:
  - authorizationUrl: https://thepillar.io/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://thepillar.io/oauth/token
  name: oauth2
  source: openapi/thepillar-io-openapi.json
scope_count: 1
scope_names:
- lease
scopes:
- description: Lease windows on the account's saved card, up to its monthly limit
  flows:
  - authorizationCode
  scope: lease
slug: thepillar-io-scopes
source_filename: thepillar-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/thepillar-io-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/thepillar-io-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://thepillar.io/oauth/authorize\n    tokenUrl: https://thepillar.io/oauth/token\n  description: Agent sign-in (OAuth 2.1 with PKCE). The person signs in with an email code,\n    saves a card and sets a monthly limit.\nscopes:\n- scope: lease\n  description: Lease windows on the account's saved card, up to its monthly limit\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/thepillar-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/thepillar-io/scopes/thepillar-io-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Gaming
- Advertising
- Marketplace
- 3D
- Browser
token_bound: false
token_urls:
- https://thepillar.io/oauth/token
---
