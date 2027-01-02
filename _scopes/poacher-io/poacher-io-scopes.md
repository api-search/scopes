---
api_specs:
- filename: poacher-io-channels-api-openapi.yml
  format: yaml
  label: Poacher Channels API
  slug: poacher-io-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poacher-io/openapi/poacher-io-channels-api-openapi.yml
- filename: poacher-io-discover-api-openapi.yml
  format: yaml
  label: Poacher Discover API
  slug: poacher-io-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poacher-io/openapi/poacher-io-discover-api-openapi.yml
- filename: poacher-io-edit-alerts-api-openapi.yml
  format: yaml
  label: Poacher Edit alerts API
  slug: poacher-io-edit-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poacher-io/openapi/poacher-io-edit-alerts-api-openapi.yml
- filename: poacher-io-monitoring-api-openapi.yml
  format: yaml
  label: Poacher Monitoring API
  slug: poacher-io-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poacher-io/openapi/poacher-io-monitoring-api-openapi.yml
- filename: poacher-io-one-off-checks-api-openapi.yml
  format: yaml
  label: Poacher One-off checks API
  slug: poacher-io-one-off-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poacher-io/openapi/poacher-io-one-off-checks-api-openapi.yml
- filename: poacher-io-previews-api-openapi.yml
  format: yaml
  label: Poacher Previews API
  slug: poacher-io-previews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poacher-io/openapi/poacher-io-previews-api-openapi.yml
- filename: poacher-io-read-your-account-api-openapi.yml
  format: yaml
  label: Poacher Read your account API
  slug: poacher-io-read-your-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poacher-io/openapi/poacher-io-read-your-account-api-openapi.yml
- filename: poacher-io-sharing-api-openapi.yml
  format: yaml
  label: Poacher Sharing API
  slug: poacher-io-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poacher-io/openapi/poacher-io-sharing-api-openapi.yml
authorization_urls:
- https://app.poacher.io/oauth/authorize
description: ''
docs: https://app.poacher.io/developers/authorization
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Poacher Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Poacher publishes 7 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Poacher API on a user''s behalf.


  Tokens are issued from https://app.poacher.io/api/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Poacher
provider_slug: poacher-io
schemes:
- description: OAuth 2.1 with PKCE (S256). Public clients only; register dynamically or use a client ID metadata document. The access token is a scoped Poacher key.
  flows:
  - authorizationUrl: https://app.poacher.io/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://app.poacher.io/api/oauth/token
  name: oauth2
  source: openapi/poacher-io-openapi.yml
scope_count: 7
scope_names:
- account:read
- alerts:read
- alerts:write
- channels:manage
- monitoring:manage
- results:read
- work:execute
scopes:
- description: Read balances and billing settings, statements and receipts. Read-only.
  flows:
  - authorizationCode
  scope: account:read
- description: Read alerts, their saved settings and source repairs waiting for review.
  flows:
  - authorizationCode
  scope: alerts:read
- description: Rename and pause alerts, share them, rate results and mark them seen.
  flows:
  - authorizationCode
  scope: alerts:write
- description: Add, confirm, pause and remove channels; choose defaults, where an alert (or one shared with you) sends results and how often.
  flows:
  - authorizationCode
  scope: channels:manage
- description: Create alerts from previews, resume paused alerts, approve or decline source repairs, and approve monitoring with an end date and ceilings.
  flows:
  - authorizationCode
  scope: monitoring:manage
- description: Read matching results.
  flows:
  - authorizationCode
  scope: results:read
- description: Quote and run approved previews and paid one-off checks.
  flows:
  - authorizationCode
  scope: work:execute
slug: poacher-io-scopes
source_filename: poacher-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://app.poacher.io/developers/authorization.md\nschemes:\n- name: oauth2\n  source: openapi/poacher-io-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.poacher.io/oauth/authorize\n    tokenUrl: https://app.poacher.io/api/oauth/token\n  description: OAuth 2.1 with PKCE (S256). Public clients only; register dynamically or use a client ID metadata document. The access token is a scoped Poacher key.\nscopes:\n- scope: account:read\n  description: Read balances and billing settings, statements and receipts. Read-only.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/poacher-io-openapi.yml\n- scope: alerts:read\n  description: Read alerts, their saved settings and source repairs waiting for review.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/poacher-io-openapi.yml\n- scope: alerts:write\n  description: Rename and pause alerts, share them, rate results and mark them seen.\n\
  \  flows:\n  - authorizationCode\n  sources:\n  - openapi/poacher-io-openapi.yml\n- scope: channels:manage\n  description: Add, confirm, pause and remove channels; choose defaults, where an alert (or one shared with you) sends results and how often.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/poacher-io-openapi.yml\n- scope: monitoring:manage\n  description: Create alerts from previews, resume paused alerts, approve or decline source repairs, and approve monitoring with an end date and ceilings.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/poacher-io-openapi.yml\n- scope: results:read\n  description: Read matching results.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/poacher-io-openapi.yml\n- scope: work:execute\n  description: Quote and run approved previews and paid one-off checks.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/poacher-io-openapi.yml\ndocs: https://app.poacher.io/developers/authorization\n"
source_yaml_url: https://artifacts.apis.io/poacher-io/scopes/poacher-io-scopes.yml
summary_line: 7 scopes · authorizationCode
tags:
- Company
- Alerts
- Monitoring
- Notification
- Listings
- Marketplace
- MCP
- Web Scraping
token_bound: false
token_urls:
- https://app.poacher.io/api/oauth/token
---
