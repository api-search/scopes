---
authorization_urls: []
description: ''
docs: https://app.umba.com/profile/api-tokens
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Umba Scopes
name_suffix: OAuth Scopes
note: Scope names are verbatim from Umba's metadata; Umba publishes no descriptions, so the descriptions above only restate where each scope is advertised.
oauth_evidence: true
overview: 'Umba publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Umba API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Umba
provider_slug: umba
schemes: []
scope_count: 2
scope_names:
- actions:read
- actions:write
scopes:
- description: Read access to Umba Actions (advertised in scopes_supported of the protected-resource and authorization-server metadata).
  flows: []
  scope: actions:read
- description: Write access to Umba Actions (advertised in scopes_supported of the protected-resource and authorization-server metadata).
  flows: []
  scope: actions:write
slug: umba-scopes
source_filename: umba-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://api.umba.com/.well-known/oauth-authorization-server\ndocs: https://app.umba.com/profile/api-tokens\nscopes:\n- name: actions:read\n  description: Read access to Umba Actions (advertised in scopes_supported of the protected-resource and authorization-server metadata).\n  resource: https://api.umba.com/mcp/actions\n- name: actions:write\n  description: Write access to Umba Actions (advertised in scopes_supported of the protected-resource and authorization-server metadata).\n  resource: https://api.umba.com/mcp/actions\nnote: Scope names are verbatim from Umba's metadata; Umba publishes no descriptions, so the descriptions above only restate where each scope is advertised.\n"
source_yaml_url: https://artifacts.apis.io/umba/scopes/umba-scopes.yml
summary_line: 2 scopes
tags:
- Savings
- Loans
- Payments
- Business Banking
- Consumer Banking
- Trade Finance
token_bound: false
token_urls: []
---
