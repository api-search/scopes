---
api_specs:
- filename: post-relay-io-public-api-openapi.yml
  format: yaml
  label: PostRelay Public API
  slug: post-relay-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-relay-io/openapi/post-relay-io-public-api-openapi.yml
authorization_urls: []
description: ''
docs: https://post-relay.io/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: PostRelay Scopes
name_suffix: OAuth Scopes
note: 'scopes_supported from the provider''s RFC 9728 protected-resource and RFC 8414 authorization-server metadata; the MCP 401 WWW-Authenticate challenge requests the default set. Docs: "Refresh tokens are issued even without offline_access." The OpenAPI declares only http bearer, so no per-operation scope mapping is published.'
oauth_evidence: true
overview: 'PostRelay publishes 8 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the PostRelay API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: PostRelay
provider_slug: post-relay-io
schemes: []
scope_count: 8
scope_names:
- accounts:read
- media:read
- posts:read
- media:write
- posts:write
- posts:publish
- trends:read
- offline_access
scopes:
- description: ''
  flows: []
  scope: accounts:read
- description: ''
  flows: []
  scope: media:read
- description: ''
  flows: []
  scope: posts:read
- description: ''
  flows: []
  scope: media:write
- description: ''
  flows: []
  scope: posts:write
- description: ''
  flows: []
  scope: posts:publish
- description: ''
  flows: []
  scope: trends:read
- description: ''
  flows: []
  scope: offline_access
slug: post-relay-io-scopes
source_filename: post-relay-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-25''

  method: probed

  source:

  - https://post-relay.io/.well-known/oauth-protected-resource

  - https://post-relay.io/.well-known/oauth-authorization-server

  docs: https://post-relay.io/docs/mcp

  scopes:

  - name: accounts:read

  - name: media:read

  - name: posts:read

  - name: media:write

  - name: posts:write

  - name: posts:publish

  - name: trends:read

  - name: offline_access

  default_challenge_scopes: accounts:read media:write posts:write posts:publish trends:read

  note: ''scopes_supported from the provider''''s RFC 9728 protected-resource and RFC 8414 authorization-server metadata; the MCP 401 WWW-Authenticate challenge requests the default set. Docs: "Refresh tokens are issued even without offline_access." The OpenAPI declares only http bearer, so no per-operation scope mapping is published.''

  '
source_yaml_url: https://artifacts.apis.io/post-relay-io/scopes/post-relay-io-scopes.yml
summary_line: 8 scopes
tags:
- Company
- Social Media
- Publishing
- Scheduling
- MCP
- AI Agents
- Video
- Content Distribution
token_bound: false
token_urls: []
---
