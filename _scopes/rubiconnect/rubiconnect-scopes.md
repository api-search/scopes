---
api_specs:
- filename: rubiconnect-campaigns-api-openapi.yml
  format: yaml
  label: RubiConnect Campaigns API
  slug: rubiconnect-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubiconnect/openapi/rubiconnect-campaigns-api-openapi.yml
- filename: rubiconnect-capabilities-api-openapi.yml
  format: yaml
  label: RubiConnect Capabilities API
  slug: rubiconnect-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubiconnect/openapi/rubiconnect-capabilities-api-openapi.yml
- filename: rubiconnect-messages-api-openapi.yml
  format: yaml
  label: RubiConnect Messages API
  slug: rubiconnect-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubiconnect/openapi/rubiconnect-messages-api-openapi.yml
- filename: rubiconnect-webhooks-api-openapi.yml
  format: yaml
  label: RubiConnect Webhooks API
  slug: rubiconnect-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubiconnect/openapi/rubiconnect-webhooks-api-openapi.yml
- filename: rubiconnect-flows-api-openapi.yml
  format: yaml
  label: RubiConnect Flows API
  slug: rubiconnect-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubiconnect/openapi/rubiconnect-flows-api-openapi.yml
authorization_urls:
- https://console.rubiconnect.com/en/authorize
description: ''
docs: https://github.com/zarelan/rubiconnect-mcp/blob/main/README.md#-authentication-oauth-21--least-privilege-scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: RubiConnect Scopes
name_suffix: OAuth Scopes
note: 'OAuth 2.1 authorization-code flow with mandatory S256 PKCE, declared in the REST OpenAPI (OAuth2 scheme) and the served authorization-server metadata (scopes_supported: mcp:read, mcp:write, mcp).'
oauth_evidence: true
overview: 'RubiConnect publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the RubiConnect API on a user''s behalf.


  Tokens are issued from https://console.rubiconnect.com/api/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: RubiConnect
provider_slug: rubiconnect
schemes: []
scope_count: 3
scope_names:
- mcp:read
- mcp:write
- mcp
scopes:
- description: Read-only access to workspace agents, templates, conversation flows, campaigns, inbox transcripts, capability checks, and analytics (16 MCP tools).
  flows: []
  scope: mcp:read
- description: Write access to dispatch messages, create/submit templates, build/clone/update/trigger conversation flows, and orchestrate campaigns.
  flows: []
  scope: mcp:write
- description: Full read and write access to all 26 MCP tools and outbound messaging endpoints.
  flows: []
  scope: mcp
slug: rubiconnect-scopes
source_filename: rubiconnect-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: searched\nsource: https://console.rubiconnect.com/openapi.json (components.securitySchemes.OAuth2) + https://console.rubiconnect.com/.well-known/oauth-authorization-server + https://github.com/zarelan/rubiconnect-mcp/blob/main/README.md\nnote: 'OAuth 2.1 authorization-code flow with mandatory S256 PKCE, declared in the REST OpenAPI (OAuth2 scheme) and the served authorization-server metadata (scopes_supported: mcp:read, mcp:write, mcp).'\nauthorization_endpoint: https://console.rubiconnect.com/en/authorize\ntoken_endpoint: https://console.rubiconnect.com/api/oauth/token\nscopes:\n- name: mcp:read\n  description: Read-only access to workspace agents, templates, conversation flows, campaigns, inbox transcripts, capability checks, and analytics (16 MCP tools).\n- name: mcp:write\n  description: Write access to dispatch messages, create/submit templates, build/clone/update/trigger conversation flows, and orchestrate campaigns.\n- name: mcp\n  description:\
  \ Full read and write access to all 26 MCP tools and outbound messaging endpoints.\nscope_count: 3\ndocs: https://github.com/zarelan/rubiconnect-mcp/blob/main/README.md#-authentication-oauth-21--least-privilege-scopes\n"
source_yaml_url: https://artifacts.apis.io/rubiconnect/scopes/rubiconnect-scopes.yml
summary_line: 3 scopes
tags:
- CPaaS
- Communications APIs
- Business Messaging
- RCS
- WhatsApp Business
- SMS
- Marketing & Campaigns
- Conversational AI
- MCP
- AI Agents
token_bound: false
token_urls:
- https://console.rubiconnect.com/api/oauth/token
---
