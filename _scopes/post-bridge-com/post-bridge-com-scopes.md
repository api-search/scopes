---
api_specs:
- filename: post-bridge-com-analytics-api-openapi.yml
  format: yaml
  label: Post Bridge Analytics API
  slug: post-bridge-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-bridge-com/openapi/post-bridge-com-analytics-api-openapi.yml
- filename: post-bridge-com-media-api-openapi.yml
  format: yaml
  label: Post Bridge Media API
  slug: post-bridge-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-bridge-com/openapi/post-bridge-com-media-api-openapi.yml
- filename: post-bridge-com-post-results-api-openapi.yml
  format: yaml
  label: Post Bridge Post Results API
  slug: post-bridge-com-post-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-bridge-com/openapi/post-bridge-com-post-results-api-openapi.yml
- filename: post-bridge-com-posts-api-openapi.yml
  format: yaml
  label: Post Bridge Posts API
  slug: post-bridge-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-bridge-com/openapi/post-bridge-com-posts-api-openapi.yml
- filename: post-bridge-com-social-accounts-api-openapi.yml
  format: yaml
  label: Post Bridge Social Accounts API
  slug: post-bridge-com-social-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-bridge-com/openapi/post-bridge-com-social-accounts-api-openapi.yml
authorization_urls:
- https://www.post-bridge.com/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Post Bridge Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Post Bridge publishes 6 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Post Bridge API on a user''s behalf.


  Tokens are issued from https://www.post-bridge.com/api/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Post Bridge
provider_slug: post-bridge-com
schemes:
- description: Used by MCP clients (Claude, ChatGPT, Cursor). REST API callers use the Bearer API key above instead.
  flows:
  - authorizationUrl: https://www.post-bridge.com/authorize
    flow: authorizationCode
    tokenUrl: https://www.post-bridge.com/api/oauth/token
  name: mcp-oauth
  source: openapi/post-bridge-com-openapi.yml
scope_count: 6
scope_names:
- accounts:read
- analytics:read
- media:read
- media:write
- posts:read
- posts:write
scopes:
- description: List connected social accounts
  flows:
  - authorizationCode
  scope: accounts:read
- description: Read post analytics
  flows:
  - authorizationCode
  scope: analytics:read
- description: List uploaded media
  flows:
  - authorizationCode
  scope: media:read
- description: Upload and delete media
  flows:
  - authorizationCode
  scope: media:write
- description: Read posts, drafts and scheduled posts
  flows:
  - authorizationCode
  scope: posts:read
- description: Create, update, schedule and delete posts
  flows:
  - authorizationCode
  scope: posts:write
slug: post-bridge-com-scopes
source_filename: post-bridge-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/post-bridge-com-openapi.yml\nschemes:\n- name: mcp-oauth\n  source: openapi/post-bridge-com-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://www.post-bridge.com/authorize\n    tokenUrl: https://www.post-bridge.com/api/oauth/token\n  description: Used by MCP clients (Claude, ChatGPT, Cursor). REST API callers use the Bearer\n    API key above instead.\nscopes:\n- scope: accounts:read\n  description: List connected social accounts\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/post-bridge-com-openapi.yml\n- scope: analytics:read\n  description: Read post analytics\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/post-bridge-com-openapi.yml\n- scope: media:read\n  description: List uploaded media\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/post-bridge-com-openapi.yml\n- scope: media:write\n  description: Upload and delete media\n  flows:\n  - authorizationCode\n\
  \  sources:\n  - openapi/post-bridge-com-openapi.yml\n- scope: posts:read\n  description: Read posts, drafts and scheduled posts\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/post-bridge-com-openapi.yml\n- scope: posts:write\n  description: Create, update, schedule and delete posts\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/post-bridge-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/post-bridge-com/scopes/post-bridge-com-scopes.yml
summary_line: 6 scopes · authorizationCode
tags:
- Social Media
- Scheduling
- Marketing
- Artificial Intelligence
- Automation
token_bound: false
token_urls:
- https://www.post-bridge.com/api/oauth/token
---
