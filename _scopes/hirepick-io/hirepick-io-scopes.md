---
api_specs:
- filename: hirepick-io-openapi-generated.yml
  format: yaml
  label: HirePick REST API
  slug: hirepick-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hirepick-io/openapi/_ae-authored/hirepick-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://hirepick.io/docs/api#mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: HirePick Scopes
name_suffix: OAuth Scopes
note: REST API keys are not OAuth-scoped; they carry a position-access level (All positions or One position) instead.
oauth_evidence: true
overview: 'HirePick publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the HirePick API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: HirePick
provider_slug: hirepick-io
schemes: []
scope_count: 1
scope_names:
- mcp
scopes:
- description: Access to the HirePick MCP server, acting as the owner or admin who approved the assistant for the organization.
  flows: []
  scope: mcp
slug: hirepick-io-scopes
source_filename: hirepick-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://api.hirepick.io/.well-known/oauth-authorization-server\n- https://api.hirepick.io/.well-known/oauth-protected-resource/api/mcp\n- https://hirepick.io/docs/api\ndocs: https://hirepick.io/docs/api#mcp-server\nscopes:\n- name: mcp\n  description: Access to the HirePick MCP server, acting as the owner or admin who approved the assistant for the organization.\n  resource: https://api.hirepick.io/api/mcp\nnote: REST API keys are not OAuth-scoped; they carry a position-access level (All positions or One position) instead.\n"
source_yaml_url: https://artifacts.apis.io/hirepick-io/scopes/hirepick-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Hiring
- Recruiting
- AI Interviews
- CV Screening
- Human Resources
- MCP
- Webhook
token_bound: false
token_urls: []
---
