---
authorization_urls: []
description: ''
docs: https://baseshot.io/agents/connector
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: BaseShot Scopes
name_suffix: OAuth Scopes
note: scopes_supported on the MCP protected resource are profile and email. The Clerk authorization server additionally advertises openid, public_metadata, private_metadata and offline_access. BaseShot publishes no per-scope permission reference; the connector page says the assistant "can reach the same files and links your account can reach, and nothing else."
oauth_evidence: true
overview: 'BaseShot publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the BaseShot API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: BaseShot
provider_slug: baseshot-io
schemes: []
scope_count: 6
scope_names:
- profile
- email
- openid
- offline_access
- public_metadata
- private_metadata
scopes:
- description: ''
  flows: []
  scope: profile
- description: ''
  flows: []
  scope: email
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: offline_access
- description: ''
  flows: []
  scope: public_metadata
- description: ''
  flows: []
  scope: private_metadata
slug: baseshot-io-scopes
source_filename: baseshot-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://baseshot.io/.well-known/oauth-protected-resource\n- https://baseshot.io/.well-known/oauth-authorization-server\ndocs: https://baseshot.io/agents/connector\nnote: >-\n  scopes_supported on the MCP protected resource are profile and email. The Clerk authorization\n  server additionally advertises openid, public_metadata, private_metadata and offline_access.\n  BaseShot publishes no per-scope permission reference; the connector page says the assistant\n  \"can reach the same files and links your account can reach, and nothing else.\"\nscopes:\n- name: profile\n  resource: https://baseshot.io/mcp\n- name: email\n  resource: https://baseshot.io/mcp\n- name: openid\n  resource: authorization-server\n- name: offline_access\n  resource: authorization-server\n- name: public_metadata\n  resource: authorization-server\n- name: private_metadata\n  resource: authorization-server\n"
source_yaml_url: https://artifacts.apis.io/baseshot-io/scopes/baseshot-io-scopes.yml
summary_line: 6 scopes
tags:
- Screenshots
- Screen Recording
- Video Sharing
- Collaboration
- MCP
- AI Agents
- Productivity
token_bound: false
token_urls: []
---
