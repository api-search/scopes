---
api_specs:
- filename: parsewise-agents-api-openapi.yml
  format: yaml
  label: Parsewise Agents API
  slug: parsewise-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-agents-api-openapi.yml
- filename: parsewise-dimensions-api-openapi.yml
  format: yaml
  label: Parsewise Dimensions API
  slug: parsewise-dimensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-dimensions-api-openapi.yml
- filename: parsewise-documents-api-openapi.yml
  format: yaml
  label: Parsewise Documents API
  slug: parsewise-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-documents-api-openapi.yml
- filename: parsewise-extract-api-openapi.yml
  format: yaml
  label: Parsewise Extract API
  slug: parsewise-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-extract-api-openapi.yml
- filename: parsewise-extractions-api-openapi.yml
  format: yaml
  label: Parsewise Extractions API
  slug: parsewise-extractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-extractions-api-openapi.yml
- filename: parsewise-file-edit-api-openapi.yml
  format: yaml
  label: Parsewise File Edit API
  slug: parsewise-file-edit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-file-edit-api-openapi.yml
- filename: parsewise-projects-api-openapi.yml
  format: yaml
  label: Parsewise Projects API
  slug: parsewise-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-projects-api-openapi.yml
- filename: parsewise-results-api-openapi.yml
  format: yaml
  label: Parsewise Results API
  slug: parsewise-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-results-api-openapi.yml
- filename: parsewise-tags-api-openapi.yml
  format: yaml
  label: Parsewise Tags API
  slug: parsewise-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-tags-api-openapi.yml
- filename: parsewise-webhooks-api-openapi.yml
  format: yaml
  label: Parsewise Webhooks API
  slug: parsewise-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-webhooks-api-openapi.yml
- filename: parsewise-workflows-api-openapi.yml
  format: yaml
  label: Parsewise Workflows API
  slug: parsewise-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-workflows-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.parsewise.ai/parsewise-mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Parsewise Scopes
name_suffix: OAuth Scopes
note: The REST OpenAPI declares only an apiKey scheme; OAuth applies to the hosted MCP server. Scopes are read from the anonymous protected-resource and authorization-server metadata documents.
oauth_evidence: true
overview: 'Parsewise publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Parsewise API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Parsewise
provider_slug: parsewise
schemes: []
scope_count: 5
scope_names:
- mcp:access
- openid
- profile
- email
- offline_access
scopes:
- description: Access to the Parsewise MCP server (scopes_supported in the protected-resource metadata).
  flows: []
  scope: mcp:access
- description: OpenID Connect sign-in (authorization-server scopes_supported).
  flows: []
  scope: openid
- description: OIDC profile claims (authorization-server scopes_supported).
  flows: []
  scope: profile
- description: OIDC email claim (authorization-server scopes_supported).
  flows: []
  scope: email
- description: Refresh tokens (authorization-server scopes_supported).
  flows: []
  scope: offline_access
slug: parsewise-scopes
source_filename: parsewise-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: https://api.parsewise.ai/.well-known/oauth-protected-resource/mcp\ndocs: https://docs.parsewise.ai/parsewise-mcp\nnote: The REST OpenAPI declares only an apiKey scheme; OAuth applies to the hosted MCP server. Scopes are read from the anonymous protected-resource and authorization-server metadata documents.\nscopes:\n- name: mcp:access\n  description: Access to the Parsewise MCP server (scopes_supported in the protected-resource metadata).\n  surface: https://api.parsewise.ai/mcp\n- name: openid\n  description: OpenID Connect sign-in (authorization-server scopes_supported).\n- name: profile\n  description: OIDC profile claims (authorization-server scopes_supported).\n- name: email\n  description: OIDC email claim (authorization-server scopes_supported).\n- name: offline_access\n  description: Refresh tokens (authorization-server scopes_supported).\n"
source_yaml_url: https://artifacts.apis.io/parsewise/scopes/parsewise-scopes.yml
summary_line: 5 scopes
tags:
- Insurance
- Underwriting
- Claims
- Portfolio Analytics
- Artificial Intelligence
- Brokerage
- MGAs
token_bound: false
token_urls: []
---
