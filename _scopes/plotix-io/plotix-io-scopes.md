---
authorization_urls: []
description: ''
docs: https://plotix.io/docs
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Plotix Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Plotix publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Plotix API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Plotix
provider_slug: plotix-io
schemes: []
scope_count: 2
scope_names:
- mcp
- editor
scopes:
- description: Scope required by the MCP resource https://plotix.io/mcp (scopes_supported in the protected-resource metadata and the WWW-Authenticate challenge).
  flows: []
  scope: mcp
- description: Listed in the authorization server scopes_supported; its meaning is not documented.
  flows: []
  scope: editor
slug: plotix-io-scopes
source_filename: plotix-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://plotix.io/.well-known/oauth-authorization-server\n- https://plotix.io/.well-known/oauth-protected-resource\ndocs: https://plotix.io/docs\nscopes:\n- name: mcp\n  description: Scope required by the MCP resource https://plotix.io/mcp (scopes_supported in the protected-resource metadata and the WWW-Authenticate challenge).\n- name: editor\n  description: Listed in the authorization server scopes_supported; its meaning is not documented.\n"
source_yaml_url: https://artifacts.apis.io/plotix-io/scopes/plotix-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Diagramming
- Architecture Diagrams
- MCP
- AI Agents
- Developer Tools
- Software Architecture
- Mermaid
token_bound: false
token_urls: []
---
