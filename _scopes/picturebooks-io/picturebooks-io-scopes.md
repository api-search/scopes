---
api_specs:
- filename: picturebooks-io-openapi-generated.yml
  format: yaml
  label: PictureBooks Agent API
  slug: picturebooks-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picturebooks-io/openapi/_ae-authored/picturebooks-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://picturebooks.io/developers#api
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: PictureBooks Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'PictureBooks publishes 10 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the PictureBooks API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: PictureBooks
provider_slug: picturebooks-io
schemes: []
scope_count: 10
scope_names:
- picturebooks:read
- picturebooks:generate
- openid
- offline_access
- profile
- email
- phone
- read
- generate
- keys:manage
scopes:
- description: Read PictureBooks content (scopes_supported in protected-resource and AS metadata).
  flows: []
  scope: picturebooks:read
- description: Generate stories with the connected account credits.
  flows: []
  scope: picturebooks:generate
- description: OpenID Connect sign-in.
  flows: []
  scope: openid
- description: Refresh tokens.
  flows: []
  scope: offline_access
- description: Listed in authorization server scopes_supported.
  flows: []
  scope: profile
- description: Listed in authorization server scopes_supported.
  flows: []
  scope: email
- description: Listed in authorization server scopes_supported.
  flows: []
  scope: phone
- description: 'API key scope: read access.'
  flows: []
  scope: read
- description: 'API key scope: generation (implies read access).'
  flows: []
  scope: generate
- description: 'API key scope: required for billing and key management.'
  flows: []
  scope: keys:manage
slug: picturebooks-io-scopes
source_filename: picturebooks-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: PictureBooks scopes\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://auth.picturebooks.io/.well-known/oauth-authorization-server\ndocs: https://picturebooks.io/developers#api\nscopes:\n- name: picturebooks:read\n  surface: mcp-oauth\n  description: Read PictureBooks content (scopes_supported in protected-resource and AS metadata).\n- name: picturebooks:generate\n  surface: mcp-oauth\n  description: Generate stories with the connected account credits.\n- name: openid\n  surface: mcp-oauth\n  description: OpenID Connect sign-in.\n- name: offline_access\n  surface: mcp-oauth\n  description: Refresh tokens.\n- name: profile\n  surface: mcp-oauth\n  description: Listed in authorization server scopes_supported.\n- name: email\n  surface: mcp-oauth\n  description: Listed in authorization server scopes_supported.\n- name: phone\n  surface: mcp-oauth\n  description: Listed in authorization server scopes_supported.\n- name: read\n  surface: agent-api-key\n  description:\
  \ 'API key scope: read access.'\n  source: https://picturebooks.io/developers\n- name: generate\n  surface: agent-api-key\n  description: 'API key scope: generation (implies read access).'\n  source: https://picturebooks.io/developers\n- name: keys:manage\n  surface: agent-api-key\n  description: 'API key scope: required for billing and key management.'\n  source: https://picturebooks.io/developers\n"
source_yaml_url: https://artifacts.apis.io/picturebooks-io/scopes/picturebooks-io-scopes.yml
summary_line: 10 scopes
tags:
- Company
- Artificial Intelligence
- Children
- Books
- Storytelling
- Image Generation
- MCP
- Agents
token_bound: false
token_urls: []
---
