---
authorization_urls:
- https://patternful.ai/api/auth/oauth2/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Patternful AI Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Patternful AI publishes 3 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Patternful AI API on a user''s behalf.


  Tokens are issued from https://patternful.ai/api/auth/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Patternful AI
provider_slug: patternful-ai
schemes:
- description: 'OAuth 2.1 with PKCE (S256). Dynamic client registration: https://patternful.ai/api/auth/oauth2/register'
  flows:
  - authorizationUrl: https://patternful.ai/api/auth/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://patternful.ai/api/auth/oauth2/token
  name: oauth2
  source: openapi/patternful-ai-openapi.json
scope_count: 3
scope_names:
- mcp:read
- mcp:run
- offline_access
scopes:
- description: List tools, read jobs, the library and skills.
  flows:
  - authorizationCode
  scope: mcp:read
- description: Also start runs and upload files — what spends credits.
  flows:
  - authorizationCode
  scope: mcp:run
- description: A refresh token.
  flows:
  - authorizationCode
  scope: offline_access
slug: patternful-ai-scopes
source_filename: patternful-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: derived\nsource: openapi/patternful-ai-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/patternful-ai-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://patternful.ai/api/auth/oauth2/authorize\n    tokenUrl: https://patternful.ai/api/auth/oauth2/token\n  description: 'OAuth 2.1 with PKCE (S256). Dynamic client registration: https://patternful.ai/api/auth/oauth2/register'\nscopes:\n- scope: mcp:read\n  description: List tools, read jobs, the library and skills.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/patternful-ai-openapi.json\n- scope: mcp:run\n  description: Also start runs and upload files — what spends credits.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/patternful-ai-openapi.json\n- scope: offline_access\n  description: A refresh token.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/patternful-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/patternful-ai/scopes/patternful-ai-scopes.yml
summary_line: 3 scopes · authorizationCode
tags:
- Artificial Intelligence
- Image Generation
- Video Generation
- Audio Generation
- Pattern Design
- Company
token_bound: false
token_urls:
- https://patternful.ai/api/auth/oauth2/token
---
