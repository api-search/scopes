---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Strive Math Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Strive Math publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Strive Math API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Strive Math
provider_slug: strive-math
schemes: []
scope_count: 3
scope_names:
- openid
- profile
- email
scopes:
- description: OpenID Connect sign-in (scopes_supported in the MCP server's protected-resource metadata).
  flows: []
  scope: openid
- description: Basic profile claims (scopes_supported in the protected-resource metadata).
  flows: []
  scope: profile
- description: Email address claim (scopes_supported in the protected-resource metadata).
  flows: []
  scope: email
slug: strive-math-scopes
source_filename: strive-math-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Strive Math OAuth scopes\ngenerated: '2026-12-23'\nmethod: probed\nsource: https://mcp.strivemath.org/.well-known/oauth-protected-resource\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (scopes_supported in the MCP server's protected-resource metadata).\n- name: profile\n  description: Basic profile claims (scopes_supported in the protected-resource metadata).\n- name: email\n  description: Email address claim (scopes_supported in the protected-resource metadata).\n"
source_yaml_url: https://artifacts.apis.io/strive-math/scopes/strive-math-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Education
- EdTech
- Mathematics
- Coding Education
- MCP
- Worksheets
- Tutoring
token_bound: false
token_urls: []
---
