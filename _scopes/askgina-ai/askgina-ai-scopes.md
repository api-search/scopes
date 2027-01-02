---
api_specs:
- filename: askgina-ai-archive-json-api-openapi.yml
  format: yaml
  label: Ask Gina Archive.json API
  slug: askgina-ai-archive-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askgina-ai/openapi/askgina-ai-archive-json-api-openapi.yml
- filename: askgina-ai-data-hot-json-api-openapi.yml
  format: yaml
  label: Ask Gina Data Hot.json API
  slug: askgina-ai-data-hot-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askgina-ai/openapi/askgina-ai-data-hot-json-api-openapi.yml
- filename: askgina-ai-data-json-api-openapi.yml
  format: yaml
  label: Ask Gina Data.json API
  slug: askgina-ai-data-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askgina-ai/openapi/askgina-ai-data-json-api-openapi.yml
- filename: askgina-ai-search-api-openapi.yml
  format: yaml
  label: Ask Gina Search API
  slug: askgina-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askgina-ai/openapi/askgina-ai-search-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.askgina.ai/agents/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Ask Gina Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Ask Gina publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Ask Gina API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Ask Gina
provider_slug: askgina-ai
schemes: []
scope_count: 2
scope_names:
- tools:read
- tools:execute
scopes:
- description: Research and account visibility across markets via the read-only Gina MCP (https://askgina.ai/ai/gina/mcp). No trading, transfer, leverage or scheduling tools.
  flows: []
  scope: tools:read
- description: Venue-specific execution (Spot, Predictions, Perps) via the write-access MCP servers; can place orders or move funds.
  flows: []
  scope: tools:execute
slug: askgina-ai-scopes
source_filename: askgina-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Ask Gina OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://docs.askgina.ai/mcp-access/index\ndocs: https://docs.askgina.ai/agents/authentication\nscopes:\n- name: tools:read\n  description: Research and account visibility across markets via the read-only Gina MCP (https://askgina.ai/ai/gina/mcp). No trading, transfer, leverage or scheduling tools.\n  evidence: https://askgina.ai/.well-known/oauth-protected-resource/ai/gina/mcp\n- name: tools:execute\n  description: Venue-specific execution (Spot, Predictions, Perps) via the write-access MCP servers; can place orders or move funds.\n"
source_yaml_url: https://artifacts.apis.io/askgina-ai/scopes/askgina-ai-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Cryptocurrency
- Trading
- Prediction Markets
- AI Agents
- MCP
- Finance
- Cybersecurity
- DeFi
token_bound: false
token_urls: []
---
