---
api_specs:
- filename: aconite-io-account-api-openapi.yml
  format: yaml
  label: Plinth Account API
  slug: aconite-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-account-api-openapi.yml
- filename: aconite-io-admin-api-openapi.yml
  format: yaml
  label: Plinth Admin API
  slug: aconite-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-admin-api-openapi.yml
- filename: aconite-io-artifacts-api-openapi.yml
  format: yaml
  label: Plinth Artifacts API
  slug: aconite-io-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-artifacts-api-openapi.yml
- filename: aconite-io-auth-api-openapi.yml
  format: yaml
  label: Plinth Auth API
  slug: aconite-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-auth-api-openapi.yml
- filename: aconite-io-comments-api-openapi.yml
  format: yaml
  label: Plinth Comments API
  slug: aconite-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-comments-api-openapi.yml
- filename: aconite-io-connections-api-openapi.yml
  format: yaml
  label: Plinth Connections API
  slug: aconite-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-connections-api-openapi.yml
- filename: aconite-io-live-editing-api-openapi.yml
  format: yaml
  label: Plinth Live editing API
  slug: aconite-io-live-editing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-live-editing-api-openapi.yml
- filename: aconite-io-reports-api-openapi.yml
  format: yaml
  label: Plinth Reports API
  slug: aconite-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-reports-api-openapi.yml
- filename: aconite-io-shared-data-api-openapi.yml
  format: yaml
  label: Plinth Shared data API
  slug: aconite-io-shared-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-shared-data-api-openapi.yml
- filename: aconite-io-sharing-api-openapi.yml
  format: yaml
  label: Plinth Sharing API
  slug: aconite-io-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-sharing-api-openapi.yml
- filename: aconite-io-viewing-api-openapi.yml
  format: yaml
  label: Plinth Viewing API
  slug: aconite-io-viewing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-viewing-api-openapi.yml
authorization_urls: []
description: ''
docs: https://plinth.aconite.io/llms.txt
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Plinth Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Plinth publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Plinth API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Plinth
provider_slug: aconite-io
schemes: []
scope_count: 4
scope_names:
- artifacts:read
- artifacts:write
- mentions
- mentions:watch
scopes:
- description: ''
  flows: []
  scope: artifacts:read
- description: ''
  flows: []
  scope: artifacts:write
- description: ''
  flows: []
  scope: mentions
- description: ''
  flows: []
  scope: mentions:watch
slug: aconite-io-scopes
source_filename: aconite-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://plinth.aconite.io/.well-known/oauth-authorization-server\n- https://plinth.aconite.io/.well-known/oauth-protected-resource/mcp\n- openapi/aconite-io-plinth-openapi.yml\ndocs: https://plinth.aconite.io/llms.txt\nname: Plinth OAuth scopes\nscopes:\n- name: artifacts:read\n  source: authorization server metadata scopes_supported\n- name: artifacts:write\n  source: authorization server metadata scopes_supported\n- name: mentions\n  source: authorization server metadata scopes_supported\n- name: mentions:watch\n  source: OpenAPI bearerAuth description (not in the authorization server scopes_supported list)\n"
source_yaml_url: https://artifacts.apis.io/aconite-io/scopes/aconite-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- AI Agents
- MCP
- Artifact Hosting
- HTML Publishing
- Open Source
- Collaboration
- Developer Tools
token_bound: false
token_urls: []
---
