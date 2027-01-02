---
api_specs:
- filename: fundspecdata-io-account-api-openapi.yml
  format: yaml
  label: FundSpec Data Account API
  slug: fundspecdata-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-account-api-openapi.yml
- filename: fundspecdata-io-billing-api-openapi.yml
  format: yaml
  label: FundSpec Data Billing API
  slug: fundspecdata-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-billing-api-openapi.yml
- filename: fundspecdata-io-bulk-api-openapi.yml
  format: yaml
  label: FundSpec Data Bulk API
  slug: fundspecdata-io-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-bulk-api-openapi.yml
- filename: fundspecdata-io-contact-api-openapi.yml
  format: yaml
  label: FundSpec Data Contact API
  slug: fundspecdata-io-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-contact-api-openapi.yml
- filename: fundspecdata-io-explore-api-openapi.yml
  format: yaml
  label: FundSpec Data Explore API
  slug: fundspecdata-io-explore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-explore-api-openapi.yml
- filename: fundspecdata-io-fair-value-api-openapi.yml
  format: yaml
  label: FundSpec Data Fair Value API
  slug: fundspecdata-io-fair-value-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-fair-value-api-openapi.yml
- filename: fundspecdata-io-fundamentals-api-openapi.yml
  format: yaml
  label: FundSpec Data Fundamentals API
  slug: fundspecdata-io-fundamentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-fundamentals-api-openapi.yml
- filename: fundspecdata-io-keys-api-openapi.yml
  format: yaml
  label: FundSpec Data Keys API
  slug: fundspecdata-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-keys-api-openapi.yml
- filename: fundspecdata-io-metrics-api-openapi.yml
  format: yaml
  label: FundSpec Data Metrics API
  slug: fundspecdata-io-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-metrics-api-openapi.yml
- filename: fundspecdata-io-momentum-api-openapi.yml
  format: yaml
  label: FundSpec Data Momentum API
  slug: fundspecdata-io-momentum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-momentum-api-openapi.yml
- filename: fundspecdata-io-relative-value-api-openapi.yml
  format: yaml
  label: FundSpec Data Relative Value API
  slug: fundspecdata-io-relative-value-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-relative-value-api-openapi.yml
- filename: fundspecdata-io-status-api-openapi.yml
  format: yaml
  label: FundSpec Data Status API
  slug: fundspecdata-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-status-api-openapi.yml
- filename: fundspecdata-io-technicals-api-openapi.yml
  format: yaml
  label: FundSpec Data Technicals API
  slug: fundspecdata-io-technicals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-technicals-api-openapi.yml
- filename: fundspecdata-io-tickers-api-openapi.yml
  format: yaml
  label: FundSpec Data Tickers API
  slug: fundspecdata-io-tickers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundspecdata-io/openapi/fundspecdata-io-tickers-api-openapi.yml
authorization_urls: []
description: ''
docs: https://fundspecdata.io/docs
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: FundSpec Data Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'FundSpec Data publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the FundSpec Data API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: FundSpec Data
provider_slug: fundspecdata-io
schemes: []
scope_count: 2
scope_names:
- fundspecdata:read
- offline_access
scopes:
- description: Read FundSpec Data under the account plan (scopes_supported in protected-resource and authorization-server metadata).
  flows: []
  scope: fundspecdata:read
- description: Refresh tokens (authorization server scopes_supported; refresh_token grant).
  flows: []
  scope: offline_access
slug: fundspecdata-io-scopes
source_filename: fundspecdata-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: FundSpec Data OAuth scopes\ngenerated: '2026-12-25'\nmethod: probed\nsource: https://fundspecdata.io/.well-known/oauth-authorization-server\ndocs: https://fundspecdata.io/docs\napplies_to: https://fundspecdata.io/mcp\nscopes:\n- name: fundspecdata:read\n  description: Read FundSpec Data under the account plan (scopes_supported in protected-resource and authorization-server metadata).\n- name: offline_access\n  description: Refresh tokens (authorization server scopes_supported; refresh_token grant).\n"
source_yaml_url: https://artifacts.apis.io/fundspecdata-io/scopes/fundspecdata-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Financial Data
- Market Data
- Stocks
- Fundamentals
- Valuation
- SEC Filings
- MCP
- Fintech
token_bound: false
token_urls: []
---
