---
api_specs:
- filename: wasync-app-account-api-openapi.yml
  format: yaml
  label: WASync Account API
  slug: wasync-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wasync-app/openapi/wasync-app-account-api-openapi.yml
- filename: wasync-app-connections-api-openapi.yml
  format: yaml
  label: WASync Connections API
  slug: wasync-app-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wasync-app/openapi/wasync-app-connections-api-openapi.yml
- filename: wasync-app-messages-api-openapi.yml
  format: yaml
  label: WASync Messages API
  slug: wasync-app-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wasync-app/openapi/wasync-app-messages-api-openapi.yml
- filename: wasync-app-reports-api-openapi.yml
  format: yaml
  label: WASync Reports API
  slug: wasync-app-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wasync-app/openapi/wasync-app-reports-api-openapi.yml
- filename: wasync-app-webhook-api-openapi.yml
  format: yaml
  label: WASync Webhook API
  slug: wasync-app-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wasync-app/openapi/wasync-app-webhook-api-openapi.yml
authorization_urls:
- https://cloudapi.wasync.app/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: WASync Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'WASync publishes 4 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the WASync API on a user''s behalf.


  Tokens are issued from https://cloudapi.wasync.app/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: WASync
provider_slug: wasync-app
schemes:
- description: 'OAuth 2.0 Authorization Code flow — **for apps that other WASync customers install**, where a third party must consent to connections they own. If you are automating your own account, use an API key instead (see `apiKey`).


    **PKCE with `S256` is required.** The token endpoint uses **`client_secret_post`** (send `client_id` + `client_secret` + `code_verifier` in the form body). Consent happens either in the connection owner''s Bitrix portal (Settings → "API & Agents": the admin enters the short code shown during authorization and picks the connections + scopes) or, for standalone workspaces, at https://developers.wasync.app/authorize.


    `access_token` TTL is 15 minutes; `refresh_token` TTL is 30 days and ROTATES on use — persist the new one atomically and never refresh concurrently.'
  flows:
  - authorizationUrl: https://cloudapi.wasync.app/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://cloudapi.wasync.app/oauth/token
  name: oauth2
  source: openapi/wasync-app-openapi.json
scope_count: 4
scope_names:
- whatsapp.events
- whatsapp.manage
- whatsapp.read
- whatsapp.send
scopes:
- description: Receive incoming messages via webhooks
  flows:
  - authorizationCode
  scope: whatsapp.events
- description: Create, inspect, restart, log out, and delete WhatsApp connections
  flows:
  - authorizationCode
  scope: whatsapp.manage
- description: Read connections and messages
  flows:
  - authorizationCode
  scope: whatsapp.read
- description: Send WhatsApp messages (text and media)
  flows:
  - authorizationCode
  scope: whatsapp.send
slug: wasync-app-scopes
source_filename: wasync-app-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/wasync-app-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/wasync-app-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://cloudapi.wasync.app/oauth/authorize\n    tokenUrl: https://cloudapi.wasync.app/oauth/token\n  description: |-\n    OAuth 2.0 Authorization Code flow — **for apps that other WASync customers install**, where a third party must consent to connections they own. If you are automating your own account, use an API key instead (see `apiKey`).\n\n    **PKCE with `S256` is required.** The token endpoint uses **`client_secret_post`** (send `client_id` + `client_secret` + `code_verifier` in the form body). Consent happens either in the connection owner's Bitrix portal (Settings → \"API & Agents\": the admin enters the short code shown during authorization and picks the connections + scopes) or, for standalone workspaces, at https://developers.wasync.app/authorize.\n\n\
  \    `access_token` TTL is 15 minutes; `refresh_token` TTL is 30 days and ROTATES on use — persist the new one atomically and never refresh concurrently.\nscopes:\n- scope: whatsapp.events\n  description: Receive incoming messages via webhooks\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/wasync-app-openapi.json\n- scope: whatsapp.manage\n  description: Create, inspect, restart, log out, and delete WhatsApp connections\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/wasync-app-openapi.json\n- scope: whatsapp.read\n  description: Read connections and messages\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/wasync-app-openapi.json\n- scope: whatsapp.send\n  description: Send WhatsApp messages (text and media)\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/wasync-app-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/wasync-app/scopes/wasync-app-scopes.yml
summary_line: 4 scopes · authorizationCode
tags:
- Company
- WhatsApp
- CRM
- Integration
- Bitrix24
- Pipedrive
token_bound: false
token_urls:
- https://cloudapi.wasync.app/oauth/token
---
