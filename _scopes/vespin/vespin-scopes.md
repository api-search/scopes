---
api_specs:
- filename: vespin-openapi-generated.yml
  format: yaml
  label: Vespin API
  slug: vespin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vespin/openapi/_ae-authored/vespin-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://vespin.dev/docs/vespin-mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Vespin Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Vespin publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Vespin API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Vespin
provider_slug: vespin
schemes: []
scope_count: 5
scope_names:
- vespin:mcp
- offline_access
- openid
- profile
- email
scopes:
- description: Your tasks, agents, and Inbox, as you. Every tool needs it.
  flows: []
  scope: vespin:mcp
- description: A refresh token, so access outlasts the window
  flows: []
  scope: offline_access
- description: Listed in scopes_supported of the authorization server metadata (OpenID Connect).
  flows: []
  scope: openid
- description: Listed in scopes_supported of the authorization server metadata.
  flows: []
  scope: profile
- description: Listed in scopes_supported of the authorization server metadata.
  flows: []
  scope: email
slug: vespin-scopes
source_filename: vespin-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Vespin OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://vespin.dev/docs/vespin-mcp\ndocs: https://vespin.dev/docs/vespin-mcp\nauthorization_server: https://vespin.dev/api/auth/.well-known/oauth-authorization-server\nscopes:\n- name: vespin:mcp\n  description: Your tasks, agents, and Inbox, as you. Every tool needs it.\n- name: offline_access\n  description: A refresh token, so access outlasts the window\n- name: openid\n  description: Listed in scopes_supported of the authorization server metadata (OpenID Connect).\n  source: https://vespin.dev/api/auth/.well-known/oauth-authorization-server\n- name: profile\n  description: Listed in scopes_supported of the authorization server metadata.\n  source: https://vespin.dev/api/auth/.well-known/oauth-authorization-server\n- name: email\n  description: Listed in scopes_supported of the authorization server metadata.\n  source: https://vespin.dev/api/auth/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/vespin/scopes/vespin-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Coding Agents
- AI Agents
- Developer Tools
- MCP
- CLI
- Automation
- Open Source
- Pull Requests
- Workflows
token_bound: false
token_urls: []
---
