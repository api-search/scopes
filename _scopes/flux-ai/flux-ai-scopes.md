---
authorization_urls: []
description: ''
docs: https://docs.flux.ai/account/flux-mcp-server.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Flux Scopes
name_suffix: OAuth Scopes
note: 'Flux documents permissions granted to an API key (and an organization selection for both OAuth and API keys), not named OAuth scope strings. The permission names below are the docs'' wording; no scope identifiers are published. Quote: "Grant project read access to read project data, project write access for supported direct writes, and agent access to ask Flux to complete design work."'
oauth_evidence: true
overview: 'Flux publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Flux API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Flux
provider_slug: flux-ai
schemes: []
scope_count: 3
scope_names:
- project read access
- project write access
- agent access
scopes:
- description: Read project data.
  flows: []
  scope: project read access
- description: Supported direct writes (direct-control server net edits).
  flows: []
  scope: project write access
- description: Ask Flux to complete design work (agent threads; uses ACUs).
  flows: []
  scope: agent access
slug: flux-ai-scopes
source_filename: flux-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.flux.ai/account/flux-mcp-server.md\ndocs: https://docs.flux.ai/account/flux-mcp-server.md\nnote: >-\n  Flux documents permissions granted to an API key (and an organization selection for both OAuth and API keys), not\n  named OAuth scope strings. The permission names below are the docs' wording; no scope identifiers are published.\n  Quote: \"Grant project read access to read project data, project write access for supported direct writes, and agent\n  access to ask Flux to complete design work.\"\nscopes:\n- name: project read access\n  description: Read project data.\n  identifier: null\n- name: project write access\n  description: Supported direct writes (direct-control server net edits).\n  identifier: null\n- name: agent access\n  description: Ask Flux to complete design work (agent threads; uses ACUs).\n  identifier: null\n"
source_yaml_url: https://artifacts.apis.io/flux-ai/scopes/flux-ai-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Electronics Design
- PCB Design
- Hardware Engineering
- Artificial Intelligence
- CAD
- MCP
token_bound: false
token_urls: []
---
