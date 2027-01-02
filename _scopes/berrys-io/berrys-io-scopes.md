---
authorization_urls: []
description: ''
docs: https://berrys.io/auth.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Berrys AI Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Berrys AI publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Berrys AI API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Berrys AI
provider_slug: berrys-io
schemes: []
scope_count: 4
scope_names:
- mcp:read
- mcp:write
- poppy:read
- poppy:write
scopes:
- description: list Berrys projects, inspect canvas nodes and brand memory
  flows: []
  scope: mcp:read
- description: create or modify canvas workflows and queue generations (paid runs always require explicit user approval)
  flows: []
  scope: mcp:write
- description: read user project catalog
  flows: []
  scope: poppy:read
- description: initiate creative pipelines on behalf of the user
  flows: []
  scope: poppy:write
slug: berrys-io-scopes
source_filename: berrys-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://berrys.io/auth.md\n- https://berrys.io/.well-known/oauth-protected-resource\ndocs: https://berrys.io/auth.md\nscopes:\n- name: mcp:read\n  description: list Berrys projects, inspect canvas nodes and brand memory\n- name: mcp:write\n  description: create or modify canvas workflows and queue generations (paid runs always require explicit user approval)\n- name: poppy:read\n  description: read user project catalog\n- name: poppy:write\n  description: initiate creative pipelines on behalf of the user\n"
source_yaml_url: https://artifacts.apis.io/berrys-io/scopes/berrys-io-scopes.yml
summary_line: 4 scopes
tags:
- Artificial Intelligence
- Generative AI
- Image Generation
- Video Generation
- E-Commerce
- Marketing
- Creative Automation
- MCP
- Brand Management
token_bound: false
token_urls: []
---
