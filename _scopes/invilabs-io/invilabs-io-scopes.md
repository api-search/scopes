---
api_specs:
- filename: invilabs-io-auth-api-openapi.yml
  format: yaml
  label: Invi Labs Auth API
  slug: invilabs-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invilabs-io/openapi/invilabs-io-auth-api-openapi.yml
- filename: invilabs-io-billing-api-openapi.yml
  format: yaml
  label: Invi Labs Billing API
  slug: invilabs-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invilabs-io/openapi/invilabs-io-billing-api-openapi.yml
- filename: invilabs-io-system-api-openapi.yml
  format: yaml
  label: Invi Labs System API
  slug: invilabs-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invilabs-io/openapi/invilabs-io-system-api-openapi.yml
authorization_urls: []
description: ''
docs: https://sdk.invilabs.io/guides/iphone-ai-agent-mcp/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Invi Labs Scopes
name_suffix: OAuth Scopes
note: These are API-key permissions chosen on the Invi Labs Allow page during MCP OAuth sign-in or when creating a key in the panel; the OpenAPI declares no oauth2 scheme. Workspaces are limited to 25 active keys. The authorization server metadata (scopes_supported) lists device.control and device.edit_proxy; device.upload is documented only for the local server.
oauth_evidence: true
overview: 'Invi Labs publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Invi Labs API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Invi Labs
provider_slug: invilabs-io
schemes: []
scope_count: 3
scope_names:
- device.control
- device.edit_proxy
- device.upload
scopes:
- description: Required for the MCP server / SDK to drive phones.
  flows: []
  scope: device.control
- description: Lets the agent change proxy and VPN settings.
  flows: []
  scope: device.edit_proxy
- description: Needed by phone_upload_media (local invilabs-mcp) to upload photos and videos into Photos.
  flows: []
  scope: device.upload
slug: invilabs-io-scopes
source_filename: invilabs-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://sdk.invilabs.io/guides/iphone-ai-agent-mcp/\n- https://invilabs.io/developers.md\n- https://api.invilabs.io/.well-known/oauth-authorization-server\ndocs: https://sdk.invilabs.io/guides/iphone-ai-agent-mcp/\nscopes:\n- name: device.control\n  label: Control\n  description: Required for the MCP server / SDK to drive phones.\n- name: device.edit_proxy\n  label: Edit proxy\n  description: Lets the agent change proxy and VPN settings.\n- name: device.upload\n  label: Upload files\n  description: Needed by phone_upload_media (local invilabs-mcp) to upload photos and videos into Photos.\nnote: These are API-key permissions chosen on the Invi Labs Allow page during MCP OAuth sign-in or when creating a key in the panel; the OpenAPI declares no oauth2 scheme. Workspaces are limited to 25 active keys. The authorization server metadata (scopes_supported) lists device.control and device.edit_proxy; device.upload is documented\
  \ only for the local server.\n"
source_yaml_url: https://artifacts.apis.io/invilabs-io/scopes/invilabs-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- I Phone
- Mobile Devices
- Device Automation
- MCP
- AI Agents
- Remote Access
- Python SDK
token_bound: false
token_urls: []
---
