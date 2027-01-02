---
api_specs:
- filename: munchstudio-com-a2a-api-openapi.yml
  format: yaml
  label: Munch Studio A2A API
  slug: munchstudio-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munchstudio-com/openapi/munchstudio-com-a2a-api-openapi.yml
- filename: munchstudio-com-agent-files-api-openapi.yml
  format: yaml
  label: Munch Studio Agent files API
  slug: munchstudio-com-agent-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munchstudio-com/openapi/munchstudio-com-agent-files-api-openapi.yml
- filename: munchstudio-com-mcp-api-openapi.yml
  format: yaml
  label: Munch Studio MCP API
  slug: munchstudio-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munchstudio-com/openapi/munchstudio-com-mcp-api-openapi.yml
- filename: munchstudio-com-search-api-openapi.yml
  format: yaml
  label: Munch Studio Search API
  slug: munchstudio-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munchstudio-com/openapi/munchstudio-com-search-api-openapi.yml
authorization_urls:
- https://connect-mcp.munchstudio.com/oauth2/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Munch Studio Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Munch Studio publishes 4 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Munch Studio API on a user''s behalf.


  Tokens are issued from https://connect-mcp.munchstudio.com/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Munch Studio
provider_slug: munchstudio-com
schemes:
- description: OAuth 2.1 authorization code flow with PKCE (S256). Dynamic client registration at https://connect-mcp.munchstudio.com/oauth2/register; client ID metadata documents are also supported. Device authorization (RFC 8628) is available for agents without a browser. There are no API keys. See https://www.munchstudio.com/auth.md.
  flows:
  - authorizationUrl: https://connect-mcp.munchstudio.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://connect-mcp.munchstudio.com/oauth2/token
  name: munchOAuth
  source: openapi/munchstudio-com-openapi.yml
scope_count: 4
scope_names:
- email
- offline_access
- openid
- profile
scopes:
- description: Email address of the user.
  flows:
  - authorizationCode
  scope: email
- description: Receive a refresh token.
  flows:
  - authorizationCode
  scope: offline_access
- description: Identify the Munch Studio user.
  flows:
  - authorizationCode
  scope: openid
- description: Basic profile.
  flows:
  - authorizationCode
  scope: profile
slug: munchstudio-com-scopes
source_filename: munchstudio-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/munchstudio-com-openapi.yml\nschemes:\n- name: munchOAuth\n  source: openapi/munchstudio-com-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://connect-mcp.munchstudio.com/oauth2/authorize\n    tokenUrl: https://connect-mcp.munchstudio.com/oauth2/token\n  description: OAuth 2.1 authorization code flow with PKCE (S256). Dynamic client registration\n    at https://connect-mcp.munchstudio.com/oauth2/register; client ID metadata documents are\n    also supported. Device authorization (RFC 8628) is available for agents without a browser.\n    There are no API keys. See https://www.munchstudio.com/auth.md.\nscopes:\n- scope: email\n  description: Email address of the user.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/munchstudio-com-openapi.yml\n- scope: offline_access\n  description: Receive a refresh token.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/munchstudio-com-openapi.yml\n\
  - scope: openid\n  description: Identify the Munch Studio user.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/munchstudio-com-openapi.yml\n- scope: profile\n  description: Basic profile.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/munchstudio-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/munchstudio-com/scopes/munchstudio-com-scopes.yml
summary_line: 4 scopes · authorizationCode
tags:
- Agency Tools
- Content Creation
- Social Media
- Social Media Management
- Artificial Intelligence
- Marketing
- Video
- MCP
- A2A
token_bound: false
token_urls:
- https://connect-mcp.munchstudio.com/oauth2/token
---
