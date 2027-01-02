---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Clutch Security Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Clutch Security publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Clutch Security API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Clutch Security
provider_slug: clutch-security
schemes: []
scope_count: 3
scope_names:
- mcp:viewer
- mcp:admin
- offline_access
scopes:
- description: Listed in scopes_supported of the Clutch Security MCP Server protected-resource and authorization-server metadata (read-only access implied by the name; no description is published).
  flows: []
  scope: mcp:viewer
- description: Listed in scopes_supported of the Clutch Security MCP Server protected-resource and authorization-server metadata (no description is published).
  flows: []
  scope: mcp:admin
- description: Listed in the authorization-server scopes_supported; requests a refresh token.
  flows: []
  scope: offline_access
slug: clutch-security-scopes
source_filename: clutch-security-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource:\n- https://app.clutch.security/.well-known/oauth-protected-resource\n- https://auth.app.clutch.security/v1/apps/P2hV13Bo9KQT6fTxu5m4KDiIpMBj/.well-known/oauth-authorization-server\nscopes:\n- name: mcp:viewer\n  description: Listed in scopes_supported of the Clutch Security MCP Server protected-resource and authorization-server metadata\n    (read-only access implied by the name; no description is published).\n- name: mcp:admin\n  description: Listed in scopes_supported of the Clutch Security MCP Server protected-resource and authorization-server metadata\n    (no description is published).\n- name: offline_access\n  description: Listed in the authorization-server scopes_supported; requests a refresh token.\n"
source_yaml_url: https://artifacts.apis.io/clutch-security/scopes/clutch-security-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Security
- Identity
- Non-Human Identity
- AI Agents
- Secrets Management
- MCP
token_bound: false
token_urls: []
---
