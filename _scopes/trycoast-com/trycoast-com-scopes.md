---
api_specs:
- filename: trycoast-com-openapi-generated.yml
  format: yaml
  label: Coast API
  slug: coast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trycoast-com/openapi/_ae-authored/trycoast-com-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://docs.coast.io/api-reference/authentication#scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Coast Scopes
name_suffix: OAuth Scopes
note: 'Each endpoint names its required scope on its docs page and as x-required-scope in the (key-gated) OpenAPI document. A key without the scope fails with 403 insufficient_scope and WWW-Authenticate: Bearer error="insufficient_scope", scope="write".'
oauth_evidence: true
overview: 'Coast publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Coast API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Coast
provider_slug: trycoast-com
schemes: []
scope_count: 6
scope_names:
- read
- write
- openid
- profile
- email
- offline_access
scopes:
- description: 'Every endpoint that only reads: lists, gets, analytics, and the Builder API''s inspect, catalog and context reads'
  flows: []
  scope: read
- description: 'Every endpoint, reads included: creating and changing templates, demos, labels, comments, modules and knowledge, accepting proposals, publishing, and starting and canceling runs'
  flows: []
  scope: write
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
slug: trycoast-com-scopes
source_filename: trycoast-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Coast scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://docs.coast.io/api-reference/authentication\n- https://api.coast.io/.well-known/oauth-authorization-server\ndocs: https://docs.coast.io/api-reference/authentication#scopes\nscopes:\n- name: read\n  applies_to: API key\n  description: 'Every endpoint that only reads: lists, gets, analytics, and the Builder API''s inspect, catalog and context reads'\n- name: write\n  applies_to: API key\n  description: 'Every endpoint, reads included: creating and changing templates, demos, labels, comments, modules and knowledge, accepting proposals, publishing, and starting and canceling runs'\n- name: openid\n  applies_to: MCP OAuth (auth.coast.io scopes_supported)\n- name: profile\n  applies_to: MCP OAuth (auth.coast.io scopes_supported)\n- name: email\n  applies_to: MCP OAuth (auth.coast.io scopes_supported)\n- name: offline_access\n  applies_to: MCP OAuth (auth.coast.io scopes_supported)\nnote: 'Each endpoint\
  \ names its required scope on its docs page and as x-required-scope in the (key-gated) OpenAPI document. A key without the scope fails with 403 insufficient_scope and WWW-Authenticate: Bearer error=\"insufficient_scope\", scope=\"write\".'\n"
source_yaml_url: https://artifacts.apis.io/trycoast-com/scopes/trycoast-com-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Demos
- Sales Enablement
- Developer Tools
- MCP
- AI Agents
- API Demos
token_bound: false
token_urls: []
---
