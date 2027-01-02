---
api_specs:
- filename: prospy-io-alerts-api-openapi.yml
  format: yaml
  label: Prospy Alerts API
  slug: prospy-io-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-alerts-api-openapi.yml
- filename: prospy-io-categories-api-openapi.yml
  format: yaml
  label: Prospy Categories API
  slug: prospy-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-categories-api-openapi.yml
- filename: prospy-io-keyword-groups-api-openapi.yml
  format: yaml
  label: Prospy Keyword Groups API
  slug: prospy-io-keyword-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-keyword-groups-api-openapi.yml
- filename: prospy-io-keywords-api-openapi.yml
  format: yaml
  label: Prospy Keywords API
  slug: prospy-io-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-keywords-api-openapi.yml
- filename: prospy-io-me-api-openapi.yml
  format: yaml
  label: Prospy Me API
  slug: prospy-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-me-api-openapi.yml
- filename: prospy-io-mentions-api-openapi.yml
  format: yaml
  label: Prospy Mentions API
  slug: prospy-io-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-mentions-api-openapi.yml
- filename: prospy-io-projects-api-openapi.yml
  format: yaml
  label: Prospy Projects API
  slug: prospy-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-projects-api-openapi.yml
- filename: prospy-io-saved-views-api-openapi.yml
  format: yaml
  label: Prospy Saved Views API
  slug: prospy-io-saved-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-saved-views-api-openapi.yml
- filename: prospy-io-webhook-deliveries-api-openapi.yml
  format: yaml
  label: Prospy Webhook Deliveries API
  slug: prospy-io-webhook-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-webhook-deliveries-api-openapi.yml
- filename: prospy-io-webhooks-api-openapi.yml
  format: yaml
  label: Prospy Webhooks API
  slug: prospy-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospy-io/openapi/prospy-io-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://prospy.io/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Prospy Scopes
name_suffix: OAuth Scopes
note: Scopes apply to the OAuth 2.1 flow used by the MCP server. API keys carry an equivalent read or full scope.
oauth_evidence: true
overview: 'Prospy publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Prospy API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Prospy
provider_slug: prospy-io
schemes: []
scope_count: 2
scope_names:
- prospy:read
- prospy:write
scopes:
- description: Read access; read-scope credentials only see read tools / GET requests.
  flows: []
  scope: prospy:read
- description: Write access; writes need a full-scope credential and the editor role.
  flows: []
  scope: prospy:write
slug: prospy-io-scopes
source_filename: prospy-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://prospy.io/.well-known/oauth-authorization-server\n- https://prospy.io/.well-known/oauth-protected-resource\n- https://prospy.io/docs/mcp.md\ndocs: https://prospy.io/docs/mcp\nscopes:\n- name: prospy:read\n  description: Read access; read-scope credentials only see read tools / GET requests.\n- name: prospy:write\n  description: Write access; writes need a full-scope credential and the editor role.\nnote: Scopes apply to the OAuth 2.1 flow used by the MCP server. API keys carry an equivalent read or full scope.\n"
source_yaml_url: https://artifacts.apis.io/prospy-io/scopes/prospy-io-scopes.yml
summary_line: 2 scopes
tags:
- Social Listening
- Lead Generation
- Brand Monitoring
- AI Search Visibility
- Reddit
- MCP
- Webhook
- Marketing
token_bound: false
token_urls: []
---
