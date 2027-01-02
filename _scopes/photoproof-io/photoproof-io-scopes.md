---
api_specs:
- filename: photoproof-io-devices-api-openapi.yml
  format: yaml
  label: photoproof.io Devices API
  slug: photoproof-io-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-devices-api-openapi.yml
- filename: photoproof-io-events-api-openapi.yml
  format: yaml
  label: photoproof.io Events API
  slug: photoproof-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-events-api-openapi.yml
- filename: photoproof-io-galleries-api-openapi.yml
  format: yaml
  label: photoproof.io Galleries API
  slug: photoproof-io-galleries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-galleries-api-openapi.yml
- filename: photoproof-io-health-api-openapi.yml
  format: yaml
  label: photoproof.io Health API
  slug: photoproof-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-health-api-openapi.yml
- filename: photoproof-io-hooks-api-openapi.yml
  format: yaml
  label: photoproof.io Hooks API
  slug: photoproof-io-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-hooks-api-openapi.yml
- filename: photoproof-io-license-api-openapi.yml
  format: yaml
  label: photoproof.io License API
  slug: photoproof-io-license-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-license-api-openapi.yml
- filename: photoproof-io-me-api-openapi.yml
  format: yaml
  label: photoproof.io Me API
  slug: photoproof-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-me-api-openapi.yml
- filename: photoproof-io-pages-api-openapi.yml
  format: yaml
  label: photoproof.io Pages API
  slug: photoproof-io-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-pages-api-openapi.yml
- filename: photoproof-io-plans-api-openapi.yml
  format: yaml
  label: photoproof.io Plans API
  slug: photoproof-io-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-plans-api-openapi.yml
- filename: photoproof-io-search-api-openapi.yml
  format: yaml
  label: photoproof.io Search API
  slug: photoproof-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-search-api-openapi.yml
- filename: photoproof-io-updates-api-openapi.yml
  format: yaml
  label: photoproof.io Updates API
  slug: photoproof-io-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-updates-api-openapi.yml
authorization_urls: []
description: ''
docs: https://photoproof.io/auth.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: photoproof.io Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'photoproof.io publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the photoproof.io API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: photoproof.io
provider_slug: photoproof-io
schemes: []
scope_count: 2
scope_names:
- galleries:read
- galleries:write
scopes:
- description: read the account, galleries, client selections and comments, recent activity and delivery links.
  flows: []
  scope: galleries:read
- description: also create new, empty galleries.
  flows: []
  scope: galleries:write
slug: photoproof-io-scopes
source_filename: photoproof-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://photoproof.io/auth.md\n- https://photoproof.io/.well-known/oauth-authorization-server\ndocs: https://photoproof.io/auth.md\nscopes:\n- name: galleries:read\n  description: read the account, galleries, client selections and comments, recent activity and delivery links.\n  surface: MCP (OAuth)\n- name: galleries:write\n  description: also create new, empty galleries.\n  surface: MCP (OAuth)\n"
source_yaml_url: https://artifacts.apis.io/photoproof-io/scopes/photoproof-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Photography
- Photo Proofing
- Client Galleries
- MCP
- OAuth
- Webhook
- Software-as-a-Service
token_bound: false
token_urls: []
---
