---
api_specs:
- filename: oway-authentication-api-openapi.yml
  format: yaml
  label: Oway Authentication API
  slug: oway-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oway/openapi/oway-authentication-api-openapi.yml
- filename: oway-carrier-api-api-openapi.yml
  format: yaml
  label: Oway Carrier API
  slug: oway-carrier-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oway/openapi/oway-carrier-api-api-openapi.yml
- filename: oway-shipper-api-api-openapi.yml
  format: yaml
  label: Oway Shipper API
  slug: oway-shipper-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oway/openapi/oway-shipper-api-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.oway.io/reference/gettoken
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Oway Scopes
name_suffix: OAuth Scopes
note: REST scopes are assigned to the client credentials, not requested; the token response carries them. The oway:* scopes come only from the published /.well-known/oauth-authorization-server document; their semantics are not documented.
oauth_evidence: true
overview: 'Oway publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Oway API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Oway
provider_slug: oway
schemes: []
scope_count: 7
scope_names:
- shipper
- carrier
- dev
- prod
- oway:staff
- oway:shipper
- oway:mcp
scopes:
- description: Grants access to /v1/shipper/** endpoints (returned in the token from POST /v1/auth/token).
  flows: []
  scope: shipper
- description: Grants access to /v1/carrier/** endpoints.
  flows: []
  scope: carrier
- description: Environment access (sandbox), per the OpenAPI bearerAuth description.
  flows: []
  scope: dev
- description: Environment access (production), per the OpenAPI bearerAuth description.
  flows: []
  scope: prod
- description: Listed in scopes_supported of the authorization-server metadata (MCP OAuth endpoints under /v1/mcp/oauth/).
  flows: []
  scope: oway:staff
- description: Listed in scopes_supported of the authorization-server metadata.
  flows: []
  scope: oway:shipper
- description: Listed in scopes_supported of the authorization-server metadata.
  flows: []
  scope: oway:mcp
slug: oway-scopes
source_filename: oway-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Oway OAuth scopes\ngenerated: '2026-12-23'\nmethod: searched\nsource:\n- https://docs.oway.io/reference/gettoken.md\n- https://api.oway.io/api-docs\n- https://api.oway.io/.well-known/oauth-authorization-server\ndocs: https://docs.oway.io/reference/gettoken\nscopes:\n- name: shipper\n  description: Grants access to /v1/shipper/** endpoints (returned in the token from POST /v1/auth/token).\n  surface: REST\n- name: carrier\n  description: Grants access to /v1/carrier/** endpoints.\n  surface: REST\n- name: dev\n  description: Environment access (sandbox), per the OpenAPI bearerAuth description.\n  surface: REST\n- name: prod\n  description: Environment access (production), per the OpenAPI bearerAuth description.\n  surface: REST\n- name: oway:staff\n  description: Listed in scopes_supported of the authorization-server metadata (MCP OAuth endpoints under /v1/mcp/oauth/).\n  surface: MCP OAuth\n- name: oway:shipper\n  description: Listed in scopes_supported of the authorization-server\
  \ metadata.\n  surface: MCP OAuth\n- name: oway:mcp\n  description: Listed in scopes_supported of the authorization-server metadata.\n  surface: MCP OAuth\nnote: REST scopes are assigned to the client credentials, not requested; the token response carries them. The oway:* scopes come only from the\n  published /.well-known/oauth-authorization-server document; their semantics are not documented.\n"
source_yaml_url: https://artifacts.apis.io/oway/scopes/oway-scopes.yml
summary_line: 7 scopes
tags:
- Industrial Automation
- Supply Chain
- Logistics
- Robotics
- Platform
- IOI
- Freight
- Shipping
- Webhook
token_bound: false
token_urls: []
---
