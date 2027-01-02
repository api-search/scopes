---
api_specs:
- filename: nitrozen-io-authentication-api-openapi.yml
  format: yaml
  label: Nitrozen Authentication API
  slug: nitrozen-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitrozen-io/openapi/nitrozen-io-authentication-api-openapi.yml
- filename: nitrozen-io-entries-api-openapi.yml
  format: yaml
  label: Nitrozen Entries API
  slug: nitrozen-io-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitrozen-io/openapi/nitrozen-io-entries-api-openapi.yml
- filename: nitrozen-io-projects-api-openapi.yml
  format: yaml
  label: Nitrozen Projects API
  slug: nitrozen-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitrozen-io/openapi/nitrozen-io-projects-api-openapi.yml
- filename: nitrozen-io-public-api-openapi.yml
  format: yaml
  label: Nitrozen Public API
  slug: nitrozen-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitrozen-io/openapi/nitrozen-io-public-api-openapi.yml
- filename: nitrozen-io-users-api-openapi.yml
  format: yaml
  label: Nitrozen Users API
  slug: nitrozen-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitrozen-io/openapi/nitrozen-io-users-api-openapi.yml
authorization_urls: []
description: ''
docs: https://nitrozen.io/auth.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Nitrozen Scopes
name_suffix: OAuth Scopes
note: 'Requested with the space-separated scope parameter on /oauth/authorize. A request without any scope grants full account access. A call without the needed scope gets 403 with WWW-Authenticate: Bearer error="insufficient_scope". scopes_supported [read, write, tokens] is also published in both oauth-protected-resource documents. The OpenAPI itself declares no oauth2 scheme.'
oauth_evidence: true
overview: 'Nitrozen publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Nitrozen API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Nitrozen
provider_slug: nitrozen-io
schemes: []
scope_count: 3
scope_names:
- read
- write
- tokens
scopes:
- description: read your account, usage, projects and changelog entries
  flows: []
  scope: read
- description: create, update and delete projects and changelog entries (includes `read`)
  flows: []
  scope: write
- description: list, create and revoke API tokens
  flows: []
  scope: tokens
slug: nitrozen-io-scopes
source_filename: nitrozen-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://nitrozen.io/auth.md\ndocs: https://nitrozen.io/auth.md\nscopes:\n- name: read\n  description: read your account, usage, projects and changelog entries\n- name: write\n  description: create, update and delete projects and changelog entries (includes `read`)\n- name: tokens\n  description: list, create and revoke API tokens\nnote: 'Requested with the space-separated scope parameter on /oauth/authorize. A request without any scope grants full account access.\n  A call without the needed scope gets 403 with WWW-Authenticate: Bearer error=\"insufficient_scope\". scopes_supported [read, write,\n  tokens] is also published in both oauth-protected-resource documents. The OpenAPI itself declares no oauth2 scheme.'\n"
source_yaml_url: https://artifacts.apis.io/nitrozen-io/scopes/nitrozen-io-scopes.yml
summary_line: 3 scopes
tags:
- Changelog
- Release Notes
- Product Updates
- Developer Tools
- Software-as-a-Service
- MCP
- Widgets
token_bound: false
token_urls: []
---
