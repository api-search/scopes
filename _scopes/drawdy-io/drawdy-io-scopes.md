---
api_specs:
- filename: drawdy-io-openapi-generated.yml
  format: yaml
  label: Drawdy Extensions Submission API
  slug: drawdy-extensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drawdy-io/openapi/_ae-authored/drawdy-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Drawdy Scopes
name_suffix: OAuth Scopes
note: scopes_supported advertised by the MCP protected-resource metadata; Drawdy documents no finer-grained board permission scopes. DDP extension permissions (dom, scene, storage, secure-key-store, collaboration, webcam, microphone) are in-app driver permissions, documented at https://ddp.drawdy.io/protocol/permissions.
oauth_evidence: true
overview: 'Drawdy publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Drawdy API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Drawdy
provider_slug: drawdy-io
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in.
  flows: []
  scope: openid
- description: Basic profile.
  flows: []
  scope: profile
- description: Email address.
  flows: []
  scope: email
- description: Refresh tokens.
  flows: []
  scope: offline_access
slug: drawdy-io-scopes
source_filename: drawdy-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://mcp.drawdy.io/.well-known/oauth-protected-resource\nscopes:\n- name: openid\n  description: OpenID Connect sign-in.\n- name: profile\n  description: Basic profile.\n- name: email\n  description: Email address.\n- name: offline_access\n  description: Refresh tokens.\nnote: scopes_supported advertised by the MCP protected-resource metadata; Drawdy documents no finer-grained board permission scopes. DDP extension permissions (dom, scene, storage, secure-key-store, collaboration, webcam, microphone) are in-app driver permissions, documented at https://ddp.drawdy.io/protocol/permissions.\n"
source_yaml_url: https://artifacts.apis.io/drawdy-io/scopes/drawdy-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Whiteboard
- Collaboration
- Diagramming
- MCP
- Extensions
- Developer Tools
- Visual Collaboration
token_bound: false
token_urls: []
---
