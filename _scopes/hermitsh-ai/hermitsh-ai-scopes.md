---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: hermitsh Scopes
name_suffix: OAuth Scopes
note: One coarse scope per app; no finer-grained permission reference is published.
oauth_evidence: true
overview: 'hermitsh publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the hermitsh API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: hermitsh
provider_slug: hermitsh-ai
schemes: []
scope_count: 3
scope_names:
- shrimp
- mish
- quest
scopes:
- description: Access to the SHrimp connector (scopes_supported in authorization-server metadata).
  flows: []
  scope: shrimp
- description: Access to the Mese connector (scopes_supported in protected-resource metadata).
  flows: []
  scope: mish
- description: Access to the Hermit Quest connector (scopes_supported in authorization-server metadata).
  flows: []
  scope: quest
slug: hermitsh-ai-scopes
source_filename: hermitsh-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://shrimp.hermitsh.ai/.well-known/oauth-authorization-server\n- https://mese.hermitsh.ai/.well-known/oauth-protected-resource\n- https://quest.hermitsh.ai/.well-known/oauth-authorization-server\nscopes:\n- name: shrimp\n  server: https://shrimp.hermitsh.ai\n  description: Access to the SHrimp connector (scopes_supported in authorization-server metadata).\n- name: mish\n  server: https://mese.hermitsh.ai\n  description: Access to the Mese connector (scopes_supported in protected-resource metadata).\n- name: quest\n  server: https://quest.hermitsh.ai\n  description: Access to the Hermit Quest connector (scopes_supported in authorization-server metadata).\nnote: One coarse scope per app; no finer-grained permission reference is published.\n"
source_yaml_url: https://artifacts.apis.io/hermitsh-ai/scopes/hermitsh-ai-scopes.yml
summary_line: 3 scopes
tags:
- Company
- MCP
- Claude
- AI Agents
- Productivity
- Games
- Task Management
- Surveys
token_bound: false
token_urls: []
---
