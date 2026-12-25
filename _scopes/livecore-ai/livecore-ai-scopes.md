---
api_specs:
- filename: livecore-ai-misc-api-openapi.yml
  format: yaml
  label: Levea Misc API
  slug: livecore-ai-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livecore-ai/openapi/livecore-ai-misc-api-openapi.yml
authorization_urls: []
description: ''
docs: https://dev.livecore.ai/llms-full.txt
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Levea Scopes
name_suffix: OAuth Scopes
note: The scope list was read from the published RFC 8414 and RFC 9728 metadata documents (HTTP 200, GET only).
oauth_evidence: true
overview: 'Levea publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Levea API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Levea
provider_slug: livecore-ai
schemes: []
scope_count: 2
scope_names:
- levea
- levea:read
scopes:
- description: The scope the docs tell clients to request for the hosted MCP server ("OAuth 2.1 Scope - levea"). It covers listing tools and running video edits.
  flows: []
  scope: levea
- description: Listed in scopes_supported by both the authorization-server and protected-resource metadata. The docs do not describe it.
  flows: []
  scope: levea:read
slug: livecore-ai-scopes
source_filename: livecore-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://api.livecore.ai/.well-known/oauth-authorization-server\ndocs: https://dev.livecore.ai/llms-full.txt\nname: Levea OAuth scopes\nscopes:\n- name: levea\n  description: The scope the docs tell clients to request for the hosted MCP server (\"OAuth 2.1 Scope - levea\"). It covers listing tools and running video edits.\n- name: levea:read\n  description: Listed in scopes_supported by both the authorization-server and protected-resource metadata. The docs do not describe it.\nnote: The scope list was read from the published RFC 8414 and RFC 9728 metadata documents (HTTP 200, GET only).\n"
source_yaml_url: https://artifacts.apis.io/livecore-ai/scopes/livecore-ai-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Video Editing
- Artificial Intelligence
- AI Agents
- MCP
- Captions
- Media
- OAuth
token_bound: false
token_urls: []
---
