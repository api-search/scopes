---
authorization_urls: []
description: ''
docs: https://holonlabs.ai/docs/configure-authorization/index.md
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Holon Labs Scopes
name_suffix: OAuth Scopes
note: Apps also declare their own scopes in code and enforce them with access rules (holon access set); those are per-installation and not enumerable publicly.
oauth_evidence: true
overview: 'Holon Labs publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Holon Labs API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Holon Labs
provider_slug: holonlabs-ai
schemes: []
scope_count: 6
scope_names:
- email
- profile
- system:dev:read
- system:dev:write
- system:prod:read
- system:prod:write
scopes:
- description: ''
  flows: []
  scope: email
- description: ''
  flows: []
  scope: profile
- description: ''
  flows: []
  scope: system:dev:read
- description: ''
  flows: []
  scope: system:dev:write
- description: ''
  flows: []
  scope: system:prod:read
- description: ''
  flows: []
  scope: system:prod:write
slug: holonlabs-ai-scopes
source_filename: holonlabs-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://console.holonlabs.ai/.well-known/oauth-protected-resource (scopes_supported); https://holonlabs.ai/.well-known/oauth-protected-resource\ndocs: https://holonlabs.ai/docs/configure-authorization/index.md\nscopes:\n- name: email\n  resource: https://console.holonlabs.ai\n- name: profile\n  resource: https://console.holonlabs.ai\n- name: system:dev:read\n  resource: https://console.holonlabs.ai\n- name: system:dev:write\n  resource: https://console.holonlabs.ai\n- name: system:prod:read\n  resource: https://console.holonlabs.ai\n- name: system:prod:write\n  resource: https://console.holonlabs.ai\nnote: Apps also declare their own scopes in code and enforce them with access rules (holon access set); those are per-installation and not enumerable publicly.\n"
source_yaml_url: https://artifacts.apis.io/holonlabs-ai/scopes/holonlabs-ai-scopes.yml
summary_line: 6 scopes
tags:
- Company
- MCP
- AI Agents
- Agentic Apps
- Developer Tools
- Agent Readiness
- Open Source
- Platform
token_bound: false
token_urls: []
---
