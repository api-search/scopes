---
api_specs:
- filename: 7be-io-oauth-api-openapi.yml
  format: yaml
  label: 7BE OAuth API
  slug: 7be-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/7be-io/openapi/7be-io-oauth-api-openapi.yml
- filename: 7be-io-sellers-api-openapi.yml
  format: yaml
  label: 7BE Sellers API
  slug: 7be-io-sellers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/7be-io/openapi/7be-io-sellers-api-openapi.yml
- filename: 7be-io-shipstation-api-openapi.yml
  format: yaml
  label: 7BE Shipstation API
  slug: 7be-io-shipstation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/7be-io/openapi/7be-io-shipstation-api-openapi.yml
authorization_urls:
- https://get0cean.com/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: 7BE Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: '7BE publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the 7BE API on a user''s behalf.


  Tokens are issued from https://get0cean.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: 7BE
provider_slug: 7be-io
schemes:
- flows:
  - authorizationUrl: https://get0cean.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://get0cean.com/oauth/token
  name: oauth
  source: openapi/7be-io-0cean-seller-channel-api-openapi.yml
scope_count: 1
scope_names:
- door
scopes:
- description: Put, change and remove the seller's products; read and fulfil their orders; name webhooks.
  flows:
  - authorizationCode
  scope: door
slug: 7be-io-scopes
source_filename: 7be-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/7be-io-0cean-seller-channel-api-openapi.yml\nschemes:\n- name: oauth\n  source: openapi/7be-io-0cean-seller-channel-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://get0cean.com/oauth/authorize\n    tokenUrl: https://get0cean.com/oauth/token\nscopes:\n- scope: door\n  description: Put, change and remove the seller's products; read and fulfil their orders; name\n    webhooks.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/7be-io-0cean-seller-channel-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/7be-io/scopes/7be-io-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Company
- Commerce
- Shopping
- E-Commerce
- AI Agents
- MCP
- Marketplace
- Sellers
- Webhook
token_bound: false
token_urls:
- https://get0cean.com/oauth/token
---
