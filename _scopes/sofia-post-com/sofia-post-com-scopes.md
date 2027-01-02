---
api_specs:
- filename: sofia-post-com-openapi.yml
  format: yaml
  label: Sofia API
  slug: sofia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sofia-post-com/openapi/sofia-post-com-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.sofia-post.com/en/developers/oauth
flows:
- authorization_code (PKCE)
- client_credentials
- refresh_token
kind: oauth-scopes
layout: scope
method: searched
name: Sofia Scopes
name_suffix: OAuth Scopes
note: Missing scope answers 403 insufficient_scope. MCP protected-resource metadata separately advertises scopes read, write, publish, stats, media.
oauth_evidence: true
overview: 'Sofia publishes 11 OAuth 2.0 scopes via the authorization_code (PKCE), client_credentials, and refresh_token flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Sofia API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Sofia
provider_slug: sofia-post-com
schemes: []
scope_count: 11
scope_names:
- establishments:read
- accounts:read
- accounts:write
- media:read
- media:write
- posts:read
- posts:write
- insights:read
- webhooks:read
- webhooks:write
- offline_access
scopes:
- description: List establishments
  flows: []
  scope: establishments:read
- description: Read connected networks
  flows: []
  scope: accounts:read
- description: Create connection links
  flows: []
  scope: accounts:write
- description: Read the media library
  flows: []
  scope: media:read
- description: Upload and import media
  flows: []
  scope: media:write
- description: List and follow posts
  flows: []
  scope: posts:read
- description: Publish, edit and delete posts
  flows: []
  scope: posts:write
- description: Read statistics
  flows: []
  scope: insights:read
- description: List webhooks
  flows: []
  scope: webhooks:read
- description: Register, test and delete webhooks
  flows: []
  scope: webhooks:write
- description: 'OAuth only: receive a refresh token'
  flows: []
  scope: offline_access
slug: sofia-post-com-scopes
source_filename: sofia-post-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: searched\nsource: https://docs.sofia-post.com/en/developers/oauth\ndocs: https://docs.sofia-post.com/en/developers/oauth\nflows:\n- authorization_code (PKCE)\n- client_credentials\n- refresh_token\nscopes:\n- name: establishments:read\n  description: List establishments\n- name: accounts:read\n  description: Read connected networks\n- name: accounts:write\n  description: Create connection links\n- name: media:read\n  description: Read the media library\n- name: media:write\n  description: Upload and import media\n- name: posts:read\n  description: List and follow posts\n- name: posts:write\n  description: Publish, edit and delete posts\n- name: insights:read\n  description: Read statistics\n- name: webhooks:read\n  description: List webhooks\n- name: webhooks:write\n  description: Register, test and delete webhooks\n- name: offline_access\n  description: 'OAuth only: receive a refresh token'\nnote: Missing scope answers 403 insufficient_scope.\
  \ MCP protected-resource metadata\n  separately advertises scopes read, write, publish, stats, media.\n"
source_yaml_url: https://artifacts.apis.io/sofia-post-com/scopes/sofia-post-com-scopes.yml
summary_line: 11 scopes · authorization_code (PKCE)/client_credentials/refresh_token
tags:
- Social Media
- Publishing
- Scheduling
- Marketing
- Webhook
- MCP
- Small Business
token_bound: false
token_urls: []
---
