---
api_specs:
- filename: aurato-io-banks-api-openapi.yml
  format: yaml
  label: Aurato Banks API
  slug: aurato-io-banks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-banks-api-openapi.yml
- filename: aurato-io-bic-api-openapi.yml
  format: yaml
  label: Aurato BIC API
  slug: aurato-io-bic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-bic-api-openapi.yml
- filename: aurato-io-bsc-api-openapi.yml
  format: yaml
  label: Aurato BSC API
  slug: aurato-io-bsc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-bsc-api-openapi.yml
- filename: aurato-io-cards-api-openapi.yml
  format: yaml
  label: Aurato Cards API
  slug: aurato-io-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-cards-api-openapi.yml
- filename: aurato-io-currencies-api-openapi.yml
  format: yaml
  label: Aurato Currencies API
  slug: aurato-io-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-currencies-api-openapi.yml
- filename: aurato-io-events-api-openapi.yml
  format: yaml
  label: Aurato Events API
  slug: aurato-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-events-api-openapi.yml
- filename: aurato-io-iin-api-openapi.yml
  format: yaml
  label: Aurato IIN API
  slug: aurato-io-iin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-iin-api-openapi.yml
- filename: aurato-io-markets-api-openapi.yml
  format: yaml
  label: Aurato Markets API
  slug: aurato-io-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-markets-api-openapi.yml
- filename: aurato-io-mcc-api-openapi.yml
  format: yaml
  label: Aurato MCC API
  slug: aurato-io-mcc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-mcc-api-openapi.yml
- filename: aurato-io-news-api-openapi.yml
  format: yaml
  label: Aurato News API
  slug: aurato-io-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-news-api-openapi.yml
- filename: aurato-io-operators-api-openapi.yml
  format: yaml
  label: Aurato Operators API
  slug: aurato-io-operators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-operators-api-openapi.yml
- filename: aurato-io-payment-methods-api-openapi.yml
  format: yaml
  label: Aurato Payment Methods API
  slug: aurato-io-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-payment-methods-api-openapi.yml
- filename: aurato-io-psps-api-openapi.yml
  format: yaml
  label: Aurato PSPs API
  slug: aurato-io-psps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-psps-api-openapi.yml
- filename: aurato-io-regulations-api-openapi.yml
  format: yaml
  label: Aurato Regulations API
  slug: aurato-io-regulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-regulations-api-openapi.yml
- filename: aurato-io-regulators-api-openapi.yml
  format: yaml
  label: Aurato Regulators API
  slug: aurato-io-regulators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-regulators-api-openapi.yml
- filename: aurato-io-schemes-api-openapi.yml
  format: yaml
  label: Aurato Schemes API
  slug: aurato-io-schemes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-schemes-api-openapi.yml
- filename: aurato-io-standards-api-openapi.yml
  format: yaml
  label: Aurato Standards API
  slug: aurato-io-standards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-standards-api-openapi.yml
- filename: aurato-io-system-api-openapi.yml
  format: yaml
  label: Aurato System API
  slug: aurato-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-system-api-openapi.yml
- filename: aurato-io-systems-api-openapi.yml
  format: yaml
  label: Aurato Systems API
  slug: aurato-io-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-systems-api-openapi.yml
authorization_urls: []
description: ''
docs: https://aurato.io/docs
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Aurato Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Aurato publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Aurato API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Aurato
provider_slug: aurato-io
schemes: []
scope_count: 2
scope_names:
- graph:read
- openid
scopes:
- description: Required scope on account-owned Aurato API keys for every Graph data request (403 INSUFFICIENT_SCOPE when missing).
  flows: []
  scope: graph:read
- description: Scope advertised in scopes_supported by the MCP protected-resource metadata; OAuth via the Supabase authorization server.
  flows: []
  scope: openid
slug: aurato-io-scopes
source_filename: aurato-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Aurato scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://aurato.io/docs; https://mcp.aurato.io/.well-known/oauth-protected-resource\ndocs: https://aurato.io/docs\nscopes:\n- name: graph:read\n  description: Required scope on account-owned Aurato API keys for every Graph data request (403 INSUFFICIENT_SCOPE when missing).\n  applies_to: API key\n- name: openid\n  description: Scope advertised in scopes_supported by the MCP protected-resource metadata; OAuth via the Supabase authorization server.\n  applies_to: MCP OAuth\n"
source_yaml_url: https://artifacts.apis.io/aurato-io/scopes/aurato-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Payments
- Payment Methods
- Reference Data
- Banking
- Card Data
- MCP
- Financial Data
token_bound: false
token_urls: []
---
