---
authorization_urls: []
description: ''
docs: https://appsium.io/features/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Appsium Scopes
name_suffix: OAuth Scopes
note: Write tools (create_screenshot_set, update_app_metadata, reply_to_review) are enabled by the account's "Prepare changes" setting, not by a separately advertised OAuth scope.
oauth_evidence: true
overview: 'Appsium publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Appsium API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Appsium
provider_slug: appsium-io
schemes: []
scope_count: 1
scope_names:
- appsium.read
scopes:
- description: Read access to the account's Appsium data for MCP clients (ranks, reviews, competitor changes, Pre-Review findings). Advertised in scopes_supported of both the authorization-server and protected-resource metadata.
  flows: []
  scope: appsium.read
slug: appsium-io-scopes
source_filename: appsium-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://app.appsium.io/.well-known/oauth-authorization-server\n- https://app.appsium.io/.well-known/oauth-protected-resource\ndocs: https://appsium.io/features/mcp\nscopes:\n- name: appsium.read\n  description: Read access to the account's Appsium data for MCP clients (ranks, reviews, competitor changes, Pre-Review findings). Advertised in scopes_supported of both the authorization-server and protected-resource metadata.\nnote: Write tools (create_screenshot_set, update_app_metadata, reply_to_review) are enabled by the account's \"Prepare changes\" setting, not by a separately advertised OAuth scope.\n"
source_yaml_url: https://artifacts.apis.io/appsium-io/scopes/appsium-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- App Store Optimization
- Mobile App
- iOS
- MCP
- Analytics
- Marketing
token_bound: false
token_urls: []
---
