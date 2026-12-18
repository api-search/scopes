---
authorization_urls: []
description: ''
docs: https://dalus.io/changelog/2026-08-15
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Dalus Scopes
name_suffix: OAuth Scopes
note: Scope names are from the served protected-resource metadata; Dalus publishes no scope reference page.
oauth_evidence: true
overview: 'Dalus publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Dalus API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Dalus
provider_slug: dalus
schemes: []
scope_count: 6
scope_names:
- openid
- profile
- email
- offline_access
- mcp:read
- mcp:write
scopes:
- description: OpenID Connect sign-in (listed in scopes_supported).
  flows: []
  scope: openid
- description: Basic profile claims (listed in scopes_supported).
  flows: []
  scope: profile
- description: Email claim (listed in scopes_supported).
  flows: []
  scope: email
- description: Refresh tokens (listed in scopes_supported).
  flows: []
  scope: offline_access
- description: Read access to the user's Dalus models through the MCP Connector (listed in scopes_supported; no published description).
  flows: []
  scope: mcp:read
- description: Write access to Dalus models through the MCP Connector (listed in scopes_supported; the changelog says writes to a protected main branch are refused).
  flows: []
  scope: mcp:write
slug: dalus-scopes
source_filename: dalus-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: https://app.dalus.io/.well-known/oauth-protected-resource\ndocs: https://dalus.io/changelog/2026-08-15\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (listed in scopes_supported).\n- name: profile\n  description: Basic profile claims (listed in scopes_supported).\n- name: email\n  description: Email claim (listed in scopes_supported).\n- name: offline_access\n  description: Refresh tokens (listed in scopes_supported).\n- name: mcp:read\n  description: Read access to the user's Dalus models through the MCP Connector (listed in scopes_supported;\n    no published description).\n- name: mcp:write\n  description: Write access to Dalus models through the MCP Connector (listed in scopes_supported; the\n    changelog says writes to a protected main branch are refused).\nnote: Scope names are from the served protected-resource metadata; Dalus publishes no scope reference page.\n"
source_yaml_url: https://artifacts.apis.io/dalus/scopes/dalus-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Model-Based Systems Engineering
- MBSE
- Systems Engineering
- Requirements Management
- Aerospace
- Defense
- Artificial Intelligence
token_bound: false
token_urls: []
---
