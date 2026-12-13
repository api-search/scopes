---
api_specs:
- filename: postbot-cz-balance-api-openapi.yml
  format: yaml
  label: Postbot Balance API
  slug: postbot-cz-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-balance-api-openapi.yml
- filename: postbot-cz-keys-api-openapi.yml
  format: yaml
  label: Postbot Keys API
  slug: postbot-cz-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-keys-api-openapi.yml
- filename: postbot-cz-oneoff-api-openapi.yml
  format: yaml
  label: Postbot Oneoff API
  slug: postbot-cz-oneoff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-oneoff-api-openapi.yml
- filename: postbot-cz-order-status-api-openapi.yml
  format: yaml
  label: Postbot Order Status API
  slug: postbot-cz-order-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-order-status-api-openapi.yml
- filename: postbot-cz-orders-api-openapi.yml
  format: yaml
  label: Postbot Orders API
  slug: postbot-cz-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-orders-api-openapi.yml
- filename: postbot-cz-preview-api-openapi.yml
  format: yaml
  label: Postbot Preview API
  slug: postbot-cz-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-preview-api-openapi.yml
- filename: postbot-cz-send-api-openapi.yml
  format: yaml
  label: Postbot Send API
  slug: postbot-cz-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-send-api-openapi.yml
- filename: postbot-cz-top-up-api-openapi.yml
  format: yaml
  label: Postbot Top Up API
  slug: postbot-cz-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-top-up-api-openapi.yml
authorization_urls:
- https://postbot.cz/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Postbot Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Postbot publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Postbot API on a user''s behalf.


  Tokens are issued from https://postbot.cz/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Postbot
provider_slug: postbot-cz
schemes:
- description: OAuth 2.1 authorization code flow. PKCE accepts S256 only, and a public client must use it. Register a client at https://postbot.cz/oauth/register. In this API only POST /keys takes an OAuth access token; the other operations take an API key. The same scopes gate the MCP tools at https://postbot.cz/mcp.
  flows:
  - authorizationUrl: https://postbot.cz/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://postbot.cz/oauth/token
  name: oauth2
  source: openapi/postbot-cz-openapi.json
scope_count: 2
scope_names:
- letters:read
- letters:send
scopes:
- description: Read the status of the account's Letters.
  flows:
  - authorizationCode
  scope: letters:read
- description: Send Letters, which spends the account's prepaid CZK credit, and mint an API key.
  flows:
  - authorizationCode
  scope: letters:send
slug: postbot-cz-scopes
source_filename: postbot-cz-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/postbot-cz-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/postbot-cz-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://postbot.cz/oauth/authorize\n    tokenUrl: https://postbot.cz/oauth/token\n  description: OAuth 2.1 authorization code flow. PKCE accepts S256 only, and a public client\n    must use it. Register a client at https://postbot.cz/oauth/register. In this API only POST\n    /keys takes an OAuth access token; the other operations take an API key. The same scopes\n    gate the MCP tools at https://postbot.cz/mcp.\nscopes:\n- scope: letters:read\n  description: Read the status of the account's Letters.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/postbot-cz-openapi.json\n- scope: letters:send\n  description: Send Letters, which spends the account's prepaid CZK credit, and mint an API\n    key.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/postbot-cz-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/postbot-cz/scopes/postbot-cz-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Company
- Mail
- Czech Republic
- CLI
token_bound: false
token_urls:
- https://postbot.cz/oauth/token
---
