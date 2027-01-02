---
authorization_urls: []
description: ''
docs: https://back-bone.io/en/docs/connect
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Backbone Scopes
name_suffix: OAuth Scopes
note: 'scopes_supported from the MCP protected-resource metadata. Authorization is otherwise role-based inside Backbone: the consent screen says the AI app can read and change clients, projects and time entries, draft invoices and quotes, read documents and reports, and must ask before it sends or deletes anything (AI Connector page).'
oauth_evidence: true
overview: 'Backbone publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Backbone API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Backbone
provider_slug: back-bone-io
schemes: []
scope_count: 3
scope_names:
- openid
- email
- profile
scopes:
- description: OpenID Connect sign-in
  flows: []
  scope: openid
- description: User email address
  flows: []
  scope: email
- description: User profile
  flows: []
  scope: profile
slug: back-bone-io-scopes
source_filename: back-bone-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://back-bone.io/.well-known/oauth-protected-resource\ndocs: https://back-bone.io/en/docs/connect\nname: Backbone OAuth scopes\nscopes:\n- name: openid\n  description: OpenID Connect sign-in\n- name: email\n  description: User email address\n- name: profile\n  description: User profile\nnote: 'scopes_supported from the MCP protected-resource metadata. Authorization is otherwise role-based inside Backbone: the\n  consent screen says the AI app can read and change clients, projects and time entries, draft invoices and quotes, read documents\n  and reports, and must ask before it sends or deletes anything (AI Connector page).'\n"
source_yaml_url: https://artifacts.apis.io/back-bone-io/scopes/back-bone-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Invoicing
- Time Tracking
- Accounting
- Bookkeeping
- E-Invoicing
- MCP
- AI Agents
- Germany
- Austria
token_bound: false
token_urls: []
---
