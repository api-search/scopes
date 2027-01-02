---
api_specs:
- filename: won-dev-account-api-openapi.yml
  format: yaml
  label: Won.dev Account API
  slug: won-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-account-api-openapi.yml
- filename: won-dev-agent-sign-up-api-openapi.yml
  format: yaml
  label: Won.dev Agent sign-up API
  slug: won-dev-agent-sign-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-agent-sign-up-api-openapi.yml
- filename: won-dev-conversations-api-openapi.yml
  format: yaml
  label: Won.dev Conversations API
  slug: won-dev-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-conversations-api-openapi.yml
- filename: won-dev-email-api-openapi.yml
  format: yaml
  label: Won.dev Email API
  slug: won-dev-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-email-api-openapi.yml
- filename: won-dev-enrich-api-openapi.yml
  format: yaml
  label: Won.dev Enrich API
  slug: won-dev-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-enrich-api-openapi.yml
- filename: won-dev-events-api-openapi.yml
  format: yaml
  label: Won.dev Events API
  slug: won-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-events-api-openapi.yml
- filename: won-dev-monitors-api-openapi.yml
  format: yaml
  label: Won.dev Monitors API
  slug: won-dev-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-monitors-api-openapi.yml
- filename: won-dev-signals-api-openapi.yml
  format: yaml
  label: Won.dev Signals API
  slug: won-dev-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-signals-api-openapi.yml
- filename: won-dev-tasks-api-openapi.yml
  format: yaml
  label: Won.dev Tasks API
  slug: won-dev-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-tasks-api-openapi.yml
- filename: won-dev-trade-api-openapi.yml
  format: yaml
  label: Won.dev Trade API
  slug: won-dev-trade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-trade-api-openapi.yml
- filename: won-dev-webhooks-api-openapi.yml
  format: yaml
  label: Won.dev Webhooks API
  slug: won-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://won.dev/docs/mcp#oauth
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Won.dev Scopes
name_suffix: OAuth Scopes
note: scopes_supported read from https://won.dev/.well-known/oauth-protected-resource (5 product scopes) and the authorization server metadata (adds OIDC scopes). Docs describe choosing products, read-only and approval-before-send at consent time.
oauth_evidence: true
overview: 'Won.dev publishes 9 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Won.dev API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Won.dev
provider_slug: won-dev
schemes: []
scope_count: 9
scope_names:
- trade:read
- enrich:read
- signals:read
- email:read
- email:send
- openid
- profile
- email
- offline_access
scopes:
- description: Trade (customs) data tools
  flows: []
  scope: trade:read
- description: Company and people enrichment tools
  flows: []
  scope: enrich:read
- description: Buying signals tools
  flows: []
  scope: signals:read
- description: Read cold email senders, campaigns, conversations and events
  flows: []
  scope: email:read
- description: Send and change cold email (campaigns, replies, messages)
  flows: []
  scope: email:send
- description: OpenID Connect sign-in (authorization server metadata)
  flows: []
  scope: openid
- description: OpenID Connect profile claim
  flows: []
  scope: profile
- description: OpenID Connect email claim
  flows: []
  scope: email
- description: Refresh tokens
  flows: []
  scope: offline_access
slug: won-dev-scopes
source_filename: won-dev-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://won.dev/.well-known/oauth-authorization-server\ndocs: https://won.dev/docs/mcp#oauth\napplies_to: OAuth tokens for the MCP server at https://won.dev/mcp only (the REST API takes API keys)\nscopes:\n- name: trade:read\n  description: Trade (customs) data tools\n- name: enrich:read\n  description: Company and people enrichment tools\n- name: signals:read\n  description: Buying signals tools\n- name: email:read\n  description: Read cold email senders, campaigns, conversations and events\n- name: email:send\n  description: Send and change cold email (campaigns, replies, messages)\n- name: openid\n  description: OpenID Connect sign-in (authorization server metadata)\n- name: profile\n  description: OpenID Connect profile claim\n- name: email\n  description: OpenID Connect email claim\n- name: offline_access\n  description: Refresh tokens\nnote: scopes_supported read from https://won.dev/.well-known/oauth-protected-resource\
  \ (5 product scopes) and the authorization server metadata (adds OIDC scopes). Docs describe choosing products, read-only and approval-before-send at consent time.\n"
source_yaml_url: https://artifacts.apis.io/won-dev/scopes/won-dev-scopes.yml
summary_line: 9 scopes
tags:
- Company
- Trade Data
- Customs Data
- Data Enrichment
- Sales Intelligence
- Cold Email
- Lead Generation
- MCP
- AI Agents
token_bound: false
token_urls: []
---
