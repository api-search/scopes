---
api_specs:
- filename: mynth-io-account-api-openapi.yml
  format: yaml
  label: Mynth Account API
  slug: mynth-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-account-api-openapi.yml
- filename: mynth-io-api-keys-api-openapi.yml
  format: yaml
  label: Mynth API Keys API
  slug: mynth-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-api-keys-api-openapi.yml
- filename: mynth-io-destinations-api-openapi.yml
  format: yaml
  label: Mynth Destinations API
  slug: mynth-io-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-destinations-api-openapi.yml
- filename: mynth-io-image-api-openapi.yml
  format: yaml
  label: Mynth Image API
  slug: mynth-io-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-image-api-openapi.yml
- filename: mynth-io-models-api-openapi.yml
  format: yaml
  label: Mynth Models API
  slug: mynth-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-models-api-openapi.yml
- filename: mynth-io-system-api-openapi.yml
  format: yaml
  label: Mynth System API
  slug: mynth-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-system-api-openapi.yml
- filename: mynth-io-tasks-api-openapi.yml
  format: yaml
  label: Mynth Tasks API
  slug: mynth-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-tasks-api-openapi.yml
- filename: mynth-io-video-api-openapi.yml
  format: yaml
  label: Mynth Video API
  slug: mynth-io-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-video-api-openapi.yml
- filename: mynth-io-webhooks-api-openapi.yml
  format: yaml
  label: Mynth Webhooks API
  slug: mynth-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://mynth.io/docs/api-reference/authentication.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Mynth Scopes
name_suffix: OAuth Scopes
note: OAuth sessions pass every scope check. An API key asking for manage or keys when creating a key gets 403 scope_escalation. GET /models and GET /health are public.
oauth_evidence: true
overview: 'Mynth publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Mynth API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Mynth
provider_slug: mynth-io
schemes: []
scope_count: 7
scope_names:
- generate
- manage
- keys
- openid
- profile
- email
- offline_access
scopes:
- description: POST /image/*, POST /video/* (including estimate and upload), GET /tasks and task reads
  flows: []
  scope: generate
- description: /webhooks, /destinations, GET /balance
  flows: []
  scope: manage
- description: /api-keys
  flows: []
  scope: keys
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: profile
- description: ''
  flows: []
  scope: email
- description: ''
  flows: []
  scope: offline_access
slug: mynth-io-scopes
source_filename: mynth-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Mynth scopes\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://mynth.io/docs/api-reference/authentication.md\ndocs: https://mynth.io/docs/api-reference/authentication.md\nscopes:\n- name: generate\n  description: POST /image/*, POST /video/* (including estimate and upload), GET /tasks and task reads\n  kind: api-key\n- name: manage\n  description: /webhooks, /destinations, GET /balance\n  kind: api-key\n- name: keys\n  description: /api-keys\n  kind: api-key\n- name: openid\n  kind: oauth\n  source: https://api.mynth.io/.well-known/oauth-protected-resource\n- name: profile\n  kind: oauth\n  source: https://api.mynth.io/.well-known/oauth-protected-resource\n- name: email\n  kind: oauth\n  source: https://api.mynth.io/.well-known/oauth-protected-resource\n- name: offline_access\n  kind: oauth\n  source: https://api.mynth.io/.well-known/oauth-protected-resource\nnote: OAuth sessions pass every scope check. An API key asking for manage or keys when creating a key\
  \ gets 403 scope_escalation. GET /models and GET /health are public.\n"
source_yaml_url: https://artifacts.apis.io/mynth-io/scopes/mynth-io-scopes.yml
summary_line: 7 scopes
tags:
- Company
- Artificial Intelligence
- Image Generation
- Video Generation
- Generative Media
- MCP
- Webhook
token_bound: false
token_urls: []
---
