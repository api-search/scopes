---
api_specs:
- filename: quackr-io-account-api-openapi.yml
  format: yaml
  label: Quackr Account API
  slug: quackr-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-account-api-openapi.yml
- filename: quackr-io-inventory-api-openapi.yml
  format: yaml
  label: Quackr Inventory API
  slug: quackr-io-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-inventory-api-openapi.yml
- filename: quackr-io-per-service-numbers-api-openapi.yml
  format: yaml
  label: Quackr Per-Service Numbers API
  slug: quackr-io-per-service-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-per-service-numbers-api-openapi.yml
- filename: quackr-io-phone-numbers-unlimited-api-openapi.yml
  format: yaml
  label: Quackr Phone Numbers (Unlimited) API
  slug: quackr-io-phone-numbers-unlimited-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-phone-numbers-unlimited-api-openapi.yml
- filename: quackr-io-proxy-sub-users-api-openapi.yml
  format: yaml
  label: Quackr Proxy Sub-users API
  slug: quackr-io-proxy-sub-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-proxy-sub-users-api-openapi.yml
- filename: quackr-io-residential-proxies-api-openapi.yml
  format: yaml
  label: Quackr Residential Proxies API
  slug: quackr-io-residential-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-residential-proxies-api-openapi.yml
- filename: quackr-io-share-links-api-openapi.yml
  format: yaml
  label: Quackr Share Links API
  slug: quackr-io-share-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-share-links-api-openapi.yml
- filename: quackr-io-virtual-cards-api-openapi.yml
  format: yaml
  label: Quackr Virtual Cards API
  slug: quackr-io-virtual-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-virtual-cards-api-openapi.yml
- filename: quackr-io-webhooks-api-openapi.yml
  format: yaml
  label: Quackr Webhooks API
  slug: quackr-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://quackr.io/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Quackr Scopes
name_suffix: OAuth Scopes
note: The metadata publishes scope names without descriptions.
oauth_evidence: true
overview: 'Quackr publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Quackr API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Quackr
provider_slug: quackr-io
schemes: []
scope_count: 2
scope_names:
- numbers:read
- numbers:purchase
scopes:
- description: ''
  flows: []
  scope: numbers:read
- description: ''
  flows: []
  scope: numbers:purchase
slug: quackr-io-scopes
source_filename: quackr-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mcp.quackr.io/.well-known/oauth-authorization-server\ndocs: https://quackr.io/mcp\napplies_to: MCP server only; the REST API uses the x-api-key header\nscopes:\n- scope: numbers:read\n  surface: mcp\n- scope: numbers:purchase\n  surface: mcp\nnote: The metadata publishes scope names without descriptions.\n"
source_yaml_url: https://artifacts.apis.io/quackr-io/scopes/quackr-io-scopes.yml
summary_line: 2 scopes
tags:
- Communications
- Privacy
- Virtual Numbers
- Telephony
- SMS
- Virtual Cards
- Proxies
token_bound: false
token_urls: []
---
