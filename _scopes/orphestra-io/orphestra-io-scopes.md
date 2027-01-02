---
api_specs:
- filename: orphestra-io-audio-api-openapi.yml
  format: yaml
  label: Orphestra Audio API
  slug: orphestra-io-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-audio-api-openapi.yml
- filename: orphestra-io-deals-api-openapi.yml
  format: yaml
  label: Orphestra Deals API
  slug: orphestra-io-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-deals-api-openapi.yml
- filename: orphestra-io-deliveries-api-openapi.yml
  format: yaml
  label: Orphestra Deliveries API
  slug: orphestra-io-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-deliveries-api-openapi.yml
- filename: orphestra-io-detect-api-openapi.yml
  format: yaml
  label: Orphestra Detect API
  slug: orphestra-io-detect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-detect-api-openapi.yml
- filename: orphestra-io-embed-api-openapi.yml
  format: yaml
  label: Orphestra Embed API
  slug: orphestra-io-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-embed-api-openapi.yml
- filename: orphestra-io-envelopes-api-openapi.yml
  format: yaml
  label: Orphestra Envelopes API
  slug: orphestra-io-envelopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-envelopes-api-openapi.yml
- filename: orphestra-io-intakes-api-openapi.yml
  format: yaml
  label: Orphestra Intakes API
  slug: orphestra-io-intakes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-intakes-api-openapi.yml
- filename: orphestra-io-integrations-api-openapi.yml
  format: yaml
  label: Orphestra Integrations API
  slug: orphestra-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-integrations-api-openapi.yml
- filename: orphestra-io-keys-api-openapi.yml
  format: yaml
  label: Orphestra Keys API
  slug: orphestra-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-keys-api-openapi.yml
- filename: orphestra-io-mcp-api-openapi.yml
  format: yaml
  label: Orphestra MCP API
  slug: orphestra-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-mcp-api-openapi.yml
- filename: orphestra-io-oembed-api-openapi.yml
  format: yaml
  label: Orphestra Oembed API
  slug: orphestra-io-oembed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-oembed-api-openapi.yml
- filename: orphestra-io-partners-api-openapi.yml
  format: yaml
  label: Orphestra Partners API
  slug: orphestra-io-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-partners-api-openapi.yml
- filename: orphestra-io-provenance-api-openapi.yml
  format: yaml
  label: Orphestra Provenance API
  slug: orphestra-io-provenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-provenance-api-openapi.yml
- filename: orphestra-io-qc-pack-api-openapi.yml
  format: yaml
  label: Orphestra Qc Pack API
  slug: orphestra-io-qc-pack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-qc-pack-api-openapi.yml
- filename: orphestra-io-rooms-api-openapi.yml
  format: yaml
  label: Orphestra Rooms API
  slug: orphestra-io-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-rooms-api-openapi.yml
- filename: orphestra-io-splits-api-openapi.yml
  format: yaml
  label: Orphestra Splits API
  slug: orphestra-io-splits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-splits-api-openapi.yml
- filename: orphestra-io-templates-api-openapi.yml
  format: yaml
  label: Orphestra Templates API
  slug: orphestra-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-templates-api-openapi.yml
authorization_urls: []
description: ''
docs: https://orphestra.io/developers
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Orphestra Scopes
name_suffix: OAuth Scopes
note: Scopes are published in the OAuth metadata and mcp.json; the docs give no per-scope description, and the OpenAPI declares no oauth2 scheme.
oauth_evidence: true
overview: 'Orphestra publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Orphestra API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Orphestra
provider_slug: orphestra-io
schemes: []
scope_count: 4
scope_names:
- orphestra:read
- orphestra:rooms
- orphestra:contracts
- orphestra:payments
scopes:
- description: ''
  flows: []
  scope: orphestra:read
- description: ''
  flows: []
  scope: orphestra:rooms
- description: ''
  flows: []
  scope: orphestra:contracts
- description: ''
  flows: []
  scope: orphestra:payments
slug: orphestra-io-scopes
source_filename: orphestra-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://orphestra.io/.well-known/oauth-protected-resource\ndocs: https://orphestra.io/developers\nscopes:\n- name: orphestra:read\n  description: null\n  source: scopes_supported in oauth-protected-resource and oauth-authorization-server metadata\n- name: orphestra:rooms\n  description: null\n  source: scopes_supported in oauth-protected-resource and oauth-authorization-server metadata\n- name: orphestra:contracts\n  description: null\n  source: scopes_supported in oauth-protected-resource and oauth-authorization-server metadata\n- name: orphestra:payments\n  description: null\n  source: scopes_supported in oauth-protected-resource and oauth-authorization-server metadata\nnote: Scopes are published in the OAuth metadata and mcp.json; the docs give no per-scope description, and the OpenAPI\n  declares no oauth2 scheme.\n"
source_yaml_url: https://artifacts.apis.io/orphestra-io/scopes/orphestra-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Music
- Audio
- Watermarking
- Digital Rights
- E-Signature
- Royalties
- MCP
token_bound: false
token_urls: []
---
