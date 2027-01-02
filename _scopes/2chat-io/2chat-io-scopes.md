---
api_specs:
- filename: 2chat-io-api-openapi-generated.yml
  format: yaml
  label: 2Chat API
  slug: 2chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2chat-io/openapi/_ae-authored/2chat-io-api-openapi-generated.yml
- filename: 2chat-io-voice-sdk-openapi-generated.yml
  format: yaml
  label: 2Chat Voice SDK API
  slug: voice-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2chat-io/openapi/_ae-authored/2chat-io-voice-sdk-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://developers.2chat.co/docs/MCP/setup
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: 2Chat Scopes
name_suffix: OAuth Scopes
note: Scopes advertised by the MCP server's anonymous OAuth metadata (authorization server and protected resource documents). The REST API itself uses API keys and has no scopes.
oauth_evidence: true
overview: '2Chat publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the 2Chat API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: 2Chat
provider_slug: 2chat-io
schemes: []
scope_count: 2
scope_names:
- openid
- offline_access
scopes:
- description: OpenID Connect sign-in to the 2Chat account.
  flows: []
  scope: openid
- description: Issue refresh tokens so the MCP client stays connected.
  flows: []
  scope: offline_access
slug: 2chat-io-scopes
source_filename: 2chat-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: 2Chat MCP OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://mcp.2chat.io/.well-known/oauth-authorization-server\ndocs: https://developers.2chat.co/docs/MCP/setup\nnote: Scopes advertised by the MCP server's anonymous OAuth metadata (authorization server and protected resource documents). The REST API itself uses API keys and has no scopes.\nscopes:\n- name: openid\n  description: OpenID Connect sign-in to the 2Chat account.\n  surface: MCP\n- name: offline_access\n  description: Issue refresh tokens so the MCP client stays connected.\n  surface: MCP\n"
source_yaml_url: https://artifacts.apis.io/2chat-io/scopes/2chat-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- WhatsApp
- Messaging
- SMS
- Voice
- Phone Numbers
- Webhook
- MCP
- Customer Service
- Conversations
token_bound: false
token_urls: []
---
