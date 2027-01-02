---
api_specs:
- filename: oroboros-design-com-agenten-api-openapi.yml
  format: yaml
  label: Oroboros Design Agenten API
  slug: oroboros-design-com-agenten-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oroboros-design-com/openapi/oroboros-design-com-agenten-api-openapi.yml
- filename: oroboros-design-com-trading-api-openapi.yml
  format: yaml
  label: Oroboros Design Trading API
  slug: oroboros-design-com-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oroboros-design-com/openapi/oroboros-design-com-trading-api-openapi.yml
authorization_urls: []
description: ''
docs: https://angel.oroboros-design.com/.well-known/oauth-authorization-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Oroboros Design Scopes
name_suffix: OAuth Scopes
note: Scopes come from the OAuth authorization-server metadata (scopes_supported) and the A2A agent card; the card says OAuth is used only for the private conversation skill. Only angel:gespraech carries a published description.
oauth_evidence: true
overview: 'Oroboros Design publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Oroboros Design API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Oroboros Design
provider_slug: oroboros-design-com
schemes: []
scope_count: 4
scope_names:
- angel:gespraech
- angel:lesen
- angel:auftraege
- angel:privat
scopes:
- description: Mit Angel sprechen (talk to Angel)
  flows: []
  scope: angel:gespraech
- description: ''
  flows: []
  scope: angel:lesen
- description: ''
  flows: []
  scope: angel:auftraege
- description: ''
  flows: []
  scope: angel:privat
slug: oroboros-design-com-scopes
source_filename: oroboros-design-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://angel.oroboros-design.com/.well-known/oauth-authorization-server\n- https://angel.oroboros-design.com/.well-known/agent-card.json\ndocs: https://angel.oroboros-design.com/.well-known/oauth-authorization-server\nnote: Scopes come from the OAuth authorization-server metadata (scopes_supported) and the A2A agent card; the card says OAuth is used only for the private conversation skill. Only angel:gespraech carries\n  a published description.\nscopes:\n- name: angel:gespraech\n  description: Mit Angel sprechen (talk to Angel)\n  source: agent card securitySchemes.oauth\n- name: angel:lesen\n  description: null\n  source: scopes_supported\n- name: angel:auftraege\n  description: null\n  source: scopes_supported\n- name: angel:privat\n  description: null\n  source: scopes_supported\n"
source_yaml_url: https://artifacts.apis.io/oroboros-design-com/scopes/oroboros-design-com-scopes.yml
summary_line: 4 scopes
tags:
- AI Agents
- A2A
- MCP
- x402
- Agentic Payments
- Cryptocurrency
- Trading Signals
- Prompt Injection
- Web Scraping
- Security
token_bound: false
token_urls: []
---
