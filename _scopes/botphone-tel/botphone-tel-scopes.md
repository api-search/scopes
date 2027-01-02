---
api_specs:
- filename: botphone-tel-account-api-openapi.yml
  format: yaml
  label: BotPhone Account API
  slug: botphone-tel-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-account-api-openapi.yml
- filename: botphone-tel-admin-api-openapi.yml
  format: yaml
  label: BotPhone Admin API
  slug: botphone-tel-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-admin-api-openapi.yml
- filename: botphone-tel-auth-api-openapi.yml
  format: yaml
  label: BotPhone Auth API
  slug: botphone-tel-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-auth-api-openapi.yml
- filename: botphone-tel-console-api-openapi.yml
  format: yaml
  label: BotPhone Console API
  slug: botphone-tel-console-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-console-api-openapi.yml
- filename: botphone-tel-discovery-api-openapi.yml
  format: yaml
  label: BotPhone Discovery API
  slug: botphone-tel-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-discovery-api-openapi.yml
- filename: botphone-tel-health-api-openapi.yml
  format: yaml
  label: BotPhone Health API
  slug: botphone-tel-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-health-api-openapi.yml
- filename: botphone-tel-metrics-api-openapi.yml
  format: yaml
  label: BotPhone Metrics API
  slug: botphone-tel-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-metrics-api-openapi.yml
- filename: botphone-tel-numbers-api-openapi.yml
  format: yaml
  label: BotPhone Numbers API
  slug: botphone-tel-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-numbers-api-openapi.yml
- filename: botphone-tel-ready-api-openapi.yml
  format: yaml
  label: BotPhone Ready API
  slug: botphone-tel-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-ready-api-openapi.yml
- filename: botphone-tel-texts-api-openapi.yml
  format: yaml
  label: BotPhone Texts API
  slug: botphone-tel-texts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-texts-api-openapi.yml
- filename: botphone-tel-webhooks-api-openapi.yml
  format: yaml
  label: BotPhone Webhooks API
  slug: botphone-tel-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://auth.botphone.tel/docs/security
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: BotPhone Scopes
name_suffix: OAuth Scopes
note: Identity scopes only. No resource-level scopes are published; the docs say every request is limited to the owner's own line.
oauth_evidence: true
overview: 'BotPhone publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the BotPhone API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: BotPhone
provider_slug: botphone-tel
schemes: []
scope_count: 4
scope_names:
- openid
- email
- profile
- offline_access
scopes:
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: email
- description: ''
  flows: []
  scope: profile
- description: ''
  flows: []
  scope: offline_access
slug: botphone-tel-scopes
source_filename: botphone-tel-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-24''

  method: probed

  source: https://auth.botphone.tel/.well-known/oauth-authorization-server

  note: Identity scopes only. No resource-level scopes are published; the docs say every request is limited to the owner''s own line.

  docs: https://auth.botphone.tel/docs/security

  scopes:

  - name: openid

  - name: email

  - name: profile

  - name: offline_access

  '
source_yaml_url: https://artifacts.apis.io/botphone-tel/scopes/botphone-tel-scopes.yml
summary_line: 4 scopes
tags:
- Artificial Intelligence
- Telephony
- MCP
- Voice Agents
- Phone Calls
token_bound: false
token_urls: []
---
