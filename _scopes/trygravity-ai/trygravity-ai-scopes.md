---
api_specs:
- filename: trygravity-ai-ads-api-openapi.yml
  format: yaml
  label: Gravity Ads API
  slug: trygravity-ai-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trygravity-ai/openapi/trygravity-ai-ads-api-openapi.yml
- filename: trygravity-ai-health-api-openapi.yml
  format: yaml
  label: Gravity Health API
  slug: trygravity-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trygravity-ai/openapi/trygravity-ai-health-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.trygravity.com/api-reference/api-keys.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Gravity Scopes
name_suffix: OAuth Scopes
note: read/write/spend/admin are also the scopes_supported of the OAuth authorization server at platform.trygravity.ai (probed 2026-12-24); conversions and serve are API-key scopes only.
oauth_evidence: true
overview: 'Gravity publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Gravity API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Gravity
provider_slug: trygravity-ai
schemes: []
scope_count: 6
scope_names:
- read
- write
- spend
- admin
- conversions
- serve
scopes:
- description: Read reports and settings (Dashboard API, dashboard MCP server).
  flows: []
  scope: read
- description: 'Advertisers: change campaigns, ad groups, ads. Publishers: read, plus placements and settings.'
  flows: []
  scope: write
- description: Changes that can raise spend. Needs write. Advertiser REST writes need write and spend.
  flows: []
  scope: spend
- description: Manage API keys. A publisher admin key can do everything.
  flows: []
  scope: admin
- description: Send events to the Conversions API and MMP postbacks. Nothing else.
  flows: []
  scope: conversions
- description: Request ads, and nothing else.
  flows: []
  scope: serve
slug: trygravity-ai-scopes
source_filename: trygravity-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Gravity scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://docs.trygravity.com/api-reference/api-keys.md\n- https://platform.trygravity.ai/.well-known/oauth-authorization-server\ndocs: https://docs.trygravity.com/api-reference/api-keys.md\nscopes:\n- name: read\n  accounts: Both\n  description: Read reports and settings (Dashboard API, dashboard MCP server).\n  oauth: true\n- name: write\n  accounts: Both\n  description: 'Advertisers: change campaigns, ad groups, ads. Publishers: read, plus placements and settings.'\n  oauth: true\n- name: spend\n  accounts: Advertisers\n  description: Changes that can raise spend. Needs write. Advertiser REST writes need write and spend.\n  oauth: true\n- name: admin\n  accounts: Both\n  description: Manage API keys. A publisher admin key can do everything.\n  oauth: true\n- name: conversions\n  accounts: Advertisers\n  description: Send events to the Conversions API and MMP postbacks. Nothing else.\n  oauth: false\n\
  - name: serve\n  accounts: Publishers\n  description: Request ads, and nothing else.\n  oauth: false\nnote: read/write/spend/admin are also the scopes_supported of the OAuth authorization server at platform.trygravity.ai (probed 2026-12-24); conversions and serve are API-key scopes only.\n"
source_yaml_url: https://artifacts.apis.io/trygravity-ai/scopes/trygravity-ai-scopes.yml
summary_line: 6 scopes
tags:
- Advertising
- Ad Network
- Artificial Intelligence
- Contextual Advertising
- Conversational AI
- Monetization
- MCP
- Agents
token_bound: false
token_urls: []
---
