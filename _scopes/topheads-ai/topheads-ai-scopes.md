---
api_specs:
- filename: topheads-ai-candidates-api-openapi.yml
  format: yaml
  label: TOPHEADS Candidates API
  slug: topheads-ai-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topheads-ai/openapi/topheads-ai-candidates-api-openapi.yml
- filename: topheads-ai-health-api-openapi.yml
  format: yaml
  label: TOPHEADS Health API
  slug: topheads-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topheads-ai/openapi/topheads-ai-health-api-openapi.yml
- filename: topheads-ai-intro-requests-api-openapi.yml
  format: yaml
  label: TOPHEADS Intro Requests API
  slug: topheads-ai-intro-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topheads-ai/openapi/topheads-ai-intro-requests-api-openapi.yml
authorization_urls: []
description: ''
docs: https://topheads.ai/docs/agent-api/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: TOPHEADS Scopes
name_suffix: OAuth Scopes
note: Applies to the candidate MCP connector only. The Agent API and company MCP server use th_live_ API keys and declare no OAuth scopes.
oauth_evidence: true
overview: 'TOPHEADS publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the TOPHEADS API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: TOPHEADS
provider_slug: topheads-ai
schemes: []
scope_count: 4
scope_names:
- openid
- email
- profile
- offline_access
scopes:
- description: OpenID Connect sign-in with a TOPHEADS account
  flows: []
  scope: openid
- description: Account email
  flows: []
  scope: email
- description: Basic profile
  flows: []
  scope: profile
- description: Refresh token
  flows: []
  scope: offline_access
slug: topheads-ai-scopes
source_filename: topheads-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-24''

  method: probed

  source: https://mcp.topheads.ai/.well-known/oauth-protected-resource (HTTP 200, 2026-12-24)

  resource: https://mcp.topheads.ai/mcp

  authorization_servers: [https://fkfyihitfywcyrxuqtlm.supabase.co/auth/v1]

  docs: https://topheads.ai/docs/agent-api/mcp

  scopes:

  - {name: openid, description: OpenID Connect sign-in with a TOPHEADS account}

  - {name: email, description: Account email}

  - {name: profile, description: Basic profile}

  - {name: offline_access, description: Refresh token}

  note: Applies to the candidate MCP connector only. The Agent API and company MCP server use th_live_ API keys and declare no OAuth scopes.

  '
source_yaml_url: https://artifacts.apis.io/topheads-ai/scopes/topheads-ai-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Executive Search
- Recruiting
- Talent Marketplace
- Careers
- Human Resources
- MCP
- AI Agents
token_bound: false
token_urls: []
---
