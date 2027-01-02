---
api_specs:
- filename: freepost-io-accounts-api-openapi.yml
  format: yaml
  label: Freepost Accounts API
  slug: freepost-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-accounts-api-openapi.yml
- filename: freepost-io-analytics-api-openapi.yml
  format: yaml
  label: Freepost Analytics API
  slug: freepost-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-analytics-api-openapi.yml
- filename: freepost-io-comments-api-openapi.yml
  format: yaml
  label: Freepost Comments API
  slug: freepost-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-comments-api-openapi.yml
- filename: freepost-io-media-api-openapi.yml
  format: yaml
  label: Freepost Media API
  slug: freepost-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-media-api-openapi.yml
- filename: freepost-io-platforms-api-openapi.yml
  format: yaml
  label: Freepost Platforms API
  slug: freepost-io-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-platforms-api-openapi.yml
- filename: freepost-io-posts-api-openapi.yml
  format: yaml
  label: Freepost Posts API
  slug: freepost-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-posts-api-openapi.yml
- filename: freepost-io-profile-updates-api-openapi.yml
  format: yaml
  label: Freepost Profile Updates API
  slug: freepost-io-profile-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-profile-updates-api-openapi.yml
- filename: freepost-io-publications-api-openapi.yml
  format: yaml
  label: Freepost Publications API
  slug: freepost-io-publications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-publications-api-openapi.yml
- filename: freepost-io-schedules-api-openapi.yml
  format: yaml
  label: Freepost Schedules API
  slug: freepost-io-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-schedules-api-openapi.yml
- filename: freepost-io-usage-api-openapi.yml
  format: yaml
  label: Freepost Usage API
  slug: freepost-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-usage-api-openapi.yml
- filename: freepost-io-webhooks-api-openapi.yml
  format: yaml
  label: Freepost Webhooks API
  slug: freepost-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://freepost.io/developers/webhooks
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Freepost Scopes
name_suffix: OAuth Scopes
note: API key scopes listed on the webhooks/scopes docs; the OAuth protected-resource and authorization-server metadata advertise the ten scopes flagged oauth_mcp. Per-operation scope is declared in the API reference.
oauth_evidence: true
overview: 'Freepost publishes 12 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Freepost API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Freepost
provider_slug: freepost-io
schemes: []
scope_count: 12
scope_names:
- posts:read
- posts:write
- publish:write
- schedules:write
- accounts:read
- media:read
- media:write
- accounts:write
- accounts:profile:read
- accounts:profile:write
- webhooks:manage
- analytics:read
scopes:
- description: ''
  flows: []
  scope: posts:read
- description: ''
  flows: []
  scope: posts:write
- description: ''
  flows: []
  scope: publish:write
- description: ''
  flows: []
  scope: schedules:write
- description: ''
  flows: []
  scope: accounts:read
- description: ''
  flows: []
  scope: media:read
- description: ''
  flows: []
  scope: media:write
- description: ''
  flows: []
  scope: accounts:write
- description: ''
  flows: []
  scope: accounts:profile:read
- description: ''
  flows: []
  scope: accounts:profile:write
- description: ''
  flows: []
  scope: webhooks:manage
- description: ''
  flows: []
  scope: analytics:read
slug: freepost-io-scopes
source_filename: freepost-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://freepost.io/developers/webhooks\ndocs: https://freepost.io/developers/webhooks\nscopes:\n- name: posts:read\n  oauth_mcp: true\n- name: posts:write\n  oauth_mcp: true\n- name: publish:write\n  oauth_mcp: true\n- name: schedules:write\n  oauth_mcp: true\n- name: accounts:read\n  oauth_mcp: true\n- name: media:read\n  oauth_mcp: false\n- name: media:write\n  oauth_mcp: true\n- name: accounts:write\n  oauth_mcp: true\n- name: accounts:profile:read\n  oauth_mcp: true\n- name: accounts:profile:write\n  oauth_mcp: true\n- name: webhooks:manage\n  oauth_mcp: false\n- name: analytics:read\n  oauth_mcp: true\nnote: API key scopes listed on the webhooks/scopes docs; the OAuth protected-resource and authorization-server metadata advertise the ten scopes flagged oauth_mcp. Per-operation scope is declared in the API reference.\nevidence:\n- https://freepost.io/.well-known/oauth-protected-resource\n- https://freepost.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/freepost-io/scopes/freepost-io-scopes.yml
summary_line: 12 scopes
tags:
- Company
- Social Media
- Social Media Management
- Publishing
- Scheduling
- MCP
- AI Agents
- Webhook
- Analytics
- China
token_bound: false
token_urls: []
---
