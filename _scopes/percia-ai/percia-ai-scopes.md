---
api_specs:
- filename: percia-ai-openapi.yml
  format: yaml
  label: Percia API
  slug: percia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/percia-ai/openapi/percia-ai-openapi.yml
authorization_urls:
- /api/auth/oauth2/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Percia Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Percia publishes 12 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Percia API on a user''s behalf.


  Tokens are issued from /api/auth/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Percia
provider_slug: percia-ai
schemes:
- description: OAuth 2.1 authorization code with PKCE (S256) and dynamic client registration. An access token is accepted wherever a key is, with the same scopes (`security` lists them under `bearerAuth`).
  flows:
  - authorizationUrl: /api/auth/oauth2/authorize
    flow: authorizationCode
    tokenUrl: /api/auth/oauth2/token
  name: oauth2
  source: openapi/percia-ai-openapi.yml
scope_count: 12
scope_names:
- cameras:read
- cameras:write
- context:write
- devices:write
- events:read
- hooks:write
- integrations:read
- integrations:write
- signals:write
- watches:delete
- watches:read
- watches:write
scopes:
- description: List cameras (paired phones, tablets and computers, and push cameras). Each has deviceKind.
  flows:
  - authorizationCode
  scope: cameras:read
- description: Add and remove cameras (phone, tablet, computer, push); creates pairing links.
  flows:
  - authorizationCode
  scope: cameras:write
- description: Write a site's context (calibration, facts, signal declarations). Opt-in; advanced features.
  flows:
  - authorizationCode
  scope: context:write
- description: Register or remove the Percia Camera app's push device.
  flows:
  - authorizationCode
  scope: devices:write
- description: Read events (also the account-wide feed), keyframe images and metrics.
  flows:
  - authorizationCode
  scope: events:read
- description: 'Register, list, test and remove REST hooks. Opt-in: never part of an existing key or grant.'
  flows:
  - authorizationCode
  scope: hooks:write
- description: List connected alert destinations.
  flows:
  - authorizationCode
  scope: integrations:read
- description: Ask for a connect link, change defaults, disconnect.
  flows:
  - authorizationCode
  scope: integrations:write
- description: Send timed machine signals for a camera or site. Opt-in; advanced features.
  flows:
  - authorizationCode
  scope: signals:write
- description: Delete watches, sites, agents, cameras and connections, rotate secrets, clear site memory.
  flows:
  - authorizationCode
  scope: watches:delete
- description: List and read watches, agents, sites, usage and plan.
  flows:
  - authorizationCode
  scope: watches:read
- description: Create, change, pause and resume watches, agents and sites.
  flows:
  - authorizationCode
  scope: watches:write
slug: percia-ai-scopes
source_filename: percia-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/percia-ai-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/percia-ai-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: /api/auth/oauth2/authorize\n    tokenUrl: /api/auth/oauth2/token\n  description: OAuth 2.1 authorization code with PKCE (S256) and dynamic client registration.\n    An access token is accepted wherever a key is, with the same scopes (`security` lists them\n    under `bearerAuth`).\nscopes:\n- scope: cameras:read\n  description: List cameras (paired phones, tablets and computers, and push cameras). Each has\n    deviceKind.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/percia-ai-openapi.yml\n- scope: cameras:write\n  description: Add and remove cameras (phone, tablet, computer, push); creates pairing links.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/percia-ai-openapi.yml\n- scope: context:write\n  description: Write a site's context (calibration,\
  \ facts, signal declarations). Opt-in; advanced\n    features.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/percia-ai-openapi.yml\n- scope: devices:write\n  description: Register or remove the Percia Camera app's push device.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/percia-ai-openapi.yml\n- scope: events:read\n  description: Read events (also the account-wide feed), keyframe images and metrics.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/percia-ai-openapi.yml\n- scope: hooks:write\n  description: 'Register, list, test and remove REST hooks. Opt-in: never part of an existing\n    key or grant.'\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/percia-ai-openapi.yml\n- scope: integrations:read\n  description: List connected alert destinations.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/percia-ai-openapi.yml\n- scope: integrations:write\n  description: Ask for a connect link, change defaults, disconnect.\n  flows:\n  - authorizationCode\n\
  \  sources:\n  - openapi/percia-ai-openapi.yml\n- scope: signals:write\n  description: Send timed machine signals for a camera or site. Opt-in; advanced features.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/percia-ai-openapi.yml\n- scope: watches:delete\n  description: Delete watches, sites, agents, cameras and connections, rotate secrets, clear\n    site memory.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/percia-ai-openapi.yml\n- scope: watches:read\n  description: List and read watches, agents, sites, usage and plan.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/percia-ai-openapi.yml\n- scope: watches:write\n  description: Create, change, pause and resume watches, agents and sites.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/percia-ai-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/percia-ai/scopes/percia-ai-scopes.yml
summary_line: 12 scopes · authorizationCode
tags:
- Company
- Computer Vision
- Camera
- Video Monitoring
- AI Agents
- Webhook
- MCP
token_bound: false
token_urls:
- /api/auth/oauth2/token
---
