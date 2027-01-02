---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Unicorn Commander Scopes
name_suffix: OAuth Scopes
note: Descriptions are the standard OIDC meanings; the provider publishes the scope names only. Email-Ops agent tokens additionally carry per-token scopes and mailboxes chosen in the app.
oauth_evidence: true
overview: 'Unicorn Commander publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Unicorn Commander API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Unicorn Commander
provider_slug: unicorncommander-ai
schemes: []
scope_count: 5
scope_names:
- openid
- profile
- email
- offline_access
- mcp
scopes:
- description: OpenID Connect sign-in
  flows: []
  scope: openid
- description: Basic profile claims
  flows: []
  scope: profile
- description: Email claim
  flows: []
  scope: email
- description: Refresh tokens
  flows: []
  scope: offline_access
- description: Access to the app MCP server
  flows: []
  scope: mcp
slug: unicorncommander-ai-scopes
source_filename: unicorncommander-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://accounting-ops.unicorncommander.ai/.well-known/oauth-protected-resource (identical scopes_supported on all seven apps' Protected Resource Metadata)\nauthorization_server: https://auth.unicorncommander.ai/realms/uchub\nscopes:\n- name: openid\n  description: OpenID Connect sign-in\n- name: profile\n  description: Basic profile claims\n- name: email\n  description: Email claim\n- name: offline_access\n  description: Refresh tokens\n- name: mcp\n  description: Access to the app MCP server\nnote: Descriptions are the standard OIDC meanings; the provider publishes the scope names only. Email-Ops agent tokens additionally carry per-token scopes and mailboxes chosen in the app.\n"
source_yaml_url: https://artifacts.apis.io/unicorncommander-ai/scopes/unicorncommander-ai-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Accounting
- AI Agents
- MCP
- Open Source
- Project Management
- CRM
- Email
- Meetings
- Tax
token_bound: false
token_urls: []
---
