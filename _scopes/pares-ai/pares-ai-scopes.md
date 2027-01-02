---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: PARES AI Scopes
name_suffix: OAuth Scopes
note: Scopes are as advertised by clerk.pares.ai metadata; the MCP protected-resource document lists only "profile". No scope documentation is published.
oauth_evidence: true
overview: 'PARES AI publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the PARES AI API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: PARES AI
provider_slug: pares-ai
schemes: []
scope_count: 7
scope_names:
- openid
- profile
- email
- public_metadata
- private_metadata
- offline_access
- user:org:read
scopes:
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
  scope: public_metadata
- description: ''
  flows: []
  scope: private_metadata
- description: ''
  flows: []
  scope: offline_access
- description: ''
  flows: []
  scope: user:org:read
slug: pares-ai-scopes
source_filename: pares-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource:\n- https://www.pares.ai/.well-known/oauth-protected-resource/mcp\n- https://clerk.pares.ai/.well-known/oauth-authorization-server\nscopes:\n- name: openid\n  source: authorization-server scopes_supported\n  required_by_mcp: false\n- name: profile\n  source: authorization-server scopes_supported\n  required_by_mcp: true\n- name: email\n  source: authorization-server scopes_supported\n  required_by_mcp: false\n- name: public_metadata\n  source: authorization-server scopes_supported\n  required_by_mcp: false\n- name: private_metadata\n  source: authorization-server scopes_supported\n  required_by_mcp: false\n- name: offline_access\n  source: authorization-server scopes_supported\n  required_by_mcp: false\n- name: user:org:read\n  source: authorization-server scopes_supported\n  required_by_mcp: false\ndocs: null\nnote: Scopes are as advertised by clerk.pares.ai metadata; the MCP protected-resource\n  document lists only \"profile\"\
  . No scope documentation is published.\n"
source_yaml_url: https://artifacts.apis.io/pares-ai/scopes/pares-ai-scopes.yml
summary_line: 7 scopes
tags:
- Company
- Commercial Real Estate
- Property Management
- Underwriting
- Real Estate
- PropTech
- Artificial Intelligence
- MCP
token_bound: false
token_urls: []
---
