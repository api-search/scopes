---
api_specs:
- filename: clipwave-io-account-api-openapi.yml
  format: yaml
  label: ManyMotions Account API
  slug: clipwave-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-account-api-openapi.yml
- filename: clipwave-io-gpt-api-openapi.yml
  format: yaml
  label: ManyMotions Gpt API
  slug: clipwave-io-gpt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-gpt-api-openapi.yml
- filename: clipwave-io-image-api-openapi.yml
  format: yaml
  label: ManyMotions Image API
  slug: clipwave-io-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-image-api-openapi.yml
- filename: clipwave-io-jobs-api-openapi.yml
  format: yaml
  label: ManyMotions Jobs API
  slug: clipwave-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-jobs-api-openapi.yml
- filename: clipwave-io-media-studio-api-openapi.yml
  format: yaml
  label: ManyMotions Media Studio API
  slug: clipwave-io-media-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-media-studio-api-openapi.yml
- filename: clipwave-io-models-api-openapi.yml
  format: yaml
  label: ManyMotions Models API
  slug: clipwave-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-models-api-openapi.yml
- filename: clipwave-io-video-api-openapi.yml
  format: yaml
  label: ManyMotions Video API
  slug: clipwave-io-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-video-api-openapi.yml
authorization_urls: []
description: ''
docs: https://manymotions.com/docs/api/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: ManyMotions Scopes
name_suffix: OAuth Scopes
note: Two scope sets are published. API-key scopes govern the REST API (only write scopes are enforced today; read scopes are present for forward compatibility). OAuth scopes govern the hosted MCP server and are advertised in its protected-resource and authorization-server metadata.
oauth_evidence: true
overview: 'ManyMotions publishes 10 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the ManyMotions API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ManyMotions
provider_slug: clipwave-io
schemes: []
scope_count: 10
scope_names:
- video:write
- image:write
- jobs:read
- models:read
- video-editor:read
- video-editor:write
- jobs:cancel
- keys:manage
- media_forge:read
- media_forge:write
scopes:
- description: POST /api/v1/video/*/generate
  flows: []
  scope: video:write
- description: POST /api/v1/image/*/generate
  flows: []
  scope: image:write
- description: GET /api/v1/jobs/:id
  flows: []
  scope: jobs:read
- description: GET /api/v1/models
  flows: []
  scope: models:read
- description: GET /api/v1/media-studio/projects[/:id]
  flows: []
  scope: video-editor:read
- description: POST /api/v1/media-studio/projects[/:id/{instruct,export}]
  flows: []
  scope: video-editor:write
- description: reserved for future use; currently grouped under video:write / image:write
  flows: []
  scope: jobs:cancel
- description: reserved for future use
  flows: []
  scope: keys:manage
- description: hosted MCP server read access
  flows: []
  scope: media_forge:read
- description: hosted MCP server write access
  flows: []
  scope: media_forge:write
slug: clipwave-io-scopes
source_filename: clipwave-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-24''

  method: searched

  source: https://manymotions.com/docs/api/authentication

  docs: https://manymotions.com/docs/api/authentication

  note: Two scope sets are published. API-key scopes govern the REST API (only write scopes are enforced today; read scopes are present for forward compatibility). OAuth scopes govern the hosted MCP server and are advertised in its protected-resource and authorization-server metadata.

  scopes:

  - {name: ''video:write'', kind: api-key, description: ''POST /api/v1/video/*/generate'', enforced: true}

  - {name: ''image:write'', kind: api-key, description: ''POST /api/v1/image/*/generate'', enforced: true}

  - {name: ''jobs:read'', kind: api-key, description: ''GET /api/v1/jobs/:id'', enforced: false}

  - {name: ''models:read'', kind: api-key, description: ''GET /api/v1/models'', enforced: false}

  - {name: ''video-editor:read'', kind: api-key, description: ''GET /api/v1/media-studio/projects[/:id]''}

  - {name: ''video-editor:write'', kind: api-key, description: ''POST /api/v1/media-studio/projects[/:id/{instruct,export}]''}

  - {name: ''jobs:cancel'', kind: api-key, status: reserved, description: ''reserved for future use; currently grouped under video:write / image:write''}

  - {name: ''keys:manage'', kind: api-key, status: reserved, description: reserved for future use}

  - {name: ''media_forge:read'', kind: oauth2, description: hosted MCP server read access, source: ''https://manymotions.com/.well-known/oauth-protected-resource/api/mcp''}

  - {name: ''media_forge:write'', kind: oauth2, description: hosted MCP server write access, source: ''https://manymotions.com/.well-known/oauth-protected-resource/api/mcp''}

  '
source_yaml_url: https://artifacts.apis.io/clipwave-io/scopes/clipwave-io-scopes.yml
summary_line: 10 scopes
tags:
- Company
- Artificial Intelligence
- Video Generation
- Image Generation
- Video Editing
- Generative Media
- MCP
- Marketing
token_bound: false
token_urls: []
---
