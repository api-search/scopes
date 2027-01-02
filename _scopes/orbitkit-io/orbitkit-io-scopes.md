---
api_specs:
- filename: orbitkit-io-openapi-generated.yml
  format: yaml
  label: OrbitKit API
  slug: orbitkit-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbitkit-io/openapi/_ae-authored/orbitkit-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://orbitkit.io/api/mcp-server/
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: OrbitKit Scopes
name_suffix: OAuth Scopes
note: OAuth applies to the MCP server (resource https://mcp.orbitkit.io/mcp, issuer https://api.orbitkit.io). The REST API itself is documented with bearer API keys.
oauth_evidence: true
overview: 'OrbitKit publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the OrbitKit API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: OrbitKit
provider_slug: orbitkit-io
schemes: []
scope_count: 3
scope_names:
- orbitkit
- offline_access
- openid
scopes:
- description: 'Access to manage the account’s OrbitKit apps through the MCP server: read and change apps, sites, pages and files; publish and unpublish sites; see invoices; cancel the subscription at period end. Cannot start or change a plan, manage payment methods, delete the account, or create/revoke API keys.'
  flows: []
  scope: orbitkit
- description: Refresh tokens (stored only as a one-way hash); access tokens last an hour.
  flows: []
  scope: offline_access
- description: Advertised in the authorization server metadata scopes_supported.
  flows: []
  scope: openid
slug: orbitkit-io-scopes
source_filename: orbitkit-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://api.orbitkit.io/.well-known/oauth-authorization-server\n- https://mcp.orbitkit.io/.well-known/oauth-protected-resource/mcp\n- https://orbitkit.io/api/mcp-server/\ndocs: https://orbitkit.io/api/mcp-server/\nscopes:\n- name: orbitkit\n  description: 'Access to manage the account’s OrbitKit apps through the MCP server: read and change apps, sites, pages and files; publish and unpublish sites; see invoices; cancel the subscription at period end. Cannot start or change a plan, manage payment methods, delete the account, or create/revoke API keys.'\n  surface: mcp\n- name: offline_access\n  description: Refresh tokens (stored only as a one-way hash); access tokens last an hour.\n  surface: mcp\n- name: openid\n  description: Advertised in the authorization server metadata scopes_supported.\n  surface: oauth\nnote: OAuth applies to the MCP server (resource https://mcp.orbitkit.io/mcp, issuer https://api.orbitkit.io). The\
  \ REST API itself is documented with bearer API keys.\n"
source_yaml_url: https://artifacts.apis.io/orbitkit-io/scopes/orbitkit-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Mobile App
- App Store
- Google Play
- Privacy
- Compliance
- Hosting
- MCP
- Developer Tools
token_bound: false
token_urls: []
---
