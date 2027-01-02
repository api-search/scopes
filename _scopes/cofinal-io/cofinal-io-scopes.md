---
api_specs:
- filename: cofinal-io-pricing-api-openapi.yml
  format: yaml
  label: Cofinal Pricing API
  slug: cofinal-io-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cofinal-io/openapi/cofinal-io-pricing-api-openapi.yml
authorization_urls: []
description: ''
docs: https://cofinal.io/auth.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Cofinal Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Cofinal publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Cofinal API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Cofinal
provider_slug: cofinal-io
schemes: []
scope_count: 2
scope_names:
- read
- write
scopes:
- description: '`read` covers every tool that reads.'
  flows: []
  scope: read
- description: Tools that change the account need `write`, which brings `read` with it. Your user can turn `write` off when they approve you.
  flows: []
  scope: write
slug: cofinal-io-scopes
source_filename: cofinal-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://cofinal.io/auth.md\n- https://account.cofinal.io/.well-known/oauth-protected-resource/mcp\ndocs: https://cofinal.io/auth.md\nscopes:\n- name: read\n  description: '`read` covers every tool that reads.'\n  api: Cofinal MCP server\n- name: write\n  description: Tools that change the account need `write`, which brings `read` with it. Your user can turn `write` off when they approve you.\n  api: Cofinal MCP server\n"
source_yaml_url: https://artifacts.apis.io/cofinal-io/scopes/cofinal-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Fulfillment
- Warehousing
- Logistics
- E-Commerce
- Shopify
- Shipping
- MCP
- Denmark
token_bound: false
token_urls: []
---
