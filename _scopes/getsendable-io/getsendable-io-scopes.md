---
authorization_urls: []
description: ''
docs: https://docs.getsendable.io/integrations/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Sendable Scopes
name_suffix: OAuth Scopes
note: scopes_supported as published in the authorization-server metadata. The docs publish no finer-grained permission scopes; the MCP connection acts with the same access as the user in the chosen team.
oauth_evidence: true
overview: 'Sendable publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Sendable API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Sendable
provider_slug: getsendable-io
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
- description: Issue refresh tokens
  flows: []
  scope: offline_access
slug: getsendable-io-scopes
source_filename: getsendable-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://app.getsendable.io/.well-known/oauth-authorization-server\ndocs: https://docs.getsendable.io/integrations/mcp\nnote: scopes_supported as published in the authorization-server metadata. The docs publish no finer-grained permission scopes; the MCP connection acts with the same access as the user in the chosen team.\nscopes:\n- name: openid\n  description: OpenID Connect sign-in\n- name: profile\n  description: Basic profile claims\n- name: email\n  description: Email address claim\n- name: offline_access\n  description: Issue refresh tokens\n"
source_yaml_url: https://artifacts.apis.io/getsendable-io/scopes/getsendable-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- LinkedIn
- Sales Prospecting
- Lead Generation
- Sales Automation
- Buying Signals
- MCP
- Outreach
token_bound: false
token_urls: []
---
