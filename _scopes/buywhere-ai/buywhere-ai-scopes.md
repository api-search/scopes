---
api_specs:
- filename: buywhere-ai-auth-api-openapi.yml
  format: yaml
  label: BuyWhere Auth API
  slug: buywhere-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buywhere-ai/openapi/buywhere-ai-auth-api-openapi.yml
- filename: buywhere-ai-categories-api-openapi.yml
  format: yaml
  label: BuyWhere Categories API
  slug: buywhere-ai-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buywhere-ai/openapi/buywhere-ai-categories-api-openapi.yml
- filename: buywhere-ai-featured-api-openapi.yml
  format: yaml
  label: BuyWhere Featured API
  slug: buywhere-ai-featured-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buywhere-ai/openapi/buywhere-ai-featured-api-openapi.yml
- filename: buywhere-ai-products-api-openapi.yml
  format: yaml
  label: BuyWhere Products API
  slug: buywhere-ai-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buywhere-ai/openapi/buywhere-ai-products-api-openapi.yml
- filename: buywhere-ai-usage-api-openapi.yml
  format: yaml
  label: BuyWhere Usage API
  slug: buywhere-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buywhere-ai/openapi/buywhere-ai-usage-api-openapi.yml
authorization_urls: []
description: ''
docs: https://buywhere.ai/docs/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: BuyWhere Scopes
name_suffix: OAuth Scopes
note: Scopes listed in scopes_supported of both the authorization-server and protected-resource metadata (HTTP 200); the OpenAPI declares only bearer auth.
oauth_evidence: true
overview: 'BuyWhere publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the BuyWhere API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: BuyWhere
provider_slug: buywhere-ai
schemes: []
scope_count: 2
scope_names:
- catalog.read
- offers.read
scopes:
- description: Read access to the product catalog (granted to client_credentials tokens per docs example).
  flows: []
  scope: catalog.read
- description: Read access to merchant offers / prices.
  flows: []
  scope: offers.read
slug: buywhere-ai-scopes
source_filename: buywhere-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://api.buywhere.ai/.well-known/oauth-authorization-server\ndocs: https://buywhere.ai/docs/authentication\nscopes:\n- name: catalog.read\n  description: Read access to the product catalog (granted to client_credentials tokens per docs example).\n- name: offers.read\n  description: Read access to merchant offers / prices.\nnote: Scopes listed in scopes_supported of both the authorization-server and protected-resource metadata (HTTP 200); the OpenAPI declares only bearer auth.\n"
source_yaml_url: https://artifacts.apis.io/buywhere-ai/scopes/buywhere-ai-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Product Catalog
- E-Commerce
- Price Comparison
- Shopping Agents
- MCP
- Singapore
- Retail
token_bound: false
token_urls: []
---
