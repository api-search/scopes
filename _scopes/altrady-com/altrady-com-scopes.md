---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Altrady Scopes
name_suffix: OAuth Scopes
note: scopes_supported read verbatim from the authorization server metadata and the protected-resource metadata of app.altrady.com, the issuer for the MCP server; the MCP 401 challenge requests the listed scope string. No scopes reference page was found in the docs.
oauth_evidence: true
overview: 'Altrady publishes 17 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Altrady API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Altrady
provider_slug: altrady-com
schemes: []
scope_count: 17
scope_names:
- openid
- email
- portfolio_read
- alerts_read
- orders_read
- positions_read
- bots_read
- market_read
- export_read
- alerts_write
- signal_bots_write
- watchlists_read
- watchlists_write
- screener
- app_control
- marketplace
- profile
scopes:
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: email
- description: ''
  flows: []
  scope: portfolio_read
- description: ''
  flows: []
  scope: alerts_read
- description: ''
  flows: []
  scope: orders_read
- description: ''
  flows: []
  scope: positions_read
- description: ''
  flows: []
  scope: bots_read
- description: ''
  flows: []
  scope: market_read
- description: ''
  flows: []
  scope: export_read
- description: ''
  flows: []
  scope: alerts_write
- description: ''
  flows: []
  scope: signal_bots_write
- description: ''
  flows: []
  scope: watchlists_read
- description: ''
  flows: []
  scope: watchlists_write
- description: ''
  flows: []
  scope: screener
- description: ''
  flows: []
  scope: app_control
- description: ''
  flows: []
  scope: marketplace
- description: ''
  flows: []
  scope: profile
slug: altrady-com-scopes
source_filename: altrady-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Altrady OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://app.altrady.com/.well-known/oauth-authorization-server\nauthorization_server: https://app.altrady.com\nresource: https://app.altrady.com\nscopes:\n- name: openid\n  access: other\n- name: email\n  access: other\n- name: portfolio_read\n  access: read\n- name: alerts_read\n  access: read\n- name: orders_read\n  access: read\n- name: positions_read\n  access: read\n- name: bots_read\n  access: read\n- name: market_read\n  access: read\n- name: export_read\n  access: read\n- name: alerts_write\n  access: write\n- name: signal_bots_write\n  access: write\n- name: watchlists_read\n  access: read\n- name: watchlists_write\n  access: write\n- name: screener\n  access: other\n- name: app_control\n  access: other\n- name: marketplace\n  access: other\n- name: profile\n  access: other\nmcp_challenge_scope: profile portfolio_read positions_read alerts_read alerts_write market_read orders_read bots_read\
  \ export_read app_control signal_bots_write watchlists_read watchlists_write screener marketplace\nnote: scopes_supported read verbatim from the authorization server metadata and the protected-resource metadata of app.altrady.com, the issuer for the MCP server; the MCP 401 challenge requests the listed scope string. No scopes reference page was found in the docs.\n"
source_yaml_url: https://artifacts.apis.io/altrady-com/scopes/altrady-com-scopes.yml
summary_line: 17 scopes
tags:
- Company
- Cryptocurrency
- Trading
- Trading Bots
- Market Data
- WebSocket
- MCP
- Cryptocurrency Exchanges
- Webhook
- Fintech
token_bound: false
token_urls: []
---
