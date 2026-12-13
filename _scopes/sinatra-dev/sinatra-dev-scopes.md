---
api_specs:
- filename: sinatra-dev-access-api-openapi.yml
  format: yaml
  label: Sinatra Access API
  slug: sinatra-dev-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-access-api-openapi.yml
- filename: sinatra-dev-billing-api-openapi.yml
  format: yaml
  label: Sinatra Billing API
  slug: sinatra-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-billing-api-openapi.yml
- filename: sinatra-dev-connectors-api-openapi.yml
  format: yaml
  label: Sinatra Connectors API
  slug: sinatra-dev-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-connectors-api-openapi.yml
- filename: sinatra-dev-integrations-api-openapi.yml
  format: yaml
  label: Sinatra Integrations API
  slug: sinatra-dev-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-integrations-api-openapi.yml
- filename: sinatra-dev-me-api-openapi.yml
  format: yaml
  label: Sinatra Me API
  slug: sinatra-dev-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-me-api-openapi.yml
- filename: sinatra-dev-messages-api-openapi.yml
  format: yaml
  label: Sinatra Messages API
  slug: sinatra-dev-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-messages-api-openapi.yml
- filename: sinatra-dev-models-api-openapi.yml
  format: yaml
  label: Sinatra Models API
  slug: sinatra-dev-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-models-api-openapi.yml
- filename: sinatra-dev-repositories-api-openapi.yml
  format: yaml
  label: Sinatra Repositories API
  slug: sinatra-dev-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-repositories-api-openapi.yml
- filename: sinatra-dev-subscriptions-api-openapi.yml
  format: yaml
  label: Sinatra Subscriptions API
  slug: sinatra-dev-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-subscriptions-api-openapi.yml
- filename: sinatra-dev-tasks-api-openapi.yml
  format: yaml
  label: Sinatra Tasks API
  slug: sinatra-dev-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-tasks-api-openapi.yml
- filename: sinatra-dev-tickets-api-openapi.yml
  format: yaml
  label: Sinatra Tickets API
  slug: sinatra-dev-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-tickets-api-openapi.yml
- filename: sinatra-dev-workspaces-api-openapi.yml
  format: yaml
  label: Sinatra Workspaces API
  slug: sinatra-dev-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-workspaces-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.sinatra.dev/auth.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Sinatra Scopes
name_suffix: OAuth Scopes
note: OAuth 2.0 (authorization_code + PKCE) is documented for the MCP server and CLI; the OpenAPI declares only bearer auth. Personal access tokens have no narrower scopes.
oauth_evidence: true
overview: 'Sinatra publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Sinatra API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Sinatra
provider_slug: sinatra-dev
schemes: []
scope_count: 2
scope_names:
- mcp
- offline_access
scopes:
- description: Use Sinatra's MCP tools as the user, with that user's role in each workspace. The narrowest scope that works.
  flows: []
  scope: mcp
- description: Accepted and ignored; every grant includes a refresh token anyway.
  flows: []
  scope: offline_access
slug: sinatra-dev-scopes
source_filename: sinatra-dev-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://www.sinatra.dev/auth.md\ndocs: https://www.sinatra.dev/auth.md\nnote: OAuth 2.0 (authorization_code + PKCE) is documented for the MCP server and CLI; the OpenAPI declares only bearer auth. Personal access tokens have no narrower scopes.\nscopes:\n- name: mcp\n  description: Use Sinatra's MCP tools as the user, with that user's role in each workspace. The narrowest scope that works.\n  scheme: oauth2\n- name: offline_access\n  description: Accepted and ignored; every grant includes a refresh token anyway.\n  scheme: oauth2\n"
source_yaml_url: https://artifacts.apis.io/sinatra-dev/scopes/sinatra-dev-scopes.yml
summary_line: 2 scopes
tags:
- Company
- AI Coding Agents
- Developer Tools
- Pull Requests
- MCP
- Code Review
- Automation
- CLI
token_bound: false
token_urls: []
---
