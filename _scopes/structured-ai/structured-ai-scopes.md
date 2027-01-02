---
api_specs:
- filename: structured-ai-openapi-generated.yml
  format: yaml
  label: Structured AI Compare Versions API
  slug: compare-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/structured-ai/openapi/_ae-authored/structured-ai-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://docs.getstructured.ai/connectors/ai-apps/tools
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Structured AI Scopes
name_suffix: OAuth Scopes
note: What a connected assistant may do is governed by organization settings and per-change approval rather than OAuth scopes (read tools for every assistant; change tools only when the owner enables them and the user opts in).
oauth_evidence: true
overview: 'Structured AI publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Structured AI API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Structured AI
provider_slug: structured-ai
schemes: []
scope_count: 5
scope_names:
- openid
- profile
- email
- offline_access
- mcp
scopes:
- description: OpenID Connect sign-in.
  flows: []
  scope: openid
- description: Basic profile.
  flows: []
  scope: profile
- description: Email address.
  flows: []
  scope: email
- description: Refresh tokens.
  flows: []
  scope: offline_access
- description: Access to the dashboard MCP resource
  flows: []
  scope: mcp
slug: structured-ai-scopes
source_filename: structured-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'name: Structured AI OAuth scopes

  generated: ''2026-12-23''

  method: searched

  source: https://mcp.getstructured.ai/.well-known/oauth-protected-resource/mcp

  docs: https://docs.getstructured.ai/connectors/ai-apps/tools

  scopes:

  - {name: openid, resource: https://mcp.getstructured.ai/mcp, description: OpenID Connect sign-in.}

  - {name: profile, resource: https://mcp.getstructured.ai/mcp, description: Basic profile.}

  - {name: email, resource: https://mcp.getstructured.ai/mcp, description: Email address.}

  - {name: offline_access, resource: https://mcp.getstructured.ai/mcp, description: Refresh tokens.}

  - {name: mcp, resource: https://dashboard.getstructured.ai/api/mcp, description: Access to the dashboard MCP resource, from https://dashboard.getstructured.ai/.well-known/oauth-protected-resource.}

  note: What a connected assistant may do is governed by organization settings and per-change approval rather than OAuth scopes (read tools for every assistant; change tools only when the owner enables them and the user opts in).

  '
source_yaml_url: https://artifacts.apis.io/structured-ai/scopes/structured-ai-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Construction
- Architecture
- Engineering
- QA/QC
- Drawing Review
- BIM
- Artificial Intelligence
- MCP
token_bound: false
token_urls: []
---
