---
authorization_urls: []
description: ''
docs: https://cdnlive.io/ai-assistants
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: CDNLive Scopes
name_suffix: OAuth Scopes
note: No finer-grained scopes are published; the docs say permissions follow the person's organisation role, and an assistant can never add funds, raise a spending limit, change billing or see a key or secret.
oauth_evidence: true
overview: 'CDNLive publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the CDNLive API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: CDNLive
provider_slug: cdnlive-io
schemes: []
scope_count: 2
scope_names:
- mcp:use
- offline_access
scopes:
- description: Access to the CDNLive MCP server (https://cdnlive.io/mcp) within the signed-in person's organisation role (admin, editor or viewer). Listed in scopes_supported of both the authorization-server and protected-resource metadata.
  flows: []
  scope: mcp:use
- description: Refresh tokens (grant_types_supported includes refresh_token). Listed in authorization-server scopes_supported only.
  flows: []
  scope: offline_access
slug: cdnlive-io-scopes
source_filename: cdnlive-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://cdnlive.io/.well-known/oauth-authorization-server\ndocs: https://cdnlive.io/ai-assistants\nname: CDNLive OAuth scopes\nscopes:\n- name: mcp:use\n  description: Access to the CDNLive MCP server (https://cdnlive.io/mcp) within the signed-in person's organisation role (admin, editor or viewer). Listed in scopes_supported of both the authorization-server and protected-resource metadata.\n- name: offline_access\n  description: Refresh tokens (grant_types_supported includes refresh_token). Listed in authorization-server scopes_supported only.\nnote: No finer-grained scopes are published; the docs say permissions follow the person's organisation role, and an assistant can never add funds, raise a spending limit, change billing or see a key or secret.\n"
source_yaml_url: https://artifacts.apis.io/cdnlive-io/scopes/cdnlive-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Live Streaming
- CDN
- Video Delivery
- HLS
- MPEG-DASH
- Media
- MCP
token_bound: false
token_urls: []
---
