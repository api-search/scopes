---
api_specs:
- filename: conversiontools-io-configuration-api-openapi.yml
  format: yaml
  label: Conversion Tools Configuration API
  slug: conversiontools-io-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversiontools-io/openapi/conversiontools-io-configuration-api-openapi.yml
- filename: conversiontools-io-files-api-openapi.yml
  format: yaml
  label: Conversion Tools Files API
  slug: conversiontools-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversiontools-io/openapi/conversiontools-io-files-api-openapi.yml
- filename: conversiontools-io-tasks-api-openapi.yml
  format: yaml
  label: Conversion Tools Tasks API
  slug: conversiontools-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversiontools-io/openapi/conversiontools-io-tasks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://conversiontools.io/api-documentation
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Conversion Tools Scopes
name_suffix: OAuth Scopes
note: Scopes as advertised in the served RFC 9728 protected-resource documents; the docs give no per-scope descriptions. The MCP server challenge asks for scope="convert profile". The REST OpenAPI declares only bearer token auth.
oauth_evidence: true
overview: 'Conversion Tools publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Conversion Tools API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Conversion Tools
provider_slug: conversiontools-io
schemes: []
scope_count: 5
scope_names:
- convert
- convert:read
- convert:write
- profile
- profile:read
scopes:
- description: ''
  flows: []
  scope: convert
- description: ''
  flows: []
  scope: convert:read
- description: ''
  flows: []
  scope: convert:write
- description: ''
  flows: []
  scope: profile
- description: ''
  flows: []
  scope: profile:read
slug: conversiontools-io-scopes
source_filename: conversiontools-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://conversiontools.io/.well-known/oauth-protected-resource\n- https://mcp.conversiontools.io/.well-known/oauth-protected-resource\nname: Conversion Tools OAuth scopes\nauthorization_servers:\n- https://conversiontools.io/api\ndocs: https://conversiontools.io/api-documentation\nscopes:\n- name: convert\n  description: null\n  resources:\n  - api\n  - mcp\n- name: convert:read\n  description: null\n  resources:\n  - api\n  - mcp\n- name: convert:write\n  description: null\n  resources:\n  - api\n  - mcp\n- name: profile\n  description: null\n  resources:\n  - api\n  - mcp\n- name: profile:read\n  description: null\n  resources:\n  - api\nnote: Scopes as advertised in the served RFC 9728 protected-resource documents; the docs give no per-scope descriptions.\n  The MCP server challenge asks for scope=\"convert profile\". The REST OpenAPI declares only bearer token auth.\n"
source_yaml_url: https://artifacts.apis.io/conversiontools-io/scopes/conversiontools-io-scopes.yml
summary_line: 5 scopes
tags:
- Company
- File Conversion
- Document Processing
- Data Extraction
- OCR
- PDF
- MCP
- Developer Tools
token_bound: false
token_urls: []
---
