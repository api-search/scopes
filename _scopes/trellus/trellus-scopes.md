---
api_specs:
- filename: trellus-bootstrap-api-openapi.yml
  format: yaml
  label: Trellus Bootstrap API
  slug: trellus-bootstrap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellus/openapi/trellus-bootstrap-api-openapi.yml
- filename: trellus-get-audio-links-api-openapi.yml
  format: yaml
  label: Trellus Get Audio Links API
  slug: trellus-get-audio-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellus/openapi/trellus-get-audio-links-api-openapi.yml
- filename: trellus-metric-details-v7-api-openapi.yml
  format: yaml
  label: Trellus Metric Details V7 API
  slug: trellus-metric-details-v7-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellus/openapi/trellus-metric-details-v7-api-openapi.yml
- filename: trellus-session-api-openapi.yml
  format: yaml
  label: Trellus Session API
  slug: trellus-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellus/openapi/trellus-session-api-openapi.yml
- filename: trellus-session-list-v6-api-openapi.yml
  format: yaml
  label: Trellus Session List V6 API
  slug: trellus-session-list-v6-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellus/openapi/trellus-session-list-v6-api-openapi.yml
- filename: trellus-visible-api-openapi.yml
  format: yaml
  label: Trellus Visible API
  slug: trellus-visible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellus/openapi/trellus-visible-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.trellus.ai/developers/mcp#oauth-for-custom-clients
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Trellus Scopes
name_suffix: OAuth Scopes
note: OAuth applies to the hosted MCP server only; the Call Data API uses a per-user API key that inherits the user permissions.
oauth_evidence: true
overview: 'Trellus publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Trellus API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Trellus
provider_slug: trellus
schemes: []
scope_count: 3
scope_names:
- rpt:read
- vcc:read
- vcc:write
scopes:
- description: Read-only reporting access used by the four Trellus MCP tools.
  flows: []
  scope: rpt:read
- description: Entitled Call Center read scope, authorizable on the same endpoint for workspaces with Call Center enabled.
  flows: []
  scope: vcc:read
- description: Entitled Call Center write scope, authorizable on the same endpoint for workspaces with Call Center enabled.
  flows: []
  scope: vcc:write
slug: trellus-scopes
source_filename: trellus-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.trellus.ai/developers/mcp\n- https://mcp.trellus.ai/.well-known/oauth-authorization-server\ndocs: https://www.trellus.ai/developers/mcp#oauth-for-custom-clients\nnote: OAuth applies to the hosted MCP server only; the Call Data API uses a per-user API key that inherits the user permissions.\nscopes:\n- name: rpt:read\n  description: Read-only reporting access used by the four Trellus MCP tools.\n  surface: mcp\n- name: vcc:read\n  description: Entitled Call Center read scope, authorizable on the same endpoint for workspaces with Call Center enabled.\n  surface: mcp\n- name: vcc:write\n  description: Entitled Call Center write scope, authorizable on the same endpoint for workspaces with Call Center enabled.\n  surface: mcp\n"
source_yaml_url: https://artifacts.apis.io/trellus/scopes/trellus-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Sales
- Sales Dialer
- Telephony
- Call Analytics
- Conversation Intelligence
- AI Coaching
- MCP
- Webhook
- SDK
token_bound: false
token_urls: []
---
