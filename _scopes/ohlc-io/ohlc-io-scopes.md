---
api_specs:
- filename: ohlc-io-analytics-api-openapi.yml
  format: yaml
  label: OHLC.io Analytics API
  slug: ohlc-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohlc-io/openapi/ohlc-io-analytics-api-openapi.yml
- filename: ohlc-io-company-data-api-openapi.yml
  format: yaml
  label: OHLC.io Company data API
  slug: ohlc-io-company-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohlc-io/openapi/ohlc-io-company-data-api-openapi.yml
- filename: ohlc-io-company-events-api-openapi.yml
  format: yaml
  label: OHLC.io Company events API
  slug: ohlc-io-company-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohlc-io/openapi/ohlc-io-company-events-api-openapi.yml
- filename: ohlc-io-delivery-api-openapi.yml
  format: yaml
  label: OHLC.io Delivery API
  slug: ohlc-io-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohlc-io/openapi/ohlc-io-delivery-api-openapi.yml
- filename: ohlc-io-economics-api-openapi.yml
  format: yaml
  label: OHLC.io Economics API
  slug: ohlc-io-economics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohlc-io/openapi/ohlc-io-economics-api-openapi.yml
- filename: ohlc-io-financials-api-openapi.yml
  format: yaml
  label: OHLC.io Financials API
  slug: ohlc-io-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohlc-io/openapi/ohlc-io-financials-api-openapi.yml
- filename: ohlc-io-funds-and-indices-api-openapi.yml
  format: yaml
  label: OHLC.io Funds and indices API
  slug: ohlc-io-funds-and-indices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohlc-io/openapi/ohlc-io-funds-and-indices-api-openapi.yml
- filename: ohlc-io-market-prices-api-openapi.yml
  format: yaml
  label: OHLC.io Market prices API
  slug: ohlc-io-market-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohlc-io/openapi/ohlc-io-market-prices-api-openapi.yml
- filename: ohlc-io-news-and-sentiment-api-openapi.yml
  format: yaml
  label: OHLC.io News and sentiment API
  slug: ohlc-io-news-and-sentiment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohlc-io/openapi/ohlc-io-news-and-sentiment-api-openapi.yml
- filename: ohlc-io-options-api-openapi.yml
  format: yaml
  label: OHLC.io Options API
  slug: ohlc-io-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohlc-io/openapi/ohlc-io-options-api-openapi.yml
- filename: ohlc-io-ownership-and-trading-api-openapi.yml
  format: yaml
  label: OHLC.io Ownership and trading API
  slug: ohlc-io-ownership-and-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohlc-io/openapi/ohlc-io-ownership-and-trading-api-openapi.yml
- filename: ohlc-io-reference-data-api-openapi.yml
  format: yaml
  label: OHLC.io Reference data API
  slug: ohlc-io-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohlc-io/openapi/ohlc-io-reference-data-api-openapi.yml
- filename: ohlc-io-specialist-data-api-openapi.yml
  format: yaml
  label: OHLC.io Specialist data API
  slug: ohlc-io-specialist-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohlc-io/openapi/ohlc-io-specialist-data-api-openapi.yml
authorization_urls: []
description: ''
docs: https://ohlc.io/docs/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: OHLC.io Scopes
name_suffix: OAuth Scopes
note: REST uses bearer API keys whose capability scopes gate datasets; the OpenAPI declares no oauth2 scheme. OAuth (scope mcp:use) is used by the hosted MCP server.
oauth_evidence: true
overview: 'OHLC.io publishes 38 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the OHLC.io API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: OHLC.io
provider_slug: ohlc-io
schemes: []
scope_count: 38
scope_names:
- analyst-ratings.read
- analytics.read
- bars.read
- bonds.read
- calendar.read
- companies.read
- congressional-trades.read
- corporate-actions.read
- crypto.read
- earnings.read
- economic.read
- eod.read
- estimates.read
- exchanges.read
- filings.read
- financials.read
- fundamentals.read
- funds.read
- indicators.read
- indices.read
- insider-transactions.read
- instruments.read
- intraday.read
- ipos.read
- news.read
- options.read
- ownership.read
- quotes.read
- ratings.read
- reference.read
- sanctions.read
- screener.read
- share-statistics.read
- short-interest.read
- trades.read
- bulk.download
- websocket.subscribe
- mcp:use
scopes:
- description: ''
  flows: []
  scope: analyst-ratings.read
- description: ''
  flows: []
  scope: analytics.read
- description: ''
  flows: []
  scope: bars.read
- description: ''
  flows: []
  scope: bonds.read
- description: ''
  flows: []
  scope: calendar.read
- description: ''
  flows: []
  scope: companies.read
- description: ''
  flows: []
  scope: congressional-trades.read
- description: ''
  flows: []
  scope: corporate-actions.read
- description: ''
  flows: []
  scope: crypto.read
- description: ''
  flows: []
  scope: earnings.read
- description: ''
  flows: []
  scope: economic.read
- description: ''
  flows: []
  scope: eod.read
- description: ''
  flows: []
  scope: estimates.read
- description: ''
  flows: []
  scope: exchanges.read
- description: ''
  flows: []
  scope: filings.read
- description: ''
  flows: []
  scope: financials.read
- description: ''
  flows: []
  scope: fundamentals.read
- description: ''
  flows: []
  scope: funds.read
- description: ''
  flows: []
  scope: indicators.read
- description: ''
  flows: []
  scope: indices.read
- description: ''
  flows: []
  scope: insider-transactions.read
- description: ''
  flows: []
  scope: instruments.read
- description: ''
  flows: []
  scope: intraday.read
- description: ''
  flows: []
  scope: ipos.read
- description: ''
  flows: []
  scope: news.read
- description: ''
  flows: []
  scope: options.read
- description: ''
  flows: []
  scope: ownership.read
- description: ''
  flows: []
  scope: quotes.read
- description: ''
  flows: []
  scope: ratings.read
- description: ''
  flows: []
  scope: reference.read
- description: ''
  flows: []
  scope: sanctions.read
- description: ''
  flows: []
  scope: screener.read
- description: ''
  flows: []
  scope: share-statistics.read
- description: ''
  flows: []
  scope: short-interest.read
- description: ''
  flows: []
  scope: trades.read
- description: Required, with the chosen dataset capability, for exports (https://ohlc.io/docs/limits).
  flows: []
  scope: bulk.download
- description: Required, with quotes access, for WebSocket streaming (https://ohlc.io/docs/limits).
  flows: []
  scope: websocket.subscribe
- description: The single OAuth scope advertised by https://api.ohlc.io for the MCP resource (/.well-known/oauth-protected-resource, /.well-known/oauth-authorization-server).
  flows: []
  scope: mcp:use
slug: ohlc-io-scopes
source_filename: ohlc-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://ohlc.io/specs/mcp-tools.json\n- https://ohlc.io/docs/limits\n- https://ohlc.io/.well-known/oauth-protected-resource\ndocs: https://ohlc.io/docs/authentication\nnote: REST uses bearer API keys whose capability scopes gate datasets; the OpenAPI declares no oauth2 scheme. OAuth (scope mcp:use) is used by the hosted MCP server.\nscopes:\n- name: analyst-ratings.read\n  kind: api-key capability\n  tools:\n  - get_analyst_ratings\n- name: analytics.read\n  kind: api-key capability\n  tools:\n  - get_analytics_risk\n- name: bars.read\n  kind: api-key capability\n  tools:\n  - get_bars\n- name: bonds.read\n  kind: api-key capability\n  tools:\n  - get_bonds\n  - get_bonds_yields\n- name: calendar.read\n  kind: api-key capability\n  tools:\n  - get_market_calendar\n  - get_market_status\n- name: companies.read\n  kind: api-key capability\n  tools:\n  - get_companies\n  - get_peers\n- name: congressional-trades.read\n  kind:\
  \ api-key capability\n  tools:\n  - get_congressional_trades\n- name: corporate-actions.read\n  kind: api-key capability\n  tools:\n  - get_corporate_actions\n  - get_dividends\n  - get_splits\n- name: crypto.read\n  kind: api-key capability\n  tools:\n  - get_crypto_assets\n- name: earnings.read\n  kind: api-key capability\n  tools:\n  - get_earnings\n- name: economic.read\n  kind: api-key capability\n  tools:\n  - get_economic_series\n  - get_economic_observations\n  - get_economic_sovereign_ratings\n  - get_economic_events\n- name: eod.read\n  kind: api-key capability\n  tools:\n  - get_eod_prices\n  - get_movers\n- name: estimates.read\n  kind: api-key capability\n  tools:\n  - get_estimates\n- name: exchanges.read\n  kind: api-key capability\n  tools:\n  - get_exchanges\n- name: filings.read\n  kind: api-key capability\n  tools:\n  - get_filings\n  - get_filings_sections\n  - get_filings_exhibits\n- name: financials.read\n  kind: api-key capability\n  tools:\n  - get_financials_statements\n\
  \  - get_financials_metrics\n  - get_financials_metric_definitions\n  - get_financials_concepts\n  - get_financials_segments\n- name: fundamentals.read\n  kind: api-key capability\n  tools:\n  - get_financials_facts\n- name: funds.read\n  kind: api-key capability\n  tools:\n  - get_funds\n  - get_funds_returns\n  - get_funds_holdings\n  - get_funds_allocations\n- name: indicators.read\n  kind: api-key capability\n  tools:\n  - get_indicators\n  - get_indicators_definitions\n- name: indices.read\n  kind: api-key capability\n  tools:\n  - get_indices\n  - get_indices_constituents\n- name: insider-transactions.read\n  kind: api-key capability\n  tools:\n  - get_insider_transactions\n- name: instruments.read\n  kind: api-key capability\n  tools:\n  - get_instruments\n  - get_instruments_symbols\n  - get_instruments_identifiers\n  - get_instruments_events\n- name: intraday.read\n  kind: api-key capability\n  tools:\n  - get_intraday_bars\n- name: ipos.read\n  kind: api-key capability\n  tools:\n\
  \  - get_ipos\n- name: news.read\n  kind: api-key capability\n  tools:\n  - get_news\n  - get_news_sentiment\n- name: options.read\n  kind: api-key capability\n  tools:\n  - get_options_contracts\n  - get_options_quotes\n  - get_options_bars\n- name: ownership.read\n  kind: api-key capability\n  tools:\n  - get_ownership\n- name: quotes.read\n  kind: api-key capability\n  tools:\n  - get_quotes\n  - get_snapshot\n- name: ratings.read\n  kind: api-key capability\n  tools:\n  - get_ratings_esg\n- name: reference.read\n  kind: api-key capability\n  tools:\n  - get_tickers\n  - get_ticker_types\n  - get_securities\n  - search_symbols\n  - get_conditions\n  - get_datasets\n  - get_datasets_coverage\n- name: sanctions.read\n  kind: api-key capability\n  tools:\n  - get_sanctions\n- name: screener.read\n  kind: api-key capability\n  tools:\n  - screen_instruments\n- name: share-statistics.read\n  kind: api-key capability\n  tools:\n  - get_share_statistics\n- name: short-interest.read\n  kind:\
  \ api-key capability\n  tools:\n  - get_short_interest\n  - get_short_volume\n- name: trades.read\n  kind: api-key capability\n  tools:\n  - get_trades\n- name: bulk.download\n  kind: api-key capability\n  description: Required, with the chosen dataset capability, for exports (https://ohlc.io/docs/limits).\n- name: websocket.subscribe\n  kind: api-key capability\n  description: Required, with quotes access, for WebSocket streaming (https://ohlc.io/docs/limits).\n- name: mcp:use\n  kind: oauth2\n  description: The single OAuth scope advertised by https://api.ohlc.io for the MCP resource (/.well-known/oauth-protected-resource, /.well-known/oauth-authorization-server).\n"
source_yaml_url: https://artifacts.apis.io/ohlc-io/scopes/ohlc-io-scopes.yml
summary_line: 38 scopes
tags:
- Company
- Market Data
- Stock Market Data
- Financial Data
- Fundamentals
- SEC Filings
- MCP
- Fintech
token_bound: false
token_urls: []
---
