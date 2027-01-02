---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Ledgerwire Scopes
name_suffix: OAuth Scopes
note: The authorization server metadata (HTTP 200, 2026-12-25) advertises a single scope. No scopes/permissions reference page is published; access is read-only by product design rather than by scope.
oauth_evidence: true
overview: 'Ledgerwire publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Ledgerwire API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Ledgerwire
provider_slug: ledgerwire-io
schemes: []
scope_count: 1
scope_names:
- offline_access
scopes:
- description: Request a refresh token (grant_types_supported includes refresh_token).
  flows: []
  scope: offline_access
slug: ledgerwire-io-scopes
source_filename: ledgerwire-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://ledgerwire.io/.well-known/oauth-authorization-server\ndocs: null\nnote: The authorization server metadata (HTTP 200, 2026-12-25) advertises a single scope. No scopes/permissions reference page is published; access is read-only by product design rather than by scope.\nscopes:\n- name: offline_access\n  description: Request a refresh token (grant_types_supported includes refresh_token).\n  source: scopes_supported in https://ledgerwire.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/ledgerwire-io/scopes/ledgerwire-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Banking
- Personal Finance
- MCP
- Open Banking
- Financial Data
- AI Agents
token_bound: false
token_urls: []
---
