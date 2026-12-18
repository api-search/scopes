---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: ernd Scopes
name_suffix: OAuth Scopes
note: Scope names are read from scopes_supported in the protected-resource and authorization-server metadata (both HTTP 200). ernd publishes no scope reference, so no descriptions are recorded.
oauth_evidence: true
overview: 'ernd publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the ernd API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ernd
provider_slug: ernd
schemes: []
scope_count: 2
scope_names:
- ernd.read
- ernd.actions
scopes:
- description: ''
  flows: []
  scope: ernd.read
- description: ''
  flows: []
  scope: ernd.actions
slug: ernd-scopes
source_filename: ernd-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: https://app.ernd.ai/.well-known/oauth-protected-resource\ndocs: null\nnote: Scope names are read from scopes_supported in the protected-resource and authorization-server metadata (both HTTP 200). ernd publishes no scope reference, so no descriptions are recorded.\nscopes:\n- name: ernd.read\n  resource: https://app.ernd.ai/mcp\n  description: null\n- name: ernd.actions\n  resource: https://app.ernd.ai/mcp\n  description: null\n"
source_yaml_url: https://artifacts.apis.io/ernd/scopes/ernd-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Fintech
- Credit Cards
- Corporate Cards
- Rewards
- Artificial Intelligence
- Payments
token_bound: false
token_urls: []
---
