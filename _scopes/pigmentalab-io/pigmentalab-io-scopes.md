---
api_specs:
- filename: pigmentalab-io-dev-v1-api-openapi.yml
  format: yaml
  label: PigmentaLab Dev V1 API
  slug: pigmentalab-io-dev-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigmentalab-io/openapi/pigmentalab-io-dev-v1-api-openapi.yml
- filename: pigmentalab-io-dev-v1-extractor-api-openapi.yml
  format: yaml
  label: PigmentaLab Dev V1 Extractor API
  slug: pigmentalab-io-dev-v1-extractor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigmentalab-io/openapi/pigmentalab-io-dev-v1-extractor-api-openapi.yml
- filename: pigmentalab-io-dev-v1-mas-api-openapi.yml
  format: yaml
  label: PigmentaLab Dev V1 Mas API
  slug: pigmentalab-io-dev-v1-mas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigmentalab-io/openapi/pigmentalab-io-dev-v1-mas-api-openapi.yml
- filename: pigmentalab-io-dev-v1-trabajos-api-openapi.yml
  format: yaml
  label: PigmentaLab Dev V1 Trabajos API
  slug: pigmentalab-io-dev-v1-trabajos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigmentalab-io/openapi/pigmentalab-io-dev-v1-trabajos-api-openapi.yml
authorization_urls: []
description: ''
docs: https://pigmentalab.io/auth.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: PigmentaLab Scopes
name_suffix: OAuth Scopes
note: OAuth applies to the MCP server only; the REST OpenAPI declares http bearer (API key), no oauth2 scheme.
oauth_evidence: true
overview: 'PigmentaLab publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the PigmentaLab API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: PigmentaLab
provider_slug: pigmentalab-io
schemes: []
scope_count: 1
scope_names:
- pigmenta
scopes:
- description: Single scope for the MCP server; grants the agent a revocable API key on the person's account, charged to its API credit.
  flows: []
  scope: pigmenta
slug: pigmentalab-io-scopes
source_filename: pigmentalab-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mcp.pigmentalab.io/.well-known/oauth-authorization-server\ndocs: https://pigmentalab.io/auth.md\nnote: OAuth applies to the MCP server only; the REST OpenAPI declares http bearer (API key), no oauth2 scheme.\nscopes:\n- name: pigmenta\n  description: Single scope for the MCP server; grants the agent a revocable API key on the person's account, charged to its API credit.\n  sources:\n  - https://mcp.pigmentalab.io/.well-known/oauth-authorization-server\n  - https://mcp.pigmentalab.io/.well-known/oauth-protected-resource\n  - https://pigmentalab.io/auth.md\n"
source_yaml_url: https://artifacts.apis.io/pigmentalab-io/scopes/pigmentalab-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- DTF Printing
- Textile Printing
- Image Processing
- Background Removal
- Image Upscaling
- Print on Demand
- MCP
- Artificial Intelligence
- Pre-Press
token_bound: false
token_urls: []
---
