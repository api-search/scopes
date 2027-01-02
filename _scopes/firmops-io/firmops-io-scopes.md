---
authorization_urls: []
description: ''
docs: https://firmops.io/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: FirmOps Scopes
name_suffix: OAuth Scopes
note: Scopes are identity scopes only; per https://firmops.io/security, access to firm systems is decided per person ("The AI sees what that person may see"), not by OAuth scope.
oauth_evidence: true
overview: 'FirmOps publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the FirmOps API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: FirmOps
provider_slug: firmops-io
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in
  flows: []
  scope: openid
- description: Basic profile claims
  flows: []
  scope: profile
- description: Email address claim
  flows: []
  scope: email
- description: Refresh tokens
  flows: []
  scope: offline_access
slug: firmops-io-scopes
source_filename: firmops-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://mcp.firmops.io/.well-known/oauth-protected-resource\ndocs: https://firmops.io/mcp\nnote: Scopes are identity scopes only; per https://firmops.io/security, access to firm systems is decided per person (\"The AI sees what that person may see\"), not by OAuth scope.\nscopes:\n- name: openid\n  description: OpenID Connect sign-in\n- name: profile\n  description: Basic profile claims\n- name: email\n  description: Email address claim\n- name: offline_access\n  description: Refresh tokens\n"
source_yaml_url: https://artifacts.apis.io/firmops-io/scopes/firmops-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Legal
- Law Firms
- MCP
- AI Agents
- Practice Management
- Personal Injury
- Automation
token_bound: false
token_urls: []
---
