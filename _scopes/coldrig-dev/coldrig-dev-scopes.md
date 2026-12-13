---
api_specs:
- filename: coldrig-dev-account-api-openapi.yml
  format: yaml
  label: Coldrig Account API
  slug: coldrig-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coldrig-dev/openapi/coldrig-dev-account-api-openapi.yml
- filename: coldrig-dev-bootstrap-api-openapi.yml
  format: yaml
  label: Coldrig Bootstrap API
  slug: coldrig-dev-bootstrap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coldrig-dev/openapi/coldrig-dev-bootstrap-api-openapi.yml
- filename: coldrig-dev-byo-domains-api-openapi.yml
  format: yaml
  label: Coldrig Byo Domains API
  slug: coldrig-dev-byo-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coldrig-dev/openapi/coldrig-dev-byo-domains-api-openapi.yml
- filename: coldrig-dev-campaigns-api-openapi.yml
  format: yaml
  label: Coldrig Campaigns API
  slug: coldrig-dev-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coldrig-dev/openapi/coldrig-dev-campaigns-api-openapi.yml
- filename: coldrig-dev-compliance-api-openapi.yml
  format: yaml
  label: Coldrig Compliance API
  slug: coldrig-dev-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coldrig-dev/openapi/coldrig-dev-compliance-api-openapi.yml
- filename: coldrig-dev-dashboard-api-openapi.yml
  format: yaml
  label: Coldrig Dashboard API
  slug: coldrig-dev-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coldrig-dev/openapi/coldrig-dev-dashboard-api-openapi.yml
- filename: coldrig-dev-inbox-api-openapi.yml
  format: yaml
  label: Coldrig Inbox API
  slug: coldrig-dev-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coldrig-dev/openapi/coldrig-dev-inbox-api-openapi.yml
- filename: coldrig-dev-infrastructure-api-openapi.yml
  format: yaml
  label: Coldrig Infrastructure API
  slug: coldrig-dev-infrastructure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coldrig-dev/openapi/coldrig-dev-infrastructure-api-openapi.yml
- filename: coldrig-dev-leads-api-openapi.yml
  format: yaml
  label: Coldrig Leads API
  slug: coldrig-dev-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coldrig-dev/openapi/coldrig-dev-leads-api-openapi.yml
- filename: coldrig-dev-messages-api-openapi.yml
  format: yaml
  label: Coldrig Messages API
  slug: coldrig-dev-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coldrig-dev/openapi/coldrig-dev-messages-api-openapi.yml
- filename: coldrig-dev-sandbox-api-openapi.yml
  format: yaml
  label: Coldrig Sandbox API
  slug: coldrig-dev-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coldrig-dev/openapi/coldrig-dev-sandbox-api-openapi.yml
- filename: coldrig-dev-webhooks-api-openapi.yml
  format: yaml
  label: Coldrig Webhooks API
  slug: coldrig-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coldrig-dev/openapi/coldrig-dev-webhooks-api-openapi.yml
authorization_urls: []
description: The OAuth ("Sign in with Coldrig") scopes advertised by the provider's documented authorization-server metadata (HTTP 200). OAuth applies to the hosted MCP endpoint only. The OpenAPI contract declares no oauth2 scheme. A connected app "has the same power as the key on the hosted MCP endpoint, including spending money" (https://coldrig.dev/security).
docs: https://coldrig.dev/llms-full.txt
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Coldrig Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Coldrig publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Coldrig API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Coldrig
provider_slug: coldrig-dev
schemes: []
scope_count: 2
scope_names:
- coldrig
- offline_access
scopes:
- description: Full account access on the MCP endpoint, equivalent to the API key. The provider documents no finer-grained scopes.
  flows: []
  scope: coldrig
- description: Issues a refresh token (grant_types_supported includes refresh_token).
  flows: []
  scope: offline_access
slug: coldrig-dev-scopes
source_filename: coldrig-dev-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: probed\nsource: https://api.coldrig.dev/.well-known/oauth-authorization-server\ndocs: https://coldrig.dev/llms-full.txt\ndescription: The OAuth (\"Sign in with Coldrig\") scopes advertised by the provider's documented authorization-server metadata (HTTP 200). OAuth applies to the hosted MCP endpoint only. The OpenAPI contract declares no oauth2 scheme. A connected app \"has the same power as the key on the hosted MCP endpoint, including spending money\" (https://coldrig.dev/security).\nscopes:\n- name: coldrig\n  description: Full account access on the MCP endpoint, equivalent to the API key. The provider documents no finer-grained scopes.\n- name: offline_access\n  description: Issues a refresh token (grant_types_supported includes refresh_token).\n"
source_yaml_url: https://artifacts.apis.io/coldrig-dev/scopes/coldrig-dev-scopes.yml
summary_line: 2 scopes
tags:
- Cold Email
- Outreach
- AI Agents
- Email Infrastructure
token_bound: false
token_urls: []
---
