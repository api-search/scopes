---
authorization_urls: []
description: ''
docs: https://magivideo.co/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: MagiVideo.co Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'MagiVideo.co publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the MagiVideo.co API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: MagiVideo.co
provider_slug: magivideo-co
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in (requested in the MCP 401 challenge).
  flows: []
  scope: openid
- description: Basic profile (requested in the MCP 401 challenge).
  flows: []
  scope: profile
- description: Account email (requested in the MCP 401 challenge).
  flows: []
  scope: email
- description: Refresh tokens; the docs say the token "renews on its own".
  flows: []
  scope: offline_access
slug: magivideo-co-scopes
source_filename: magivideo-co-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: https://magivideo.co/.well-known/oauth-protected-resource\ndocs: https://magivideo.co/mcp-server\nname: MagiVideo.co OAuth scopes\nresource: https://magivideo.co/mcp\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (requested in the MCP 401 challenge).\n- name: profile\n  description: Basic profile (requested in the MCP 401 challenge).\n- name: email\n  description: Account email (requested in the MCP 401 challenge).\n- name: offline_access\n  description: Refresh tokens; the docs say the token \"renews on its own\".\n"
source_yaml_url: https://artifacts.apis.io/magivideo-co/scopes/magivideo-co-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Artificial Intelligence
- Video
- Generation
- Media
token_bound: false
token_urls: []
---
