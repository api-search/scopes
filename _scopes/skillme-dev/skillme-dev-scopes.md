---
authorization_urls: []
description: ''
docs: https://skillme.dev/connect
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Skill Me Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Skill Me publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Skill Me API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Skill Me
provider_slug: skillme-dev
schemes: []
scope_count: 2
scope_names:
- mcp
- offline_access
scopes:
- description: Access to the Skill Me MCP connector (https://skillme.dev/api/mcp). Advertised in scopes_supported; the docs do not describe it further.
  flows: []
  scope: mcp
- description: Lets the client get refresh tokens (refresh_token grant advertised). Advertised in scopes_supported.
  flows: []
  scope: offline_access
slug: skillme-dev-scopes
source_filename: skillme-dev-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: https://skillme.dev/.well-known/oauth-protected-resource\ndocs: https://skillme.dev/connect\nscopes:\n- name: mcp\n  description: Access to the Skill Me MCP connector (https://skillme.dev/api/mcp). Advertised in scopes_supported; the docs do not describe it further.\n- name: offline_access\n  description: Lets the client get refresh tokens (refresh_token grant advertised). Advertised in scopes_supported.\n"
source_yaml_url: https://artifacts.apis.io/skillme-dev/scopes/skillme-dev-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Agent Skills
- MCP
- AI Agents
- Developer Tools
- Prompt Library
token_bound: false
token_urls: []
---
