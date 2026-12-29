---
authorization_urls: []
description: ''
docs: https://quietcrew.io/connect-claude/
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: QuietCrew Scopes
name_suffix: OAuth Scopes
note: Both OAuth discovery documents list a single scope. The connect-claude page says the connection carries the signed-in user's own role ("What only admins can do in QuietCrew, only admins can do from Claude too."), so authorization is role-based inside one coarse scope.
oauth_evidence: true
overview: 'QuietCrew publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the QuietCrew API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: QuietCrew
provider_slug: quietcrew-io
schemes: []
scope_count: 1
scope_names:
- quietcrew
scopes:
- description: Full access to the one QuietCrew account chosen at sign-in, with the signing-in user's own admin/member permissions.
  flows: []
  scope: quietcrew
slug: quietcrew-io-scopes
source_filename: quietcrew-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://app.quietcrew.io/.well-known/oauth-protected-resource\ndocs: https://quietcrew.io/connect-claude/\nname: QuietCrew OAuth scopes\nnote: Both OAuth discovery documents list a single scope. The connect-claude page says the connection carries the signed-in user's own role (\"What only admins can do in QuietCrew, only admins can do from Claude too.\"), so authorization is role-based inside one coarse scope.\nscopes:\n- name: quietcrew\n  description: Full access to the one QuietCrew account chosen at sign-in, with the signing-in user's own admin/member permissions.\n"
source_yaml_url: https://artifacts.apis.io/quietcrew-io/scopes/quietcrew-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- AI Agents
- AI Employees
- Automation
- Small Business
- Model Context Protocol
- SEO
token_bound: false
token_urls: []
---
