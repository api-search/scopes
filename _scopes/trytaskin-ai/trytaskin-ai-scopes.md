---
api_specs:
- filename: trytaskin-ai-discovery-api-openapi.yml
  format: yaml
  label: Taskin Discovery API
  slug: trytaskin-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trytaskin-ai/openapi/trytaskin-ai-discovery-api-openapi.yml
- filename: trytaskin-ai-tasks-api-openapi.yml
  format: yaml
  label: Taskin Tasks API
  slug: trytaskin-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trytaskin-ai/openapi/trytaskin-ai-tasks-api-openapi.yml
authorization_urls:
- https://azyarrmnwcruoayccdok.supabase.co/auth/v1/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Taskin Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Taskin publishes 3 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Taskin API on a user''s behalf.


  Tokens are issued from https://azyarrmnwcruoayccdok.supabase.co/auth/v1/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Taskin
provider_slug: trytaskin-ai
schemes:
- description: Optional OAuth 2.1 with PKCE for account-scoped access. See https://trytaskin.ai/auth.md
  flows:
  - authorizationUrl: https://azyarrmnwcruoayccdok.supabase.co/auth/v1/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://azyarrmnwcruoayccdok.supabase.co/auth/v1/oauth/token
  name: oauth2
  source: openapi/trytaskin-ai-openapi.json
scope_count: 3
scope_names:
- email
- openid
- profile
scopes:
- description: Email address
  flows:
  - authorizationCode
  scope: email
- description: Confirm identity
  flows:
  - authorizationCode
  scope: openid
- description: Basic profile
  flows:
  - authorizationCode
  scope: profile
slug: trytaskin-ai-scopes
source_filename: trytaskin-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/trytaskin-ai-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/trytaskin-ai-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://azyarrmnwcruoayccdok.supabase.co/auth/v1/oauth/authorize\n    tokenUrl: https://azyarrmnwcruoayccdok.supabase.co/auth/v1/oauth/token\n  description: Optional OAuth 2.1 with PKCE for account-scoped access. See https://trytaskin.ai/auth.md\nscopes:\n- scope: email\n  description: Email address\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/trytaskin-ai-openapi.json\n- scope: openid\n  description: Confirm identity\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/trytaskin-ai-openapi.json\n- scope: profile\n  description: Basic profile\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/trytaskin-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/trytaskin-ai/scopes/trytaskin-ai-scopes.yml
summary_line: 3 scopes · authorizationCode
tags:
- Marketplace
- Artificial Intelligence
- Human-in-the-loop
- Automation
- Task Management
token_bound: false
token_urls:
- https://azyarrmnwcruoayccdok.supabase.co/auth/v1/oauth/token
---
