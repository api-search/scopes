---
authorization_urls: []
description: ''
docs: https://orinyx.io/docs/tools
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Orinyx Scopes
name_suffix: OAuth Scopes
note: Scope names are verbatim from the served metadata; descriptions are not published, and the docs state CLI login grants verification and Arena scopes, never exam scopes.
oauth_evidence: true
overview: 'Orinyx publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Orinyx API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Orinyx
provider_slug: orinyx-io
schemes: []
scope_count: 6
scope_names:
- verify:read
- verify:write
- benchmark:read
- benchmark:write
- arena:read
- arena:write
scopes:
- description: Read verification runs (scopes_supported in protected-resource metadata).
  flows: []
  scope: verify:read
- description: Run verifications (scopes_supported in protected-resource metadata).
  flows: []
  scope: verify:write
- description: scopes_supported in protected-resource metadata; exam/benchmark tools are for product accounts.
  flows: []
  scope: benchmark:read
- description: scopes_supported in protected-resource metadata; exam/benchmark tools are for product accounts.
  flows: []
  scope: benchmark:write
- description: scopes_supported in protected-resource metadata; Arena is an invite-only preview.
  flows: []
  scope: arena:read
- description: scopes_supported in protected-resource metadata; Arena is an invite-only preview.
  flows: []
  scope: arena:write
slug: orinyx-io-scopes
source_filename: orinyx-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-25''

  method: probed

  source: https://orinyx-mcp.fly.dev/.well-known/oauth-protected-resource/mcp

  docs: https://orinyx.io/docs/tools

  scopes:

  - {name: ''verify:read'', description: ''Read verification runs (scopes_supported in protected-resource metadata).''}

  - {name: ''verify:write'', description: ''Run verifications (scopes_supported in protected-resource metadata).''}

  - {name: ''benchmark:read'', description: ''scopes_supported in protected-resource metadata; exam/benchmark tools are for product accounts.''}

  - {name: ''benchmark:write'', description: ''scopes_supported in protected-resource metadata; exam/benchmark tools are for product accounts.''}

  - {name: ''arena:read'', description: ''scopes_supported in protected-resource metadata; Arena is an invite-only preview.''}

  - {name: ''arena:write'', description: ''scopes_supported in protected-resource metadata; Arena is an invite-only preview.''}

  note: Scope names are verbatim from the served metadata; descriptions are not published, and the docs state CLI login grants verification and Arena scopes, never exam scopes.

  '
source_yaml_url: https://artifacts.apis.io/orinyx-io/scopes/orinyx-io-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Healthcare
- Artificial Intelligence
- MCP
- AI Safety
- Medication Safety
- FDA
- Verification
- Open Source
token_bound: false
token_urls: []
---
