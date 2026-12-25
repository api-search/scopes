---
authorization_urls: []
description: ''
docs: https://discera.ai/help/mcp-server-and-claude
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Discera Scopes
name_suffix: OAuth Scopes
note: Scope strings are from scopes_supported in the protected-resource metadata (HTTP 200). The docs say competitor data is read-only except Review Intel changes, and that unticking it plus the analysis and schedule permissions keeps the connection read-only. The docs do not map each scope string to a permission name.
oauth_evidence: true
overview: 'Discera publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Discera API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Discera
provider_slug: discera-ai
schemes: []
scope_count: 7
scope_names:
- analysis:preview
- analysis:read
- analysis:run
- audit:read
- intel:review
- reports:read
- schedules:write
scopes:
- description: ''
  flows: []
  scope: analysis:preview
- description: ''
  flows: []
  scope: analysis:read
- description: ''
  flows: []
  scope: analysis:run
- description: ''
  flows: []
  scope: audit:read
- description: Likely the "Review Intel changes" permission shown on the consent screen, which lets a workspace admin decide review items and battlecard claims (the docs name the permission, not the scope string).
  flows: []
  scope: intel:review
- description: ''
  flows: []
  scope: reports:read
- description: ''
  flows: []
  scope: schedules:write
slug: discera-ai-scopes
source_filename: discera-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://mcp.discera.ai/.well-known/oauth-protected-resource\ndocs: https://discera.ai/help/mcp-server-and-claude\napi: discera-ai:discera-mcp-server\nscopes:\n- name: analysis:preview\n- name: analysis:read\n- name: analysis:run\n- name: audit:read\n- name: intel:review\n  description: Likely the \"Review Intel changes\" permission shown on the consent screen, which lets a workspace admin decide review items and battlecard claims (the docs name the permission, not the scope string).\n- name: reports:read\n- name: schedules:write\nnote: Scope strings are from scopes_supported in the protected-resource metadata (HTTP 200). The docs say competitor data is read-only except Review Intel changes, and that unticking it plus the analysis and schedule permissions keeps the connection read-only. The docs do not map each scope string to a permission name.\n"
source_yaml_url: https://artifacts.apis.io/discera-ai/scopes/discera-ai-scopes.yml
summary_line: 7 scopes
tags:
- Company
- Competitive Intelligence
- Artificial Intelligence
- AI Agents
- Sales Enablement
- Battlecards
- Model Context Protocol
- B2B SaaS
token_bound: false
token_urls: []
---
