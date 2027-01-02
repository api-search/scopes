---
authorization_urls: []
description: ''
docs: https://trii.co/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: trii Scopes
name_suffix: OAuth Scopes
note: Descriptions paraphrase the capability groups on the provider MCP page, which does not publish a per-scope reference; the scope names are verbatim from the served metadata.
oauth_evidence: true
overview: 'trii publishes 8 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the trii API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: trii
provider_slug: trii
schemes: []
scope_count: 8
scope_names:
- profile:read
- balance:read
- portfolio:read
- profits:read
- movements:read
- market:read
- stocks.order:create
- stocks.order:cancel
scopes:
- description: Account profile and status (what the customer can do today and what is missing to trade).
  flows: []
  scope: profile:read
- description: Cash, stock and fund balances.
  flows: []
  scope: balance:read
- description: Portfolio holdings.
  flows: []
  scope: portfolio:read
- description: Returns per investment and over time.
  flows: []
  scope: profits:read
- description: Deposits, withdrawals, orders and their detail.
  flows: []
  scope: movements:read
- description: Colombian and US stock quotes.
  flows: []
  scope: market:read
- description: Send (and simulate) stock orders; optional permission, each order confirmed by the customer.
  flows: []
  scope: stocks.order:create
- description: Cancel stock orders; each cancellation confirmed by the customer.
  flows: []
  scope: stocks.order:cancel
slug: trii-scopes
source_filename: trii-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://mcp.trii.ws/.well-known/oauth-protected-resource (HTTP 200) and https://connect.trii.ws/.well-known/oauth-authorization-server (HTTP 200) scopes_supported; descriptions from https://trii.co/mcp\ndocs: https://trii.co/mcp\nauthorization_server: https://connect.trii.ws\nresource: https://mcp.trii.ws/mcp\nscopes:\n- name: profile:read\n  description: Account profile and status (what the customer can do today and what is missing to trade).\n- name: balance:read\n  description: Cash, stock and fund balances.\n- name: portfolio:read\n  description: Portfolio holdings.\n- name: profits:read\n  description: Returns per investment and over time.\n- name: movements:read\n  description: Deposits, withdrawals, orders and their detail.\n- name: market:read\n  description: Colombian and US stock quotes.\n- name: stocks.order:create\n  description: Send (and simulate) stock orders; optional permission, each order confirmed by the customer.\n\
  - name: stocks.order:cancel\n  description: Cancel stock orders; each cancellation confirmed by the customer.\nnote: Descriptions paraphrase the capability groups on the provider MCP page, which does not publish a per-scope reference; the scope names are verbatim from the served metadata.\n"
source_yaml_url: https://artifacts.apis.io/trii/scopes/trii-scopes.yml
summary_line: 8 scopes
tags:
- Company
- Fintech
- Investing
- Brokerage
- Stocks
- MCP
- OAuth
- Colombia
token_bound: false
token_urls: []
---
