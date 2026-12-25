---
authorization_urls: []
description: ''
docs: https://kapturz.io/en/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: kapturz Scopes
name_suffix: OAuth Scopes
note: Scopes are listed in scopes_supported of the RFC 9728 protected-resource metadata (HTTP 200, 2026-12-25). The docs publish no per-scope descriptions; the mapping of scopes to tools is not documented, so descriptions below are left as what the name states and nothing more.
oauth_evidence: true
overview: 'kapturz publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the kapturz API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: kapturz
provider_slug: kapturz-io
schemes: []
scope_count: 7
scope_names:
- openid
- profile
- email
- offline_access
- kapturz.read
- kapturz.analyze
- kapturz.write
scopes:
- description: OpenID Connect identity scope (standard).
  flows: []
  scope: openid
- description: OpenID Connect profile claims (standard).
  flows: []
  scope: profile
- description: OpenID Connect email claim (standard).
  flows: []
  scope: email
- description: Refresh-token issuance (standard).
  flows: []
  scope: offline_access
- description: Not documented beyond the name.
  flows: []
  scope: kapturz.read
- description: Not documented beyond the name.
  flows: []
  scope: kapturz.analyze
- description: Not documented beyond the name.
  flows: []
  scope: kapturz.write
slug: kapturz-io-scopes
source_filename: kapturz-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://api.kapturz.io/.well-known/oauth-protected-resource\ndocs: https://kapturz.io/en/mcp\nnote: Scopes are listed in scopes_supported of the RFC 9728 protected-resource metadata (HTTP 200, 2026-12-25). The docs publish no per-scope descriptions; the mapping of scopes to tools is not documented, so descriptions below are left as what the name states and nothing more.\nscopes:\n- name: openid\n  description: OpenID Connect identity scope (standard).\n- name: profile\n  description: OpenID Connect profile claims (standard).\n- name: email\n  description: OpenID Connect email claim (standard).\n- name: offline_access\n  description: Refresh-token issuance (standard).\n- name: kapturz.read\n  description: Not documented beyond the name.\n- name: kapturz.analyze\n  description: Not documented beyond the name.\n- name: kapturz.write\n  description: Not documented beyond the name.\n"
source_yaml_url: https://artifacts.apis.io/kapturz-io/scopes/kapturz-io-scopes.yml
summary_line: 7 scopes
tags:
- Company
- Instagram
- Social Media
- Content Creation
- Artificial Intelligence
- MCP
- Marketing
- Video
token_bound: false
token_urls: []
---
