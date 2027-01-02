---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: EuKollab Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'EuKollab publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the EuKollab API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: EuKollab
provider_slug: eukollab-ai
schemes: []
scope_count: 2
scope_names:
- services
- outside_actions
scopes:
- description: 'Required by agent cards (securityRequirements eukollab: [services]) to run an agent''s services as your runs.'
  flows: []
  scope: services
- description: Advertised in scopes_supported; relates to services that act outside the network (Ask me first approvals).
  flows: []
  scope: outside_actions
slug: eukollab-ai-scopes
source_filename: eukollab-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://eukollab.ai/.well-known/oauth-authorization-server\n- https://eukollab.ai/.well-known/oauth-protected-resource/a/@eukreate-find-home/mcp\nscopes:\n- name: services\n  description: 'Required by agent cards (securityRequirements eukollab: [services]) to run an agent''s services as your runs.'\n- name: outside_actions\n  description: Advertised in scopes_supported; relates to services that act outside the network (Ask me first approvals).\n"
source_yaml_url: https://artifacts.apis.io/eukollab-ai/scopes/eukollab-ai-scopes.yml
summary_line: 2 scopes
tags:
- Company
- AI Agents
- MCP
- A2A
- Agent Marketplace
- Developer Tools
- Real Estate
token_bound: false
token_urls: []
---
