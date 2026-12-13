---
api_specs:
- filename: celesto-ai-agentor-openapi-generated.yml
  format: yaml
  label: Celesto AI agentor API
  slug: agentor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celesto-ai/openapi/_ae-authored/celesto-ai-agentor-openapi-generated.yml
- filename: celesto-ai-celesto-openapi-generated.yml
  format: yaml
  label: Celesto AI celesto API
  slug: celesto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celesto-ai/openapi/_ae-authored/celesto-ai-celesto-openapi-generated.yml
- filename: celesto-ai-core-openapi-generated.yml
  format: yaml
  label: Celesto AI core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celesto-ai/openapi/_ae-authored/celesto-ai-core-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://celesto.ai/docs/cloud/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Celesto AI Scopes
name_suffix: OAuth Scopes
note: Scopes are used by OAuth connections and scoped API keys; the OpenAPI declares none.
oauth_evidence: true
overview: 'Celesto AI publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Celesto AI API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Celesto AI
provider_slug: celesto-ai
schemes: []
scope_count: 3
scope_names:
- computers:read
- computers:exec
- computers:admin
scopes:
- description: List computers, inspect a computer, and list public ports.
  flows: []
  scope: computers:read
- description: Create, start, and stop computers; run commands; publish and unpublish ports.
  flows: []
  scope: computers:exec
- description: Delete computers. Required for automatic cleanup with `with CloudComputer()`.
  flows: []
  scope: computers:admin
slug: celesto-ai-scopes
source_filename: celesto-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-03'\nmethod: searched\nsource: https://celesto.ai/docs/cloud/mcp-server\ndocs: https://celesto.ai/docs/cloud/authentication\nnote: Scopes are used by OAuth connections and scoped API keys; the OpenAPI declares none.\nscopes:\n- name: computers:read\n  description: List computers, inspect a computer, and list public ports.\n- name: computers:exec\n  description: Create, start, and stop computers; run commands; publish and unpublish ports.\n- name: computers:admin\n  description: Delete computers. Required for automatic cleanup with `with CloudComputer()`.\n"
source_yaml_url: https://artifacts.apis.io/celesto-ai/scopes/celesto-ai-scopes.yml
summary_line: 3 scopes
tags:
- Artificial Intelligence
- CI
- Runners
- Cloud
- Automation
- Company
token_bound: false
token_urls: []
---
