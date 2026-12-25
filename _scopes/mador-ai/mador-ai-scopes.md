---
api_specs:
- filename: mador-ai-openapi-generated.yml
  format: yaml
  label: Mador Data API
  slug: mador-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mador-ai/openapi/_ae-authored/mador-ai-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://mador.ai/en/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Mador Scopes
name_suffix: OAuth Scopes
note: The only scope in scopes_supported of the protected-resource metadata (HTTP 200, 2026-12-24). The Data API uses mdr_ bearer keys, not OAuth scopes.
oauth_evidence: true
overview: 'Mador publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Mador API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Mador
provider_slug: mador-ai
schemes: []
scope_count: 1
scope_names:
- mador:read
scopes:
- description: Read-only access to the signed-in account's projects, measurements, competitors, questions, pages, sources and to-dos. The docs state the connector "can only read, it changes nothing."
  flows: []
  scope: mador:read
slug: mador-ai-scopes
source_filename: mador-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://mador.ai/.well-known/oauth-protected-resource\ndocs: https://mador.ai/en/mcp\nname: Mador OAuth scopes\nscopes:\n- name: mador:read\n  surface: MCP connector https://mador.ai/api/mcp\n  description: Read-only access to the signed-in account's projects, measurements, competitors, questions, pages, sources and to-dos. The docs state the connector \"can only read, it changes nothing.\"\nnote: The only scope in scopes_supported of the protected-resource metadata (HTTP 200, 2026-12-24). The Data API uses mdr_ bearer keys, not OAuth scopes.\n"
source_yaml_url: https://artifacts.apis.io/mador-ai/scopes/mador-ai-scopes.yml
summary_line: 1 scope
tags:
- Company
- AI Visibility
- Generative Engine Optimization
- Local Business
- Marketing
- AI Agents
- MCP
- WordPress
token_bound: false
token_urls: []
---
