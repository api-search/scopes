---
api_specs:
- filename: qotify-io-markets-api-openapi.yml
  format: yaml
  label: Qotify Markets API
  slug: qotify-io-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qotify-io/openapi/qotify-io-markets-api-openapi.yml
- filename: qotify-io-offers-api-openapi.yml
  format: yaml
  label: Qotify Offers API
  slug: qotify-io-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qotify-io/openapi/qotify-io-offers-api-openapi.yml
- filename: qotify-io-strategy-templates-api-openapi.yml
  format: yaml
  label: Qotify Strategy Templates API
  slug: qotify-io-strategy-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qotify-io/openapi/qotify-io-strategy-templates-api-openapi.yml
- filename: qotify-io-trial-link-api-openapi.yml
  format: yaml
  label: Qotify Trial Link API
  slug: qotify-io-trial-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qotify-io/openapi/qotify-io-trial-link-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.qotify.io/en/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Qotify Scopes
name_suffix: OAuth Scopes
note: Scope names copied from the published RFC 9728 metadata (HTTP 200, 2026-12-25). The docs describe three key permissions (read access, bot changes, trading) but publish no scope reference page.
oauth_evidence: true
overview: 'Qotify publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Qotify API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Qotify
provider_slug: qotify-io
schemes: []
scope_count: 5
scope_names:
- bots:read
- bots:write
- trades:write
- account:read
- billing:spend
scopes:
- description: Listed in scopes_supported. Corresponds to the documented "Read access lets your assistant inspect information." (inferred mapping from the scope name)
  flows: []
  scope: bots:read
- description: Listed in scopes_supported. Corresponds to the documented "Bot changes allow edits." (inferred mapping from the scope name)
  flows: []
  scope: bots:write
- description: Listed in scopes_supported. Corresponds to the documented "Trading permission can place orders for a bot you already set live." (inferred mapping from the scope name)
  flows: []
  scope: trades:write
- description: Listed in scopes_supported; not described in the docs.
  flows: []
  scope: account:read
- description: Listed in scopes_supported; not described in the docs.
  flows: []
  scope: billing:spend
slug: qotify-io-scopes
source_filename: qotify-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://app.qotify.io/.well-known/oauth-protected-resource\ndocs: https://www.qotify.io/en/mcp\nname: Qotify OAuth scopes\nresource: https://app.qotify.io/api/mcp\nscopes:\n- name: bots:read\n  description: Listed in scopes_supported. Corresponds to the documented \"Read access lets your assistant inspect information.\" (inferred mapping from the scope name)\n- name: bots:write\n  description: Listed in scopes_supported. Corresponds to the documented \"Bot changes allow edits.\" (inferred mapping from the scope name)\n- name: trades:write\n  description: Listed in scopes_supported. Corresponds to the documented \"Trading permission can place orders for a bot you already set live.\" (inferred mapping from the scope name)\n- name: account:read\n  description: Listed in scopes_supported; not described in the docs.\n- name: billing:spend\n  description: Listed in scopes_supported; not described in the docs.\nnote: Scope names copied\
  \ from the published RFC 9728 metadata (HTTP 200, 2026-12-25). The docs describe three key permissions (read access, bot changes, trading) but publish no scope reference page.\n"
source_yaml_url: https://artifacts.apis.io/qotify-io/scopes/qotify-io-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Trading
- Trading Bots
- Algorithmic Trading
- Cryptocurrency
- AI Agents
- MCP
- Financial Services
token_bound: false
token_urls: []
---
