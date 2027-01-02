---
api_specs:
- filename: me-sh-activity-api-openapi.yml
  format: yaml
  label: Mesh Activity API
  slug: me-sh-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-activity-api-openapi.yml
- filename: me-sh-contacts-api-openapi.yml
  format: yaml
  label: Mesh Contacts API
  slug: me-sh-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-contacts-api-openapi.yml
- filename: me-sh-enrichment-api-openapi.yml
  format: yaml
  label: Mesh Enrichment API
  slug: me-sh-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-enrichment-api-openapi.yml
- filename: me-sh-groups-api-openapi.yml
  format: yaml
  label: Mesh Groups API
  slug: me-sh-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-groups-api-openapi.yml
- filename: me-sh-notes-api-openapi.yml
  format: yaml
  label: Mesh Notes API
  slug: me-sh-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-notes-api-openapi.yml
- filename: me-sh-reconnect-api-openapi.yml
  format: yaml
  label: Mesh Reconnect API
  slug: me-sh-reconnect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-reconnect-api-openapi.yml
- filename: me-sh-search-api-openapi.yml
  format: yaml
  label: Mesh Search API
  slug: me-sh-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-search-api-openapi.yml
- filename: me-sh-timeline-api-openapi.yml
  format: yaml
  label: Mesh Timeline API
  slug: me-sh-timeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-timeline-api-openapi.yml
authorization_urls: []
description: ''
docs: https://library.me.sh/knowledge-base/mesh-api/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Mesh Scopes
name_suffix: OAuth Scopes
note: The current public contract (backend.me.sh/openapi/public, v1.1.0) declares an http bearer scheme, not an oauth2 scheme, but names two scopes in its description ("Reads need the `contacts:read` scope, writes `contacts:write`.") and says the bearer may be a personal API key or an OAuth access token. The docs expose the same split as the key access level chosen at creation (Read-only / Read/write). No OAuth authorization/token URLs are published in the contract.
oauth_evidence: true
overview: 'Mesh publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Mesh API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Mesh
provider_slug: me-sh
schemes: []
scope_count: 2
scope_names:
- contacts:read
- contacts:write
scopes:
- description: Required for read operations. Granted by a Read-only (or Read/write) API key — "Read-only for searching and reviewing data".
  flows: []
  scope: contacts:read
- description: Required for write operations. Granted by a Read/write API key — "Read/write when your workflow needs to create or change data".
  flows: []
  scope: contacts:write
slug: me-sh-scopes
source_filename: me-sh-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://backend.me.sh/openapi/public\ndocs: https://library.me.sh/knowledge-base/mesh-api/\nnote: The current public contract (backend.me.sh/openapi/public, v1.1.0) declares an http bearer scheme, not an oauth2 scheme, but names two scopes in its description (\"Reads need the `contacts:read` scope, writes `contacts:write`.\") and says the bearer may be a personal API key or an OAuth access token. The docs expose the same split as the key access level chosen at creation (Read-only / Read/write). No OAuth authorization/token URLs are published in the contract.\nscopes:\n- name: contacts:read\n  description: Required for read operations. Granted by a Read-only (or Read/write) API key — \"Read-only for searching and reviewing data\".\n  source: https://backend.me.sh/openapi/public\n- name: contacts:write\n  description: Required for write operations. Granted by a Read/write API key — \"Read/write when your workflow needs to create\
  \ or change data\".\n  source: https://backend.me.sh/openapi/public\n"
source_yaml_url: https://artifacts.apis.io/me-sh/scopes/me-sh-scopes.yml
summary_line: 2 scopes
tags:
- Company
- CRM
- Personal CRM
- Contacts
- Relationship Management
- Productivity
- Networking
token_bound: false
token_urls: []
---
