---
authorization_urls: []
description: ''
docs: https://globe.exchange/developers
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Globe Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Globe publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Globe API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Globe
provider_slug: globe
schemes: []
scope_count: 5
scope_names:
- openid
- offline
- globe/read
- globe/trade
- globe/deposit
scopes:
- description: returns an id_token in which the sub is the user's user_id
  flows: []
  scope: openid
- description: returns a refresh_token that can be used to request a new access_token when it expires
  flows: []
  scope: offline
- description: access API endpoints that allow you to read account information for the user
  flows: []
  scope: globe/read
- description: access API endpoints that allow you to trade on the user's behalf
  flows: []
  scope: globe/trade
- description: access API endpoints that allow you to retrieve a deposit address for the user's account
  flows: []
  scope: globe/deposit
slug: globe-scopes
source_filename: globe-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-16''

  method: searched

  source: https://globe.exchange/developers

  docs: https://globe.exchange/developers

  name: Globe OAuth scopes

  scopes:

  - {name: openid, description: "returns an id_token in which the sub is the user''s user_id"}

  - {name: offline, description: returns a refresh_token that can be used to request a new access_token when it expires}

  - {name: globe/read, description: access API endpoints that allow you to read account information for the user}

  - {name: globe/trade, description: "access API endpoints that allow you to trade on the user''s behalf"}

  - {name: globe/deposit, description: "access API endpoints that allow you to retrieve a deposit address for the user''s account"}

  '
source_yaml_url: https://artifacts.apis.io/globe/scopes/globe-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Cryptocurrency
- Cryptocurrency Exchange
- Derivatives
- Perpetual Futures
- Trading
- Market Data
- WebSocket
token_bound: false
token_urls: []
---
