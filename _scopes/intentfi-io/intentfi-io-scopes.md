---
api_specs:
- filename: intentfi-io-access-api-openapi.yml
  format: yaml
  label: IntentFi Access API
  slug: intentfi-io-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intentfi-io/openapi/intentfi-io-access-api-openapi.yml
- filename: intentfi-io-changes-api-openapi.yml
  format: yaml
  label: IntentFi Changes API
  slug: intentfi-io-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intentfi-io/openapi/intentfi-io-changes-api-openapi.yml
- filename: intentfi-io-reads-api-openapi.yml
  format: yaml
  label: IntentFi Reads API
  slug: intentfi-io-reads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intentfi-io/openapi/intentfi-io-reads-api-openapi.yml
authorization_urls:
- https://mcp.intentfi.io/authorize
description: ''
docs: https://intentfi.io/SKILL.md
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: IntentFi Scopes
name_suffix: OAuth Scopes
note: The MCP protected-resource metadata (HTTP 200) lists scopes_supported [account:read, tasks:write]; SKILL.md names them as "Read or Work on tasks access, revocable anytime on Connections".
oauth_evidence: true
overview: 'IntentFi publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the IntentFi API on a user''s behalf.


  Tokens are issued from https://mcp.intentfi.io/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: IntentFi
provider_slug: intentfi-io
schemes:
- flows:
  - authorizationUrl: https://mcp.intentfi.io/authorize
    flow: authorizationCode
    tokenUrl: https://mcp.intentfi.io/token
  name: oauth2
  source: openapi/intentfi-io-openapi.yml
scope_count: 2
scope_names:
- account:read
- tasks:write
scopes:
- description: 'Read the account: tasks, holdings, wallets, keys, grants and settings.'
  flows:
  - authorizationCode
  scope: account:read
- description: 'Start, plan and answer tasks. Moves no money on its own: a send is approved only as its task''s view offers.'
  flows:
  - authorizationCode
  scope: tasks:write
slug: intentfi-io-scopes
source_filename: intentfi-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://mcp.intentfi.io/.well-known/oauth-protected-resource/mcp\n- https://intentfi.io/SKILL.md\n- openapi/intentfi-io-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/intentfi-io-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://mcp.intentfi.io/authorize\n    tokenUrl: https://mcp.intentfi.io/token\nscopes:\n- scope: account:read\n  description: 'Read the account: tasks, holdings, wallets, keys, grants and settings.'\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/intentfi-io-openapi.yml\n- scope: tasks:write\n  description: 'Start, plan and answer tasks. Moves no money on its own: a send is approved only as its task''s view offers.'\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/intentfi-io-openapi.yml\ndocs: https://intentfi.io/SKILL.md\nnote: The MCP protected-resource metadata (HTTP 200) lists scopes_supported [account:read, tasks:write]; SKILL.md names them\
  \ as \"Read or Work on tasks access, revocable anytime on Connections\".\n"
source_yaml_url: https://artifacts.apis.io/intentfi-io/scopes/intentfi-io-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Company
- DeFi
- Cryptocurrency
- Blockchain
- MCP
- Agents
- x402
- Payments
- Lending
- Swap
token_bound: false
token_urls:
- https://mcp.intentfi.io/token
---
