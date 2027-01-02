---
authorization_urls: []
description: ''
docs: https://docs.bcdock.io/reference/api-keys/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: BCDock Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'BCDock publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the BCDock API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: BCDock
provider_slug: bcdock-io
schemes: []
scope_count: 4
scope_names:
- env:read
- env:write
- billing:write
- account:write
scopes:
- description: List environments, inspect details, read logs, stats and health; read your billing and usage.
  flows: []
  scope: env:read
- description: Create / delete / hibernate / resume environments; publish AL extensions. Includes everything env:read allows.
  flows: []
  scope: env:write
- description: Change your plan; open the billing portal; also read your billing and usage.
  flows: []
  scope: billing:write
- description: Export your account's data; request or cancel your account's deletion; revoke your company's other API keys. Carried by the bcdock auth login key, not offered in the portal.
  flows: []
  scope: account:write
slug: bcdock-io-scopes
source_filename: bcdock-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: BCDock API key scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://docs.bcdock.io/reference/api-keys/\ndocs: https://docs.bcdock.io/reference/api-keys/\nscopes:\n- name: env:read\n  description: List environments, inspect details, read logs, stats and health; read your billing and usage.\n- name: env:write\n  description: Create / delete / hibernate / resume environments; publish AL extensions. Includes everything env:read\n    allows.\n- name: billing:write\n  description: Change your plan; open the billing portal; also read your billing and usage.\n- name: account:write\n  description: Export your account's data; request or cancel your account's deletion; revoke your company's other\n    API keys. Carried by the bcdock auth login key, not offered in the portal.\nmcp_scopes_supported:\n  source: https://api.bcdock.io/.well-known/oauth-protected-resource\n  scopes:\n  - env:read\n  - env:write\n"
source_yaml_url: https://artifacts.apis.io/bcdock-io/scopes/bcdock-io-scopes.yml
summary_line: 4 scopes
tags:
- Business Central
- Microsoft Dynamics 365
- Sandbox
- Developer Tools
- CLI
- MCP
- ERP
- CI/CD
- Company
token_bound: false
token_urls: []
---
