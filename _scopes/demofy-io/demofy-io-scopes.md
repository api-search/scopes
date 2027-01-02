---
api_specs:
- filename: demofy-io-jobs-api-openapi.yml
  format: yaml
  label: Demofy Jobs API
  slug: demofy-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demofy-io/openapi/demofy-io-jobs-api-openapi.yml
- filename: demofy-io-voices-api-openapi.yml
  format: yaml
  label: Demofy Voices API
  slug: demofy-io-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demofy-io/openapi/demofy-io-voices-api-openapi.yml
authorization_urls: []
description: ''
docs: https://demofy.io/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Demofy Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares no oauth2 scheme. These are the permissions documented for the MCP OAuth consent screen and for API keys ("You pick its permissions when you make it, from the same list"). Identifiers are the parenthesised names on the docs page; a token lacking a scope gets 403 error="insufficient_scope", and the request_scopes tool returns an approval link.
oauth_evidence: true
overview: 'Demofy publishes 10 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Demofy API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Demofy
provider_slug: demofy-io
schemes: []
scope_count: 10
scope_names:
- read
- write
- destructive
- billing
- account
- team
- connections
- support
- keys
- offline_access
scopes:
- description: Read your data
  flows: []
  scope: read
- description: Create and edit
  flows: []
  scope: write
- description: 'Delete, publish or send: Can delete or publish data. We keep backups — contact support to restore anything removed by mistake.'
  flows: []
  scope: destructive
- description: 'Billing and subscription: Can start a purchase, cancel or refund your subscription.'
  flows: []
  scope: billing
- description: 'Profile, preferences, deleting everything or the account: Can delete everything you made, or this account. We keep backups — contact support to restore it.'
  flows: []
  scope: account
- description: Members and invites
  flows: []
  scope: team
- description: Connected services
  flows: []
  scope: connections
- description: Support tickets
  flows: []
  scope: support
- description: API keys
  flows: []
  scope: keys
- description: Request to be given a refresh token (OAuth).
  flows: []
  scope: offline_access
slug: demofy-io-scopes
source_filename: demofy-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://demofy.io/docs/mcp\ndocs: https://demofy.io/docs/mcp\nnote: The OpenAPI declares no oauth2 scheme. These are the permissions documented for the MCP OAuth consent screen and for API keys (\"You pick its permissions when you make it, from the same list\"). Identifiers are the parenthesised names on the docs page; a token lacking a scope gets 403 error=\"insufficient_scope\", and the request_scopes tool returns an approval link.\nscopes:\n- name: read\n  description: Read your data\n- name: write\n  description: Create and edit\n- name: destructive\n  description: 'Delete, publish or send: Can delete or publish data. We keep backups — contact support to restore anything removed by mistake.'\n- name: billing\n  description: 'Billing and subscription: Can start a purchase, cancel or refund your subscription.'\n- name: account\n  description: 'Profile, preferences, deleting everything or the account: Can delete everything\
  \ you made, or this account. We keep backups — contact support to restore it.'\n- name: team\n  description: Members and invites\n- name: connections\n  description: Connected services\n- name: support\n  description: Support tickets\n- name: keys\n  description: API keys\n- name: offline_access\n  description: Request to be given a refresh token (OAuth).\n"
source_yaml_url: https://artifacts.apis.io/demofy-io/scopes/demofy-io-scopes.yml
summary_line: 10 scopes
tags:
- Company
- Product Demos
- Video Generation
- Screen Recording
- AI Agents
- MCP
- Software-as-a-Service
- Marketing
token_bound: false
token_urls: []
---
