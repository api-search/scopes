---
api_specs:
- filename: terac-feasibility-api-openapi.yml
  format: yaml
  label: Terac Feasibility API
  slug: terac-feasibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terac/openapi/terac-feasibility-api-openapi.yml
- filename: terac-filters-api-openapi.yml
  format: yaml
  label: Terac Filters API
  slug: terac-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terac/openapi/terac-filters-api-openapi.yml
- filename: terac-hours-api-openapi.yml
  format: yaml
  label: Terac Hours API
  slug: terac-hours-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terac/openapi/terac-hours-api-openapi.yml
- filename: terac-opportunities-api-openapi.yml
  format: yaml
  label: Terac Opportunities API
  slug: terac-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terac/openapi/terac-opportunities-api-openapi.yml
- filename: terac-organizations-api-openapi.yml
  format: yaml
  label: Terac Organizations API
  slug: terac-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terac/openapi/terac-organizations-api-openapi.yml
- filename: terac-projects-api-openapi.yml
  format: yaml
  label: Terac Projects API
  slug: terac-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terac/openapi/terac-projects-api-openapi.yml
- filename: terac-submissions-api-openapi.yml
  format: yaml
  label: Terac Submissions API
  slug: terac-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terac/openapi/terac-submissions-api-openapi.yml
- filename: terac-webhooks-api-openapi.yml
  format: yaml
  label: Terac Webhooks API
  slug: terac-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terac/openapi/terac-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://terac.com/docs/researchers/mcp/install
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Terac Scopes
name_suffix: OAuth Scopes
note: OAuth applies to the MCP server (resource https://terac.com/api/mcp, authorization server https://terac.com/api/auth). The REST API uses organization-scoped API keys; per the errors guide, a 403 FORBIDDEN message names a missing organization permission scope, but no permission catalog is published.
oauth_evidence: true
overview: 'Terac publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Terac API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Terac
provider_slug: terac
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: profile
- description: ''
  flows: []
  scope: email
- description: ''
  flows: []
  scope: offline_access
slug: terac-scopes
source_filename: terac-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://terac.com/.well-known/oauth-authorization-server\nnote: OAuth applies to the MCP server (resource https://terac.com/api/mcp, authorization server https://terac.com/api/auth). The REST API uses organization-scoped API keys; per the errors guide, a 403 FORBIDDEN\n  message names a missing organization permission scope, but no permission catalog is published.\ndocs: https://terac.com/docs/researchers/mcp/install\nscopes:\n- name: openid\n  description: null\n- name: profile\n  description: null\n- name: email\n  description: null\n- name: offline_access\n  description: null\n"
source_yaml_url: https://artifacts.apis.io/terac/scopes/terac-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Market Research
- User Research
- Human Data
- AI Training
- Expert Network
- Participant Recruitment
- MCP
- Webhook
token_bound: false
token_urls: []
---
