---
api_specs:
- filename: photoaistudio-com-account-api-openapi.yml
  format: yaml
  label: AI Photo Studio Account API
  slug: photoaistudio-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoaistudio-com/openapi/photoaistudio-com-account-api-openapi.yml
- filename: photoaistudio-com-commerce-api-openapi.yml
  format: yaml
  label: AI Photo Studio Commerce API
  slug: photoaistudio-com-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoaistudio-com/openapi/photoaistudio-com-commerce-api-openapi.yml
- filename: photoaistudio-com-discovery-api-openapi.yml
  format: yaml
  label: AI Photo Studio Discovery API
  slug: photoaistudio-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoaistudio-com/openapi/photoaistudio-com-discovery-api-openapi.yml
- filename: photoaistudio-com-generation-api-openapi.yml
  format: yaml
  label: AI Photo Studio Generation API
  slug: photoaistudio-com-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoaistudio-com/openapi/photoaistudio-com-generation-api-openapi.yml
- filename: photoaistudio-com-mcp-api-openapi.yml
  format: yaml
  label: AI Photo Studio MCP API
  slug: photoaistudio-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoaistudio-com/openapi/photoaistudio-com-mcp-api-openapi.yml
authorization_urls:
- https://www.photoaistudio.com/api/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: AI Photo Studio Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'AI Photo Studio publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the AI Photo Studio API on a user''s behalf.


  Tokens are issued from https://www.photoaistudio.com/api/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AI Photo Studio
provider_slug: photoaistudio-com
schemes:
- description: OAuth 2.1 authorization code flow with PKCE. Used by remote MCP clients. Discover the endpoints at /.well-known/oauth-authorization-server and the protected resource at /.well-known/oauth-protected-resource.
  flows:
  - authorizationUrl: https://www.photoaistudio.com/api/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://www.photoaistudio.com/api/oauth/token
  name: oauth2
  source: openapi/photoaistudio-com-openapi.yml
scope_count: 2
scope_names:
- photos:read
- photos:write
scopes:
- description: Read the account, credit balance, themes, and past generations.
  flows:
  - authorizationCode
  scope: photos:read
- description: Upload images and spend credits on photos, edits, and videos.
  flows:
  - authorizationCode
  scope: photos:write
slug: photoaistudio-com-scopes
source_filename: photoaistudio-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/photoaistudio-com-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/photoaistudio-com-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://www.photoaistudio.com/api/oauth/authorize\n    tokenUrl: https://www.photoaistudio.com/api/oauth/token\n  description: OAuth 2.1 authorization code flow with PKCE. Used by remote MCP clients. Discover\n    the endpoints at /.well-known/oauth-authorization-server and the protected resource at /.well-known/oauth-protected-resource.\nscopes:\n- scope: photos:read\n  description: Read the account, credit balance, themes, and past generations.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/photoaistudio-com-openapi.yml\n- scope: photos:write\n  description: Upload images and spend credits on photos, edits, and videos.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/photoaistudio-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/photoaistudio-com/scopes/photoaistudio-com-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Artificial Intelligence
- Photos
- Image Generation
- Video
- Marketing
token_bound: false
token_urls:
- https://www.photoaistudio.com/api/oauth/token
---
