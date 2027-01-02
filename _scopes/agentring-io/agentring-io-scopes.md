---
api_specs:
- filename: agentring-io-calls-api-openapi.yml
  format: yaml
  label: agentring Calls API
  slug: agentring-io-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentring-io/openapi/agentring-io-calls-api-openapi.yml
- filename: agentring-io-devices-api-openapi.yml
  format: yaml
  label: agentring Devices API
  slug: agentring-io-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentring-io/openapi/agentring-io-devices-api-openapi.yml
- filename: agentring-io-events-api-openapi.yml
  format: yaml
  label: agentring Events API
  slug: agentring-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentring-io/openapi/agentring-io-events-api-openapi.yml
- filename: agentring-io-messages-api-openapi.yml
  format: yaml
  label: agentring Messages API
  slug: agentring-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentring-io/openapi/agentring-io-messages-api-openapi.yml
- filename: agentring-io-pairing-api-openapi.yml
  format: yaml
  label: agentring Pairing API
  slug: agentring-io-pairing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentring-io/openapi/agentring-io-pairing-api-openapi.yml
- filename: agentring-io-system-api-openapi.yml
  format: yaml
  label: agentring System API
  slug: agentring-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentring-io/openapi/agentring-io-system-api-openapi.yml
authorization_urls: []
description: ''
docs: https://agentring.io/chatgpt
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: agentring Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'agentring publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the agentring API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: agentring
provider_slug: agentring-io
schemes: []
scope_count: 1
scope_names:
- agentring
scopes:
- description: 'The single scope for the hosted MCP server: send_message, get_replies, call and status. It cannot pair or remove phones, see the API key or change the plan (per agentring.io/chatgpt).'
  flows: []
  scope: agentring
slug: agentring-io-scopes
source_filename: agentring-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: agentring OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://agentring.io/.well-known/oauth-authorization-server\n- https://agentring.io/.well-known/oauth-protected-resource\n- https://agentring.io/chatgpt\ndocs: https://agentring.io/chatgpt\nscopes:\n- name: agentring\n  description: 'The single scope for the hosted MCP server: send_message, get_replies, call and status. It cannot\n    pair or remove phones, see the API key or change the plan (per agentring.io/chatgpt).'\n"
source_yaml_url: https://artifacts.apis.io/agentring-io/scopes/agentring-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- AI Agents
- MCP
- Voice AI
- Notification
- Phone Calls
- VoIP
- Open Source
- Developer Tools
token_bound: false
token_urls: []
---
