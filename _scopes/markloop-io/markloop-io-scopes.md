---
authorization_urls: []
description: ''
docs: https://markloop.io/docs/data-security
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Markloop Scopes
name_suffix: OAuth Scopes
note: The OAuth scopes are identity scopes only. Authorization to data is granted at consent time per workspace and project (all projects you can edit, or selected projects; up to 10 workspaces), per the Data & security docs, not by OAuth scope strings.
oauth_evidence: true
overview: 'Markloop publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Markloop API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Markloop
provider_slug: markloop-io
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
- description: Basic profile claims.
  flows: []
  scope: profile
- description: Email address claim.
  flows: []
  scope: email
- description: Refresh tokens.
  flows: []
  scope: offline_access
slug: markloop-io-scopes
source_filename: markloop-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://app.markloop.io/.well-known/oauth-protected-resource\ndocs: https://markloop.io/docs/data-security\nscopes:\n- name: openid\n  description: OpenID Connect sign-in.\n- name: profile\n  description: Basic profile claims.\n- name: email\n  description: Email address claim.\n- name: offline_access\n  description: Refresh tokens.\nnote: The OAuth scopes are identity scopes only. Authorization to data is granted at consent time per workspace and project (all projects you can edit, or selected projects; up to 10 workspaces), per the Data & security docs, not by OAuth scope strings.\n"
source_yaml_url: https://artifacts.apis.io/markloop-io/scopes/markloop-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- MCP
- AI Agents
- Document Review
- Collaboration
- Comments
- HTML
- Artifacts
token_bound: false
token_urls: []
---
