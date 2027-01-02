---
authorization_urls: []
description: ''
docs: https://docs.getcaspian.io/ai-assistants/connect-mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Caspian Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Caspian publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Caspian API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Caspian
provider_slug: getcaspian-io
schemes: []
scope_count: 6
scope_names:
- caspian:read
- caspian:write
- openid
- profile
- email
- offline_access
scopes:
- description: Read apps, people, access, vendors, devices, policy violations and workflows. Nothing changes.
  flows: []
  scope: caspian:read
- description: Make the changes your Caspian role allows, after you agree in the conversation.
  flows: []
  scope: caspian:write
- description: OpenID Connect sign-in (listed in scopes_supported of the authorization server metadata).
  flows: []
  scope: openid
- description: Basic profile claims (listed in scopes_supported).
  flows: []
  scope: profile
- description: Email claim (listed in scopes_supported).
  flows: []
  scope: email
- description: Refresh tokens (listed in scopes_supported; grant_types_supported includes refresh_token).
  flows: []
  scope: offline_access
slug: getcaspian-io-scopes
source_filename: getcaspian-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.getcaspian.io/ai-assistants/connect-mcp.md\ndocs: https://docs.getcaspian.io/ai-assistants/connect-mcp\nauthorization_server_metadata: https://app.getcaspian.io/.well-known/oauth-authorization-server\nscopes:\n- name: caspian:read\n  description: Read apps, people, access, vendors, devices, policy violations and workflows. Nothing changes.\n- name: caspian:write\n  description: Make the changes your Caspian role allows, after you agree in the conversation.\n- name: openid\n  description: OpenID Connect sign-in (listed in scopes_supported of the authorization server metadata).\n- name: profile\n  description: Basic profile claims (listed in scopes_supported).\n- name: email\n  description: Email claim (listed in scopes_supported).\n- name: offline_access\n  description: Refresh tokens (listed in scopes_supported; grant_types_supported includes refresh_token).\n"
source_yaml_url: https://artifacts.apis.io/getcaspian-io/scopes/getcaspian-io-scopes.yml
summary_line: 6 scopes
tags:
- Company
- IT Management
- Identity Governance
- Identity and Access Management
- Employee Onboarding
- Offboarding
- Mobile Device Management
- SaaS Management
- MCP
token_bound: false
token_urls: []
---
