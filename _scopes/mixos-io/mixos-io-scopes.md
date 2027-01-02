---
authorization_urls: []
description: ''
docs: https://www.mixos.io/claude
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Mixos Scopes
name_suffix: OAuth Scopes
note: Scope names are verbatim from scopes_supported in the provider's protected-resource and authorization-server metadata. Descriptions are the consent-screen lines published on /claude, matched to scopes by name; the provider does not print the scope string beside each line.
oauth_evidence: true
overview: 'Mixos publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Mixos API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Mixos
provider_slug: mixos-io
schemes: []
scope_count: 5
scope_names:
- studio:read
- studio:write
- studio:generate
- profile:read
- offline_access
scopes:
- description: See your Studio projects and scenes, and read their contents
  flows: []
  scope: studio:read
- description: Create and change scenes in your Studio library
  flows: []
  scope: studio:write
- description: Generate materials, images, video and 3D models with AI — this spends your Mixos AI credits
  flows: []
  scope: studio:generate
- description: See your plan, credit balance and storage use
  flows: []
  scope: profile:read
- description: Refresh tokens (standard OAuth scope; listed in scopes_supported).
  flows: []
  scope: offline_access
slug: mixos-io-scopes
source_filename: mixos-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://www.mixos.io/.well-known/oauth-protected-resource\n- https://www.mixos.io/.well-known/oauth-authorization-server\n- https://www.mixos.io/claude\ndocs: https://www.mixos.io/claude\nresource: https://www.mixos.io/api/mcp\nnote: >-\n  Scope names are verbatim from scopes_supported in the provider's protected-resource and authorization-server\n  metadata. Descriptions are the consent-screen lines published on /claude, matched to scopes by name; the\n  provider does not print the scope string beside each line.\nscopes:\n- {name: studio:read, description: 'See your Studio projects and scenes, and read their contents'}\n- {name: studio:write, description: 'Create and change scenes in your Studio library'}\n- {name: studio:generate, description: 'Generate materials, images, video and 3D models with AI — this spends your Mixos AI credits'}\n- {name: profile:read, description: 'See your plan, credit balance and storage use'}\n\
  - {name: offline_access, description: 'Refresh tokens (standard OAuth scope; listed in scopes_supported).'}\n"
source_yaml_url: https://artifacts.apis.io/mixos-io/scopes/mixos-io-scopes.yml
summary_line: 5 scopes
tags:
- Company
- 3D Modeling
- Animation
- Texturing
- MCP
- Creative Tools
- Generative AI
- OAuth
token_bound: false
token_urls: []
---
