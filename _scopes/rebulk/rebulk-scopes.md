---
api_specs:
- filename: rebulk-alert-rules-api-openapi.yml
  format: yaml
  label: Rebulk Alert Rules API
  slug: rebulk-alert-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-alert-rules-api-openapi.yml
- filename: rebulk-authentication-api-openapi.yml
  format: yaml
  label: Rebulk Authentication API
  slug: rebulk-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-authentication-api-openapi.yml
- filename: rebulk-blueprint-api-openapi.yml
  format: yaml
  label: Rebulk Blueprint API
  slug: rebulk-blueprint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-blueprint-api-openapi.yml
- filename: rebulk-content-api-openapi.yml
  format: yaml
  label: Rebulk Content API
  slug: rebulk-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-content-api-openapi.yml
- filename: rebulk-customer-portal-api-openapi.yml
  format: yaml
  label: Rebulk Customer Portal API
  slug: rebulk-customer-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-customer-portal-api-openapi.yml
- filename: rebulk-deliveries-api-openapi.yml
  format: yaml
  label: Rebulk Deliveries API
  slug: rebulk-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-deliveries-api-openapi.yml
- filename: rebulk-docs-api-openapi.yml
  format: yaml
  label: Rebulk Docs API
  slug: rebulk-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-docs-api-openapi.yml
- filename: rebulk-ingest-api-openapi.yml
  format: yaml
  label: Rebulk Ingest API
  slug: rebulk-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-ingest-api-openapi.yml
- filename: rebulk-lead-intake-api-openapi.yml
  format: yaml
  label: Rebulk Lead intake API
  slug: rebulk-lead-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-lead-intake-api-openapi.yml
- filename: rebulk-materials-api-openapi.yml
  format: yaml
  label: Rebulk Materials API
  slug: rebulk-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-materials-api-openapi.yml
- filename: rebulk-notifications-api-openapi.yml
  format: yaml
  label: Rebulk Notifications API
  slug: rebulk-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-notifications-api-openapi.yml
- filename: rebulk-push-devices-api-openapi.yml
  format: yaml
  label: Rebulk Push Devices API
  slug: rebulk-push-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-push-devices-api-openapi.yml
- filename: rebulk-reference-api-openapi.yml
  format: yaml
  label: Rebulk Reference API
  slug: rebulk-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-reference-api-openapi.yml
- filename: rebulk-sites-api-openapi.yml
  format: yaml
  label: Rebulk Sites API
  slug: rebulk-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-sites-api-openapi.yml
- filename: rebulk-usage-api-openapi.yml
  format: yaml
  label: Rebulk Usage API
  slug: rebulk-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-usage-api-openapi.yml
- filename: rebulk-webhooks-api-openapi.yml
  format: yaml
  label: Rebulk Webhooks API
  slug: rebulk-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Rebulk Scopes
name_suffix: OAuth Scopes
note: The Rail & Transload REST API declares no oauth2 security scheme; OAuth applies only to the MCP server.
oauth_evidence: true
overview: 'Rebulk publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Rebulk API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Rebulk
provider_slug: rebulk
schemes: []
scope_count: 1
scope_names:
- mcp
scopes:
- description: Access to the Rebulk MCP server at https://app.rebulk.com/api/mcp (the only scope in scopes_supported of both the protected-resource and authorization-server metadata).
  flows: []
  scope: mcp
slug: rebulk-scopes
source_filename: rebulk-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Rebulk OAuth scopes\ngenerated: '2026-12-23'\nmethod: probed\nsource: https://app.rebulk.com/.well-known/oauth-authorization-server\nscopes:\n- name: mcp\n  description: Access to the Rebulk MCP server at https://app.rebulk.com/api/mcp (the only scope in scopes_supported of both the protected-resource and authorization-server metadata).\n  api: rebulk:mcp-server\nnote: The Rail & Transload REST API declares no oauth2 security scheme; OAuth applies only to the MCP server.\n"
source_yaml_url: https://artifacts.apis.io/rebulk/scopes/rebulk-scopes.yml
summary_line: 1 scope
tags:
- Company
- Rail
- Logistics
- Transload
- Bulk Materials
- Supply Chain
- Inventory
- Y Combinator
- MCP
token_bound: false
token_urls: []
---
