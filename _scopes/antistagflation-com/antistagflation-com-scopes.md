---
authorization_urls: []
description: ''
docs: https://shop.antistagflation.com/llms-full.txt
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: AntiStagFlation Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'AntiStagFlation publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the AntiStagFlation API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AntiStagFlation
provider_slug: antistagflation-com
schemes: []
scope_count: 3
scope_names:
- shop
- products
- shelf
scopes:
- description: Required for all shopping tools (carts, checkout, orders). The only scope advertised in OAuth metadata (scopes_supported).
  flows: []
  scope: shop
- description: Data-lookup tool scope (search_products / lookup_sku), API key only.
  flows: []
  scope: products
- description: Adds shelf location to lookup_sku results, API key only.
  flows: []
  scope: shelf
slug: antistagflation-com-scopes
source_filename: antistagflation-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://shop.antistagflation.com/llms-full.txt\ndocs: https://shop.antistagflation.com/llms-full.txt\nscopes:\n- name: shop\n  description: Required for all shopping tools (carts, checkout, orders). The only scope advertised in OAuth metadata (scopes_supported).\n  source: https://account.antistagflation.com/.well-known/oauth-authorization-server\n- name: products\n  description: Data-lookup tool scope (search_products / lookup_sku), API key only.\n- name: shelf\n  description: Adds shelf location to lookup_sku results, API key only.\n"
source_yaml_url: https://artifacts.apis.io/antistagflation-com/scopes/antistagflation-com-scopes.yml
summary_line: 3 scopes
tags:
- Company
- E-Commerce
- Groceries
- Retail
- MCP
- AI Agents
- Agentic Commerce
- Shopping
token_bound: false
token_urls: []
---
