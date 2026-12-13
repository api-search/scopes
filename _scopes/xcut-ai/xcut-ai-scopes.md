---
api_specs:
- filename: xcut-ai-claude-api-openapi.yml
  format: yaml
  label: XCut AI Claude API
  slug: xcut-ai-claude-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcut-ai/openapi/xcut-ai-claude-api-openapi.yml
- filename: xcut-ai-healthz-api-openapi.yml
  format: yaml
  label: XCut AI Healthz API
  slug: xcut-ai-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcut-ai/openapi/xcut-ai-healthz-api-openapi.yml
- filename: xcut-ai-mcp-api-openapi.yml
  format: yaml
  label: XCut AI MCP API
  slug: xcut-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcut-ai/openapi/xcut-ai-mcp-api-openapi.yml
- filename: xcut-ai-well-known-api-openapi.yml
  format: yaml
  label: XCut AI .well Known API
  slug: xcut-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcut-ai/openapi/xcut-ai-well-known-api-openapi.yml
authorization_urls:
- https://mcp.xcut.ai/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: XCut AI Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'XCut AI publishes 3 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the XCut AI API on a user''s behalf.


  Tokens are issued from https://mcp.xcut.ai/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: XCut AI
provider_slug: xcut-ai
schemes:
- description: 'OAuth 2.1 authorization code with PKCE (S256). Public clients register dynamically at the registration endpoint or present a client ID metadata document. Request only the scopes the task needs: xcut.read for research and reading the user''s workspace, xcut.write for anything that imports, runs an agent, or adds to a canvas or calendar and therefore spends credits. offline_access adds a refresh token.'
  flows:
  - authorizationUrl: https://mcp.xcut.ai/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://mcp.xcut.ai/oauth/token
  name: oauth2
  source: openapi/xcut-ai-openapi.json
scope_count: 3
scope_names:
- offline_access
- xcut.read
- xcut.write
scopes:
- description: Receive a refresh token so the connection survives the access token's expiry
  flows:
  - authorizationCode
  scope: offline_access
- description: See the user's canvases, brand memory, calendar, imported content and credit balance
  flows:
  - authorizationCode
  scope: xcut.read
- description: Import content, run analyses and agents, and add to the user's canvases and calendar, using their credits
  flows:
  - authorizationCode
  scope: xcut.write
slug: xcut-ai-scopes
source_filename: xcut-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/xcut-ai-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/xcut-ai-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://mcp.xcut.ai/oauth/authorize\n    tokenUrl: https://mcp.xcut.ai/oauth/token\n  description: 'OAuth 2.1 authorization code with PKCE (S256). Public clients register dynamically\n    at the registration endpoint or present a client ID metadata document. Request only the\n    scopes the task needs: xcut.read for research and reading the user''s workspace, xcut.write\n    for anything that imports, runs an agent, or adds to a canvas or calendar and therefore\n    spends credits. offline_access adds a refresh token.'\nscopes:\n- scope: offline_access\n  description: Receive a refresh token so the connection survives the access token's expiry\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/xcut-ai-openapi.json\n- scope: xcut.read\n  description: See the user's\
  \ canvases, brand memory, calendar, imported content and credit\n    balance\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/xcut-ai-openapi.json\n- scope: xcut.write\n  description: Import content, run analyses and agents, and add to the user's canvases and calendar,\n    using their credits\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/xcut-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/xcut-ai/scopes/xcut-ai-scopes.yml
summary_line: 3 scopes · authorizationCode
tags:
- Artificial Intelligence
- Content Creation
- Marketing
- Social Media
- Automation
- Company
token_bound: false
token_urls:
- https://mcp.xcut.ai/oauth/token
---
