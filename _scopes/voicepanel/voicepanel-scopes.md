---
api_specs:
- filename: voicepanel-account-api-openapi.yml
  format: yaml
  label: Voicepanel Account API
  slug: voicepanel-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicepanel/openapi/voicepanel-account-api-openapi.yml
- filename: voicepanel-distributions-api-openapi.yml
  format: yaml
  label: Voicepanel Distributions API
  slug: voicepanel-distributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicepanel/openapi/voicepanel-distributions-api-openapi.yml
- filename: voicepanel-responses-api-openapi.yml
  format: yaml
  label: Voicepanel Responses API
  slug: voicepanel-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicepanel/openapi/voicepanel-responses-api-openapi.yml
- filename: voicepanel-stimuli-api-openapi.yml
  format: yaml
  label: Voicepanel Stimuli API
  slug: voicepanel-stimuli-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicepanel/openapi/voicepanel-stimuli-api-openapi.yml
- filename: voicepanel-studies-api-openapi.yml
  format: yaml
  label: Voicepanel Studies API
  slug: voicepanel-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicepanel/openapi/voicepanel-studies-api-openapi.yml
- filename: voicepanel-webhooks-api-openapi.yml
  format: yaml
  label: Voicepanel Webhooks API
  slug: voicepanel-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicepanel/openapi/voicepanel-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://app.voicepanel.co/api/docs
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Voicepanel Scopes
name_suffix: OAuth Scopes
note: REST API tokens have full access unless limited at creation; the two stimuli scopes restrict a token to those endpoints (any other endpoint returns 403). The four colon-scoped names are the OAuth scopes advertised for the MCP server.
oauth_evidence: true
overview: 'Voicepanel publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Voicepanel API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Voicepanel
provider_slug: voicepanel
schemes: []
scope_count: 6
scope_names:
- read:account
- read:studies
- write:studies
- read:responses
- stimuli:check_access
- stimuli:claim
scopes:
- description: ''
  flows: []
  scope: read:account
- description: ''
  flows: []
  scope: read:studies
- description: ''
  flows: []
  scope: write:studies
- description: ''
  flows: []
  scope: read:responses
- description: A token with the `stimuli:check_access` scope can call GET /api/v1/stimuli/{stimulus_id}/access.
  flows: []
  scope: stimuli:check_access
- description: A token with the `stimuli:claim` scope can call POST /api/v1/stimuli/{stimulus_id}/claim.
  flows: []
  scope: stimuli:claim
slug: voicepanel-scopes
source_filename: voicepanel-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Voicepanel scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://app.voicepanel.co/.well-known/oauth-authorization-server\ndocs: https://app.voicepanel.co/api/docs\nscopes:\n- name: read:account\n  surface: mcp-oauth\n  source: https://app.voicepanel.co/.well-known/oauth-protected-resource/api/v1/mcp\n- name: read:studies\n  surface: mcp-oauth\n  source: https://app.voicepanel.co/.well-known/oauth-protected-resource/api/v1/mcp\n- name: write:studies\n  surface: mcp-oauth\n  source: https://app.voicepanel.co/.well-known/oauth-protected-resource/api/v1/mcp\n- name: read:responses\n  surface: mcp-oauth\n  source: https://app.voicepanel.co/.well-known/oauth-protected-resource/api/v1/mcp\n- name: stimuli:check_access\n  surface: rest-api-token\n  description: A token with the `stimuli:check_access` scope can call GET /api/v1/stimuli/{stimulus_id}/access.\n  operations:\n  - checkStimulusAccess\n  source: https://app.voicepanel.co/openapi.json (info.description,\
  \ Token scopes)\n- name: stimuli:claim\n  surface: rest-api-token\n  description: A token with the `stimuli:claim` scope can call POST /api/v1/stimuli/{stimulus_id}/claim.\n  operations:\n  - claimStimulus\n  source: https://app.voicepanel.co/openapi.json (info.description, Token scopes)\nnote: REST API tokens have full access unless limited at creation; the two stimuli scopes restrict a token to those endpoints (any other endpoint returns 403). The four colon-scoped names are the OAuth scopes advertised for the MCP server.\n"
source_yaml_url: https://artifacts.apis.io/voicepanel/scopes/voicepanel-scopes.yml
summary_line: 6 scopes
tags:
- Company
- User Research
- Market Research
- Surveys
- Voice
- Artificial Intelligence
- MCP
- Webhook
token_bound: false
token_urls: []
---
