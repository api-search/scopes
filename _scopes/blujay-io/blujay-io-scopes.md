---
api_specs:
- filename: blujay-io-attachments-api-openapi.yml
  format: yaml
  label: Blujay Attachments API
  slug: blujay-io-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-attachments-api-openapi.yml
- filename: blujay-io-auth-api-openapi.yml
  format: yaml
  label: Blujay Auth API
  slug: blujay-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-auth-api-openapi.yml
- filename: blujay-io-calls-api-openapi.yml
  format: yaml
  label: Blujay Calls API
  slug: blujay-io-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-calls-api-openapi.yml
- filename: blujay-io-capability-api-openapi.yml
  format: yaml
  label: Blujay Capability API
  slug: blujay-io-capability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-capability-api-openapi.yml
- filename: blujay-io-chats-api-openapi.yml
  format: yaml
  label: Blujay Chats API
  slug: blujay-io-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-chats-api-openapi.yml
- filename: blujay-io-contacts-api-openapi.yml
  format: yaml
  label: Blujay Contacts API
  slug: blujay-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-contacts-api-openapi.yml
- filename: blujay-io-messages-api-openapi.yml
  format: yaml
  label: Blujay Messages API
  slug: blujay-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-messages-api-openapi.yml
- filename: blujay-io-partners-api-openapi.yml
  format: yaml
  label: Blujay Partners API
  slug: blujay-io-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-partners-api-openapi.yml
- filename: blujay-io-phone-numbers-api-openapi.yml
  format: yaml
  label: Blujay Phone Numbers API
  slug: blujay-io-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-phone-numbers-api-openapi.yml
- filename: blujay-io-team-members-api-openapi.yml
  format: yaml
  label: Blujay Team Members API
  slug: blujay-io-team-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-team-members-api-openapi.yml
- filename: blujay-io-vcards-api-openapi.yml
  format: yaml
  label: Blujay V Cards API
  slug: blujay-io-vcards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-vcards-api-openapi.yml
- filename: blujay-io-webhooks-api-openapi.yml
  format: yaml
  label: Blujay Webhooks API
  slug: blujay-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-webhooks-api-openapi.yml
- filename: blujay-io-workflows-api-openapi.yml
  format: yaml
  label: Blujay Workflows API
  slug: blujay-io-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-workflows-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.blujay.io/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Blujay Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Blujay publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Blujay API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Blujay
provider_slug: blujay-io
schemes: []
scope_count: 6
scope_names:
- workspace:read
- phone_numbers:read
- messages:read
- messages:send
- contacts:read
- contacts:write
scopes:
- description: ''
  flows: []
  scope: workspace:read
- description: ''
  flows: []
  scope: phone_numbers:read
- description: ''
  flows: []
  scope: messages:read
- description: ''
  flows: []
  scope: messages:send
- description: ''
  flows: []
  scope: contacts:read
- description: ''
  flows: []
  scope: contacts:write
slug: blujay-io-scopes
source_filename: blujay-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'name: Blujay OAuth scopes

  generated: ''2026-12-24''

  method: probed

  source: https://api.blujay.io/.well-known/oauth-protected-resource

  applies_to: Hosted MCP server https://api.blujay.io/mcp (OAuth 2.1, authorization_code + refresh_token, PKCE S256, dynamic client registration). The REST API uses a workspace bearer API key.

  authorization_server: https://api.blujay.io

  scopes:

  - name: workspace:read

  - name: phone_numbers:read

  - name: messages:read

  - name: messages:send

  - name: contacts:read

  - name: contacts:write

  docs: https://docs.blujay.io/mcp-server

  '
source_yaml_url: https://artifacts.apis.io/blujay-io/scopes/blujay-io-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Messaging
- I Message
- SMS
- RCS
- Sales
- CRM
- Webhook
- MCP
token_bound: false
token_urls: []
---
