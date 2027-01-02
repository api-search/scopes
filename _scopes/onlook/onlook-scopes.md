---
authorization_urls: []
description: ''
docs: https://docs.onlook.com/setup/cloud-connectors.md
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Onlook Scopes
name_suffix: OAuth Scopes
note: Only standard OIDC scopes are advertised; no product-specific permission scopes are published.
oauth_evidence: true
overview: 'Onlook publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Onlook API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Onlook
provider_slug: onlook
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in (advertised in scopes_supported).
  flows: []
  scope: openid
- description: Basic profile claims (advertised in scopes_supported).
  flows: []
  scope: profile
- description: Email claim (advertised in scopes_supported).
  flows: []
  scope: email
- description: Refresh tokens (advertised in scopes_supported).
  flows: []
  scope: offline_access
slug: onlook-scopes
source_filename: onlook-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource:\n- https://mcp.onlook.com/.well-known/oauth-protected-resource/mcp\n- https://auth.onlook.com/.well-known/oauth-authorization-server\ndocs: https://docs.onlook.com/setup/cloud-connectors.md\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (advertised in scopes_supported).\n- name: profile\n  description: Basic profile claims (advertised in scopes_supported).\n- name: email\n  description: Email claim (advertised in scopes_supported).\n- name: offline_access\n  description: Refresh tokens (advertised in scopes_supported).\nnote: Only standard OIDC scopes are advertised; no product-specific permission scopes are published.\n"
source_yaml_url: https://artifacts.apis.io/onlook/scopes/onlook-scopes.yml
summary_line: 4 scopes
tags:
- Developer Tools
- Design Tools
- Web Prototyping
- MCP
- Open Source
- AI Agents
- Visual Editor
token_bound: false
token_urls: []
---
