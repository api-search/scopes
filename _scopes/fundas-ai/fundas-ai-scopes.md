---
api_specs:
- filename: fundas-ai-account-api-openapi.yml
  format: yaml
  label: Fundas Account API
  slug: fundas-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-account-api-openapi.yml
- filename: fundas-ai-alerts-api-openapi.yml
  format: yaml
  label: Fundas Alerts API
  slug: fundas-ai-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-alerts-api-openapi.yml
- filename: fundas-ai-answers-api-openapi.yml
  format: yaml
  label: Fundas Answers API
  slug: fundas-ai-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-answers-api-openapi.yml
- filename: fundas-ai-any-metric-api-openapi.yml
  format: yaml
  label: Fundas Any metric API
  slug: fundas-ai-any-metric-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-any-metric-api-openapi.yml
- filename: fundas-ai-delta-loads-api-openapi.yml
  format: yaml
  label: Fundas Delta loads API
  slug: fundas-ai-delta-loads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-delta-loads-api-openapi.yml
- filename: fundas-ai-freight-supply-chains-api-openapi.yml
  format: yaml
  label: Fundas Freight & supply chains API
  slug: fundas-ai-freight-supply-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-freight-supply-chains-api-openapi.yml
- filename: fundas-ai-housing-construction-api-openapi.yml
  format: yaml
  label: Fundas Housing & construction API
  slug: fundas-ai-housing-construction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-housing-construction-api-openapi.yml
- filename: fundas-ai-mcp-api-openapi.yml
  format: yaml
  label: Fundas MCP API
  slug: fundas-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-mcp-api-openapi.yml
- filename: fundas-ai-metadata-api-openapi.yml
  format: yaml
  label: Fundas Metadata API
  slug: fundas-ai-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-metadata-api-openapi.yml
- filename: fundas-ai-public-companies-api-openapi.yml
  format: yaml
  label: Fundas Public companies API
  slug: fundas-ai-public-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-public-companies-api-openapi.yml
- filename: fundas-ai-query-api-openapi.yml
  format: yaml
  label: Fundas Query API
  slug: fundas-ai-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-query-api-openapi.yml
- filename: fundas-ai-restaurants-food-api-openapi.yml
  format: yaml
  label: Fundas Restaurants & food API
  slug: fundas-ai-restaurants-food-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-restaurants-food-api-openapi.yml
- filename: fundas-ai-retail-e-commerce-api-openapi.yml
  format: yaml
  label: Fundas Retail & e-commerce API
  slug: fundas-ai-retail-e-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-retail-e-commerce-api-openapi.yml
- filename: fundas-ai-small-business-loans-api-openapi.yml
  format: yaml
  label: Fundas Small business loans API
  slug: fundas-ai-small-business-loans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-small-business-loans-api-openapi.yml
- filename: fundas-ai-travel-tourism-api-openapi.yml
  format: yaml
  label: Fundas Travel & tourism API
  slug: fundas-ai-travel-tourism-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-travel-tourism-api-openapi.yml
- filename: fundas-ai-world-economy-api-openapi.yml
  format: yaml
  label: Fundas World economy API
  slug: fundas-ai-world-economy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundas-ai/openapi/fundas-ai-world-economy-api-openapi.yml
authorization_urls: []
description: ''
docs: https://skyread.fundas.ai/connect
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Fundas Scopes
name_suffix: OAuth Scopes
note: Scope names are from the served metadata; descriptions paraphrase the connect pages and are not provider scope definitions.
oauth_evidence: true
overview: 'Fundas publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Fundas API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Fundas
provider_slug: fundas-ai
schemes: []
scope_count: 6
scope_names:
- horizoniq
- deepread:read
- deepread:campaigns
- deepread:flows
- deepread:storefront
- deepread:tasks
scopes:
- description: Skyread access; signing in gives an assistant read access to Skyread data and to your own alerts (create, list, delete).
  flows: []
  scope: horizoniq
- description: Read Deepread analysis of the store
  flows: []
  scope: deepread:read
- description: Klaviyo campaign drafts and sends (optional action)
  flows: []
  scope: deepread:campaigns
- description: Pause or switch Deepread Klaviyo flows (optional action)
  flows: []
  scope: deepread:flows
- description: Turn storefront widgets on or off (optional action)
  flows: []
  scope: deepread:storefront
- description: B2B call-list tasks (optional action)
  flows: []
  scope: deepread:tasks
slug: fundas-ai-scopes
source_filename: fundas-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://skyread.fundas.ai/.well-known/oauth-protected-resource ; https://riseiq-bigcommerce-production.up.railway.app/.well-known/oauth-protected-resource\nscopes:\n- name: horizoniq\n  server: skyread\n  description: Skyread access; signing in gives an assistant read access to Skyread data and to your own alerts (create, list, delete).\n- name: deepread:read\n  server: deepread\n  description: Read Deepread analysis of the store\n- name: deepread:campaigns\n  server: deepread\n  description: Klaviyo campaign drafts and sends (optional action)\n- name: deepread:flows\n  server: deepread\n  description: Pause or switch Deepread Klaviyo flows (optional action)\n- name: deepread:storefront\n  server: deepread\n  description: Turn storefront widgets on or off (optional action)\n- name: deepread:tasks\n  server: deepread\n  description: B2B call-list tasks (optional action)\ndocs: https://skyread.fundas.ai/connect\nnote: Scope names\
  \ are from the served metadata; descriptions paraphrase the connect pages and are not provider scope definitions.\n"
source_yaml_url: https://artifacts.apis.io/fundas-ai/scopes/fundas-ai-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Customer Intelligence
- E-Commerce
- Economic Data
- Public Data
- MCP
- Shopify
- BigCommerce
- Site Selection
- AI Agents
token_bound: false
token_urls: []
---
