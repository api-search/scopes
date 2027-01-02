---
api_specs:
- filename: angler-network-account-api-openapi.yml
  format: yaml
  label: Angler Network Account API
  slug: angler-network-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-account-api-openapi.yml
- filename: angler-network-account-feeds-api-openapi.yml
  format: yaml
  label: Angler Network Account Feeds API
  slug: angler-network-account-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-account-feeds-api-openapi.yml
- filename: angler-network-account-webhooks-api-openapi.yml
  format: yaml
  label: Angler Network Account Webhooks API
  slug: angler-network-account-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-account-webhooks-api-openapi.yml
- filename: angler-network-auth-api-openapi.yml
  format: yaml
  label: Angler Network Auth API
  slug: angler-network-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-auth-api-openapi.yml
- filename: angler-network-coins-api-openapi.yml
  format: yaml
  label: Angler Network Coins API
  slug: angler-network-coins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-coins-api-openapi.yml
- filename: angler-network-docs-api-openapi.yml
  format: yaml
  label: Angler Network Docs API
  slug: angler-network-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-docs-api-openapi.yml
- filename: angler-network-health-api-openapi.yml
  format: yaml
  label: Angler Network Health API
  slug: angler-network-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-health-api-openapi.yml
- filename: angler-network-news-api-openapi.yml
  format: yaml
  label: Angler Network News API
  slug: angler-network-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-news-api-openapi.yml
- filename: angler-network-prices-api-openapi.yml
  format: yaml
  label: Angler Network Prices API
  slug: angler-network-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-prices-api-openapi.yml
- filename: angler-network-sources-api-openapi.yml
  format: yaml
  label: Angler Network Sources API
  slug: angler-network-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-sources-api-openapi.yml
- filename: angler-network-subdomain-watch-api-openapi.yml
  format: yaml
  label: Angler Network Subdomain Watch API
  slug: angler-network-subdomain-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-subdomain-watch-api-openapi.yml
- filename: angler-network-ws-api-openapi.yml
  format: yaml
  label: Angler Network Ws API
  slug: angler-network-ws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-ws-api-openapi.yml
authorization_urls: []
description: ''
docs: https://api.angler.network/docs
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Angler Network Scopes
name_suffix: OAuth Scopes
note: 'API keys hold scopes and each route needs one; a key without the scope of a route answers 403 `api key lacks scope: <scope>`. GET /v1/me/api-key-templates lists the scopes and ready-made sets. The OAuth authorization-server metadata (authorization code + PKCE, dynamic registration) advertises scopes_supported mcp and offline_access.'
oauth_evidence: true
overview: 'Angler Network publishes 12 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Angler Network API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Angler Network
provider_slug: angler-network
schemes: []
scope_count: 12
scope_names:
- news:read
- news:export
- realtime
- stats:read
- sources:read
- sources:write
- subdomain
- mcp
- embed:mint
- prices:read
- prices:realtime
- offline_access
scopes:
- description: ''
  flows: []
  scope: news:read
- description: ''
  flows: []
  scope: news:export
- description: ''
  flows: []
  scope: realtime
- description: ''
  flows: []
  scope: stats:read
- description: ''
  flows: []
  scope: sources:read
- description: ''
  flows: []
  scope: sources:write
- description: ''
  flows: []
  scope: subdomain
- description: ''
  flows: []
  scope: mcp
- description: ''
  flows: []
  scope: embed:mint
- description: ''
  flows: []
  scope: prices:read
- description: ''
  flows: []
  scope: prices:realtime
- description: ''
  flows: []
  scope: offline_access
slug: angler-network-scopes
source_filename: angler-network-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://api.angler.network/openapi.yaml\nalso: https://api.angler.network/.well-known/oauth-authorization-server\ndocs: https://api.angler.network/docs\nnote: 'API keys hold scopes and each route needs one; a key without the scope of a route answers 403 `api key lacks scope: <scope>`. GET /v1/me/api-key-templates lists the scopes and ready-made sets. The OAuth authorization-server metadata (authorization code + PKCE, dynamic registration) advertises scopes_supported mcp and offline_access.'\nscopes:\n- name: news:read\n  kind: api-key-scope\n  source: openapi info.description\n- name: news:export\n  kind: api-key-scope\n  source: openapi info.description\n- name: realtime\n  kind: api-key-scope\n  source: openapi info.description\n- name: stats:read\n  kind: api-key-scope\n  source: openapi info.description\n- name: sources:read\n  kind: api-key-scope\n  source: openapi info.description\n- name: sources:write\n  kind: api-key-scope\n\
  \  source: openapi info.description\n- name: subdomain\n  kind: api-key-scope\n  source: openapi info.description\n- name: mcp\n  kind: api-key-scope\n  source: openapi info.description\n  also_oauth2: true\n- name: embed:mint\n  kind: api-key-scope\n  source: openapi info.description\n- name: prices:read\n  kind: api-key-scope\n  source: openapi info.description\n- name: prices:realtime\n  kind: api-key-scope\n  source: openapi info.description\n- name: offline_access\n  kind: oauth2\n  source: https://api.angler.network/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/angler-network/scopes/angler-network-scopes.yml
summary_line: 12 scopes
tags:
- Company
- News
- Financial Data
- Cryptocurrency
- Market Data
- Sentiment Analysis
- MCP
- WebSocket
- Webhook
token_bound: false
token_urls: []
---
