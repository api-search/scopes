---
api_specs:
- filename: bluenoc-io-content-api-openapi.yml
  format: yaml
  label: BlueNOC Content API
  slug: bluenoc-io-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluenoc-io/openapi/bluenoc-io-content-api-openapi.yml
- filename: bluenoc-io-discovery-api-openapi.yml
  format: yaml
  label: BlueNOC Discovery API
  slug: bluenoc-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluenoc-io/openapi/bluenoc-io-discovery-api-openapi.yml
- filename: bluenoc-io-pricing-api-openapi.yml
  format: yaml
  label: BlueNOC Pricing API
  slug: bluenoc-io-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluenoc-io/openapi/bluenoc-io-pricing-api-openapi.yml
- filename: bluenoc-io-product-api-openapi.yml
  format: yaml
  label: BlueNOC Product API
  slug: bluenoc-io-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluenoc-io/openapi/bluenoc-io-product-api-openapi.yml
authorization_urls: []
description: ''
docs: https://bluenoc.io/auth.md
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: searched
name: BlueNOC Scopes
name_suffix: OAuth Scopes
note: Asking for no scope grants both scopes. An anonymous agent identity already holds every scope (pre_claim_scopes lists both).
oauth_evidence: true
overview: 'BlueNOC publishes 2 OAuth 2.0 scopes via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the BlueNOC API on a user''s behalf.


  Tokens are issued from https://bluenoc.io/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: BlueNOC
provider_slug: bluenoc-io
schemes:
- description: Optional. Tokens are valid only on this public, read-only API and the MCP server.
  flows:
  - flow: clientCredentials
    tokenUrl: https://bluenoc.io/oauth/token
  name: oauth2
  source: openapi/bluenoc-io-openapi.yml
scope_count: 2
scope_names:
- pricing:quote
- public:read
scopes:
- description: Price configurations.
  flows:
  - clientCredentials
  scope: pricing:quote
- description: Read the public product, pricing model, articles and company facts.
  flows:
  - clientCredentials
  scope: public:read
slug: bluenoc-io-scopes
source_filename: bluenoc-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://bluenoc.io/auth.md\nschemes:\n- name: oauth2\n  source: openapi/bluenoc-io-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://bluenoc.io/oauth/token\n  description: Optional. Tokens are valid only on this public, read-only API and the MCP server.\nscopes:\n- scope: pricing:quote\n  description: Price configurations.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/bluenoc-io-openapi.yml\n- scope: public:read\n  description: Read the public product, pricing model, articles and company facts.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/bluenoc-io-openapi.yml\ndocs: https://bluenoc.io/auth.md\nnote: Asking for no scope grants both scopes. An anonymous agent identity already holds every scope (pre_claim_scopes lists both).\n"
source_yaml_url: https://artifacts.apis.io/bluenoc-io/scopes/bluenoc-io-scopes.yml
summary_line: 2 scopes · clientCredentials
tags:
- Company
- Firewall
- Security Monitoring
- Network Security
- MSP
- Fortinet
- Check Point
- MCP
- Pricing
token_bound: false
token_urls:
- https://bluenoc.io/oauth/token
---
