---
api_specs:
- filename: bezora-io-openapi-generated.yml
  format: yaml
  label: Bezora REST API
  slug: bezora-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bezora-io/openapi/_ae-authored/bezora-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://bezora.io/docs/api
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Bezora Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Bezora publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Bezora API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Bezora
provider_slug: bezora-io
schemes: []
scope_count: 3
scope_names:
- ads:read
- ads:write
- billing:read
scopes:
- description: Chat, estimate, jobs and assets (POST /agent/chat, POST /estimate, GET /generations/{jobId}, GET /assets, GET /webhooks)
  flows: []
  scope: ads:read
- description: Start generations and manage webhooks (POST /generations, POST /webhooks, POST /webhooks/{id}/test, DELETE /webhooks/{id})
  flows: []
  scope: ads:write
- description: The credit balance (GET /balance)
  flows: []
  scope: billing:read
slug: bezora-io-scopes
source_filename: bezora-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://bezora.io/docs/api\n- https://bezora.io/.well-known/oauth-protected-resource\n- https://bezora.io/.well-known/oauth-authorization-server\ndocs: https://bezora.io/docs/api\nscopes:\n- name: ads:read\n  description: Chat, estimate, jobs and assets (POST /agent/chat, POST /estimate, GET /generations/{jobId}, GET /assets, GET /webhooks)\n- name: ads:write\n  description: Start generations and manage webhooks (POST /generations, POST /webhooks, POST /webhooks/{id}/test, DELETE /webhooks/{id})\n- name: billing:read\n  description: The credit balance (GET /balance)\n"
source_yaml_url: https://artifacts.apis.io/bezora-io/scopes/bezora-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Artificial Intelligence
- Generative AI
- Image Generation
- Video Generation
- Advertising
- MCP
- Creative Tools
token_bound: false
token_urls: []
---
