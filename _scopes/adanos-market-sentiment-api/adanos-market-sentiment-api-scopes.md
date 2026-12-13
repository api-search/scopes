---
api_specs:
- filename: adanos-market-sentiment-api-health-check-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API Health Check API
  slug: adanos-market-sentiment-api-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-health-check-api-openapi.yml
- filename: adanos-market-sentiment-api-polymarket-stocks-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API Polymarket Stocks API
  slug: adanos-market-sentiment-api-polymarket-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-polymarket-stocks-api-openapi.yml
- filename: adanos-market-sentiment-api-reddit-stocks-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API Reddit Stocks API
  slug: adanos-market-sentiment-api-reddit-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-reddit-stocks-api-openapi.yml
- filename: adanos-market-sentiment-api-x-twitter-stocks-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API X/Twitter Stocks API
  slug: adanos-market-sentiment-api-x-twitter-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-x-twitter-stocks-api-openapi.yml
- filename: adanos-market-sentiment-api-finance-sentiment-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API Finance Sentiment API
  slug: adanos-market-sentiment-api-finance-sentiment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-finance-sentiment-api-openapi.yml
- filename: adanos-market-sentiment-api-news-stocks-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API News Stocks API
  slug: adanos-market-sentiment-api-news-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-news-stocks-api-openapi.yml
- filename: adanos-market-sentiment-api-reddit-crypto-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API Reddit Crypto API
  slug: adanos-market-sentiment-api-reddit-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-reddit-crypto-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Adanos Market Sentiment API Scopes
name_suffix: OAuth Scopes
note: OAuth applies to the remote MCP server at https://adanos.com/mcp only; the REST API at api.adanos.com uses an X-API-Key header. Scopes are read from the provider's protected-resource and authorization-server metadata; no scopes reference page is published in the docs.
oauth_evidence: true
overview: 'Adanos Market Sentiment API publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Adanos Market Sentiment API API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Adanos Market Sentiment API
provider_slug: adanos-market-sentiment-api
schemes: []
scope_count: 2
scope_names:
- read
- offline_access
scopes:
- description: Read access to the MCP server (listed in scopes_supported of https://adanos.com/.well-known/oauth-protected-resource).
  flows: []
  scope: read
- description: Refresh-token issuance (listed in scopes_supported of the authorization server metadata; grant_types_supported includes refresh_token).
  flows: []
  scope: offline_access
slug: adanos-market-sentiment-api-scopes
source_filename: adanos-market-sentiment-api-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Adanos Market Sentiment API OAuth scopes\ngenerated: '2026-11-25'\nmethod: probed\nsource: https://adanos.com/.well-known/oauth-authorization-server\nnote: OAuth applies to the remote MCP server at https://adanos.com/mcp only; the REST API at api.adanos.com uses an X-API-Key header. Scopes are read from the provider's protected-resource and authorization-server metadata; no scopes reference page is published in the docs.\nresource: https://adanos.com/mcp\nauthorization_server: https://adanos.com/api/auth\nscopes:\n- name: read\n  description: Read access to the MCP server (listed in scopes_supported of https://adanos.com/.well-known/oauth-protected-resource).\n- name: offline_access\n  description: Refresh-token issuance (listed in scopes_supported of the authorization server metadata; grant_types_supported includes refresh_token).\n"
source_yaml_url: https://artifacts.apis.io/adanos-market-sentiment-api/scopes/adanos-market-sentiment-api-scopes.yml
summary_line: 2 scopes
tags:
- Markets
- Sentiment
- Stocks
- Cryptocurrency
- Finance
- Trading
- Social Data
- News
- Prediction Markets
- Reddit
- X / Twitter
- Polymarket
- AI Agents
- REST API
- OpenAPI
- llms.txt
- Agent Skills
token_bound: false
token_urls: []
---
