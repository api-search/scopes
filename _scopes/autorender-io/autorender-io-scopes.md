---
api_specs:
- filename: autorender-io-files-api-openapi.yml
  format: yaml
  label: Autorender Files API
  slug: autorender-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autorender-io/openapi/autorender-io-files-api-openapi.yml
- filename: autorender-io-folders-api-openapi.yml
  format: yaml
  label: Autorender Folders API
  slug: autorender-io-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autorender-io/openapi/autorender-io-folders-api-openapi.yml
- filename: autorender-io-sources-api-openapi.yml
  format: yaml
  label: Autorender Sources API
  slug: autorender-io-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autorender-io/openapi/autorender-io-sources-api-openapi.yml
- filename: autorender-io-uploads-api-openapi.yml
  format: yaml
  label: Autorender Uploads API
  slug: autorender-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autorender-io/openapi/autorender-io-uploads-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.autorender.io/auth.md
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Autorender Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Autorender publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Autorender API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Autorender
provider_slug: autorender-io
schemes: []
scope_count: 1
scope_names:
- mcp:connect
scopes:
- description: Connect to the Autorender remote MCP server (scopes_supported in the protected-resource and authorization-server metadata).
  flows: []
  scope: mcp:connect
slug: autorender-io-scopes
source_filename: autorender-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://api-mcp.autorender.io/.well-known/oauth-protected-resource\nname: Autorender OAuth scopes\ndocs: https://www.autorender.io/auth.md\nscopes:\n- name: mcp:connect\n  description: Connect to the Autorender remote MCP server (scopes_supported in the\n    protected-resource and authorization-server metadata).\n  surface: MCP\n"
source_yaml_url: https://artifacts.apis.io/autorender-io/scopes/autorender-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Media
- Image
- Video
- CDN
- Image Transformation
- Digital Asset Management
- MCP
token_bound: false
token_urls: []
---
