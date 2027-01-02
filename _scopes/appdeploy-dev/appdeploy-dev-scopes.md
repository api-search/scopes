---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: AppDeploy Cloud Scopes
name_suffix: OAuth Scopes
note: Scopes read from the anonymous OAuth 2.0 Protected Resource Metadata document; the provider publishes no scope reference page.
oauth_evidence: true
overview: 'AppDeploy Cloud publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the AppDeploy Cloud API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AppDeploy Cloud
provider_slug: appdeploy-dev
schemes: []
scope_count: 3
scope_names:
- mcp:read
- mcp:write
- mcp:radar
scopes:
- description: Advertised in scopes_supported for resource https://appdeploy.dev/mcp; no description published.
  flows: []
  scope: mcp:read
- description: Advertised in scopes_supported; no description published.
  flows: []
  scope: mcp:write
- description: Advertised in scopes_supported; no description published (likely the App Factory Radar tool, not documented).
  flows: []
  scope: mcp:radar
slug: appdeploy-dev-scopes
source_filename: appdeploy-dev-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://appdeploy.dev/.well-known/oauth-protected-resource\nscopes:\n- name: mcp:read\n  description: Advertised in scopes_supported for resource https://appdeploy.dev/mcp; no description published.\n- name: mcp:write\n  description: Advertised in scopes_supported; no description published.\n- name: mcp:radar\n  description: Advertised in scopes_supported; no description published (likely the App Factory Radar tool, not\n    documented).\nnote: Scopes read from the anonymous OAuth 2.0 Protected Resource Metadata document; the provider publishes no scope\n  reference page.\n"
source_yaml_url: https://artifacts.apis.io/appdeploy-dev/scopes/appdeploy-dev-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Mobile
- Continuous Delivery
- Over-the-Air Updates
- Expo
- React Native
- MCP
- App Store
token_bound: false
token_urls: []
---
