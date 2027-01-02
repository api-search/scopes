---
authorization_urls: []
description: ''
docs: https://www.vexoai.com/docs
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Vexo Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Vexo publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Vexo API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Vexo
provider_slug: vexo
schemes: []
scope_count: 2
scope_names:
- vexo:read
- vexo:apps
scopes:
- description: Read the signed-in person's Vexo memory through the tools below. Nothing else.
  flows: []
  scope: vexo:read
- description: ''
  flows: []
  scope: vexo:apps
slug: vexo-scopes
source_filename: vexo-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.vexoai.com/docs\n- https://api.vexoai.com/.well-known/oauth-authorization-server\ndocs: https://www.vexoai.com/docs\nscopes:\n- name: vexo:read\n  description: Read the signed-in person's Vexo memory through the tools below. Nothing else.\n  documented: true\n- name: vexo:apps\n  description: null\n  documented: false\n  note: Advertised in scopes_supported of the authorization-server and protected-resource metadata and in the WWW-Authenticate challenge; not described in the developer docs.\n"
source_yaml_url: https://artifacts.apis.io/vexo/scopes/vexo-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Wearables
- AI Assistant
- Memory
- MCP
- Conversation Intelligence
- OAuth
token_bound: false
token_urls: []
---
