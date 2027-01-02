---
api_specs:
- filename: alls-well-io-badges-api-openapi.yml
  format: yaml
  label: All's Well Badges API
  slug: alls-well-io-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-badges-api-openapi.yml
- filename: alls-well-io-checks-api-openapi.yml
  format: yaml
  label: All's Well Checks API
  slug: alls-well-io-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-checks-api-openapi.yml
- filename: alls-well-io-heartbeats-api-openapi.yml
  format: yaml
  label: All's Well Heartbeats API
  slug: alls-well-io-heartbeats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-heartbeats-api-openapi.yml
- filename: alls-well-io-incidents-api-openapi.yml
  format: yaml
  label: All's Well Incidents API
  slug: alls-well-io-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-incidents-api-openapi.yml
- filename: alls-well-io-monitors-api-openapi.yml
  format: yaml
  label: All's Well Monitors API
  slug: alls-well-io-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-monitors-api-openapi.yml
- filename: alls-well-io-notification-contacts-api-openapi.yml
  format: yaml
  label: All's Well Notification contacts API
  slug: alls-well-io-notification-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-notification-contacts-api-openapi.yml
- filename: alls-well-io-projects-api-openapi.yml
  format: yaml
  label: All's Well Projects API
  slug: alls-well-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-projects-api-openapi.yml
- filename: alls-well-io-teams-api-openapi.yml
  format: yaml
  label: All's Well Teams API
  slug: alls-well-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-teams-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: All's Well Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'All''s Well publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the All''s Well API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: All's Well
provider_slug: alls-well-io
schemes: []
scope_count: 1
scope_names:
- mcp:use
scopes:
- description: Use the All's Well MCP server on behalf of the signed-in person for the team chosen at sign-in (scopes_supported in both RFC 9728 and RFC 8414 metadata).
  flows: []
  scope: mcp:use
slug: alls-well-io-scopes
source_filename: alls-well-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://alls-well.io/.well-known/oauth-protected-resource\n- https://alls-well.io/.well-known/oauth-authorization-server\napplies_to: MCP server (https://alls-well.io/mcp); the REST API uses team API tokens, not OAuth\nscopes:\n- name: mcp:use\n  description: Use the All's Well MCP server on behalf of the signed-in person for the team chosen at sign-in (scopes_supported in both RFC 9728 and RFC 8414 metadata).\nauthorization_server:\n  issuer: https://alls-well.io\n  authorization_endpoint: https://alls-well.io/oauth/authorize\n  token_endpoint: https://alls-well.io/oauth/token\n  registration_endpoint: https://alls-well.io/oauth/register\n  pkce:\n  - S256\n  grant_types:\n  - authorization_code\n  - refresh_token\n"
source_yaml_url: https://artifacts.apis.io/alls-well-io/scopes/alls-well-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Uptime Monitoring
- Status Pages
- Incident Management
- Heartbeat Monitoring
- SSL Monitoring
- Observability
- MCP
- Alerting
token_bound: false
token_urls: []
---
