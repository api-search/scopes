---
api_specs:
- filename: liquid-compute-custom-index-api-openapi.yml
  format: yaml
  label: Liquid Compute Custom Index API
  slug: liquid-compute-custom-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquid-compute/openapi/liquid-compute-custom-index-api-openapi.yml
- filename: liquid-compute-gpu-market-prices-api-openapi.yml
  format: yaml
  label: Liquid Compute GPU Market Prices API
  slug: liquid-compute-gpu-market-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquid-compute/openapi/liquid-compute-gpu-market-prices-api-openapi.yml
- filename: liquid-compute-health-api-openapi.yml
  format: yaml
  label: Liquid Compute Health API
  slug: liquid-compute-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquid-compute/openapi/liquid-compute-health-api-openapi.yml
- filename: liquid-compute-private-transactions-api-openapi.yml
  format: yaml
  label: Liquid Compute Private Transactions API
  slug: liquid-compute-private-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquid-compute/openapi/liquid-compute-private-transactions-api-openapi.yml
- filename: liquid-compute-reference-series-api-openapi.yml
  format: yaml
  label: Liquid Compute Reference Series API
  slug: liquid-compute-reference-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquid-compute/openapi/liquid-compute-reference-series-api-openapi.yml
- filename: liquid-compute-status-api-openapi.yml
  format: yaml
  label: Liquid Compute Status API
  slug: liquid-compute-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquid-compute/openapi/liquid-compute-status-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.liquidcompute.com/llms.txt
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Liquid Compute Scopes
name_suffix: OAuth Scopes
note: The REST API (OpenAPI) uses an X-API-Key and declares no OAuth scopes; access is governed by per-organization entitlements (custom index, intraday, private-txns, gpu-prices, reference-series). OAuth applies only to the GPU Test MCP server.
oauth_evidence: true
overview: 'Liquid Compute publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Liquid Compute API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Liquid Compute
provider_slug: liquid-compute
schemes: []
scope_count: 1
scope_names:
- gpu_tests
scopes:
- description: Sign-in scope for the Liquid Compute GPU Test MCP Server (run GPU acceptance tests on nodes you administer).
  flows: []
  scope: gpu_tests
slug: liquid-compute-scopes
source_filename: liquid-compute-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: https://api.liquidcompute.co/.well-known/oauth-protected-resource/mcp\ndocs: https://docs.liquidcompute.com/llms.txt\nnote: The REST API (OpenAPI) uses an X-API-Key and declares no OAuth scopes; access is governed by per-organization\n  entitlements (custom index, intraday, private-txns, gpu-prices, reference-series). OAuth applies only to the GPU Test\n  MCP server.\nscopes:\n- name: gpu_tests\n  description: Sign-in scope for the Liquid Compute GPU Test MCP Server (run GPU acceptance tests on nodes you administer).\n  applies_to: https://api.liquidcompute.co/mcp\n  sources:\n  - https://api.liquidcompute.co/.well-known/oauth-protected-resource/mcp (HTTP 200, scopes_supported)\n  - https://docs.liquidcompute.com/llms.txt\nentitlements:\n- name: intraday\n  description: Required for 30-minute and hourly custom-index resolutions; without it current and as-of return the latest completed day.\n- name: private-txns\n  description:\
  \ Required for GET /v1/private-transactions and (with the selected index) commitment pricing; included with Enterprise.\n- name: gpu-prices\n  description: Required for /v1/gpu-prices/current, /history and /changes.\n- name: reference-series\n  description: Required for /v1/series routes.\n"
source_yaml_url: https://artifacts.apis.io/liquid-compute/scopes/liquid-compute-scopes.yml
summary_line: 1 scope
tags:
- Company
- GPU
- Compute
- Market Data
- Price Indices
- Financial Services
- Derivatives
- AI Infrastructure
token_bound: false
token_urls: []
---
