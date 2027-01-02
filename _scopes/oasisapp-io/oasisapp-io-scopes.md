---
authorization_urls: []
description: ''
docs: https://oasisapp.io/ai
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Oasis Scopes
name_suffix: OAuth Scopes
note: Scope names come from a GET of the RFC 9728 protected-resource metadata (HTTP 200). The docs say "Every tool is strictly read-only"; the three write:* scopes are advertised but not documented.
oauth_evidence: true
overview: 'Oasis publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Oasis API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Oasis
provider_slug: oasisapp-io
schemes: []
scope_count: 4
scope_names:
- read
- write:workspace
- write:settings
- write:growth
scopes:
- description: Listed in scopes_supported of the MCP server's protected-resource metadata. The docs describe the connector as read-only access.
  flows: []
  scope: read
- description: Listed in scopes_supported; not described in any published docs.
  flows: []
  scope: write:workspace
- description: Listed in scopes_supported; not described in any published docs.
  flows: []
  scope: write:settings
- description: Listed in scopes_supported; not described in any published docs.
  flows: []
  scope: write:growth
slug: oasisapp-io-scopes
source_filename: oasisapp-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Oasis OAuth scopes\ngenerated: '2026-12-25'\nmethod: probed\nsource: https://dashboard.oasisapp.io/.well-known/oauth-protected-resource\ndocs: https://oasisapp.io/ai\nscopes:\n- name: read\n  description: Listed in scopes_supported of the MCP server's protected-resource metadata. The docs describe the connector as read-only access.\n- name: write:workspace\n  description: Listed in scopes_supported; not described in any published docs.\n- name: write:settings\n  description: Listed in scopes_supported; not described in any published docs.\n- name: write:growth\n  description: Listed in scopes_supported; not described in any published docs.\nnote: >-\n  Scope names come from a GET of the RFC 9728 protected-resource metadata (HTTP 200). The docs say \"Every tool is\n  strictly read-only\"; the three write:* scopes are advertised but not documented.\n"
source_yaml_url: https://artifacts.apis.io/oasisapp-io/scopes/oasisapp-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- E-Commerce
- Analytics
- Shopify
- Marketing Attribution
- Advertising
- MCP
token_bound: false
token_urls: []
---
