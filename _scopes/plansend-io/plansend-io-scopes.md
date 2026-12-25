---
api_specs:
- filename: plansend-io-channels-api-openapi.yml
  format: yaml
  label: PlanSend Channels API
  slug: plansend-io-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-channels-api-openapi.yml
- filename: plansend-io-jobs-api-openapi.yml
  format: yaml
  label: PlanSend Jobs API
  slug: plansend-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-jobs-api-openapi.yml
- filename: plansend-io-media-api-openapi.yml
  format: yaml
  label: PlanSend Media API
  slug: plansend-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-media-api-openapi.yml
- filename: plansend-io-metrics-api-openapi.yml
  format: yaml
  label: PlanSend Metrics API
  slug: plansend-io-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-metrics-api-openapi.yml
- filename: plansend-io-plansend-rest-api-api-openapi.yml
  format: yaml
  label: PlanSend PlanSend REST API
  slug: plansend-io-plansend-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-plansend-rest-api-api-openapi.yml
- filename: plansend-io-posts-api-openapi.yml
  format: yaml
  label: PlanSend Posts API
  slug: plansend-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-posts-api-openapi.yml
- filename: plansend-io-workspaces-api-openapi.yml
  format: yaml
  label: PlanSend Workspaces API
  slug: plansend-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-workspaces-api-openapi.yml
authorization_urls:
- https://plansend.io/oauth/authorize
description: ''
docs: https://plansend.io/developers
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: PlanSend Scopes
name_suffix: OAuth Scopes
note: The developers page's scope table documents read, write and admin; the agent scope (draft, upload media, request approval, schedule; blocked from approve and publish-now) is documented in llms.txt and the OpenAPI. The same scopes apply to API keys and to OAuth on /mcp.
oauth_evidence: true
overview: 'PlanSend publishes 4 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the PlanSend API on a user''s behalf.


  Tokens are issued from https://plansend.io/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: PlanSend
provider_slug: plansend-io
schemes:
- description: OAuth 2.1 with PKCE and Dynamic Client Registration for MCP clients.
  flows:
  - authorizationUrl: https://plansend.io/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://plansend.io/oauth/token
  name: oauth2
  source: openapi/plansend-io-openapi.yml
scope_count: 4
scope_names:
- admin
- agent
- read
- write
scopes:
- description: Create brand workspaces and send workspace invitations
  flows:
  - authorizationCode
  scope: admin
- description: Draft posts, upload media, request human approval links, and schedule approved revisions
  flows:
  - authorizationCode
  scope: agent
- description: Read workspaces, channels, posts, jobs, media, metrics, comments, and conversations
  flows:
  - authorizationCode
  scope: read
- description: Approve posts, publish immediately, and reply to comments or direct messages
  flows:
  - authorizationCode
  scope: write
slug: plansend-io-scopes
source_filename: plansend-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://plansend.io/developers\nschemes:\n- name: oauth2\n  source: openapi/plansend-io-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://plansend.io/oauth/authorize\n    tokenUrl: https://plansend.io/oauth/token\n  description: OAuth 2.1 with PKCE and Dynamic Client Registration for MCP clients.\nscopes:\n- scope: admin\n  description: Create brand workspaces and send workspace invitations\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/plansend-io-openapi.yml\n- scope: agent\n  description: Draft posts, upload media, request human approval links, and schedule\n    approved revisions\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/plansend-io-openapi.yml\n- scope: read\n  description: Read workspaces, channels, posts, jobs, media, metrics, comments, and\n    conversations\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/plansend-io-openapi.yml\n- scope: write\n \
  \ description: Approve posts, publish immediately, and reply to comments or direct\n    messages\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/plansend-io-openapi.yml\ndocs: https://plansend.io/developers\nnote: The developers page's scope table documents read, write and admin; the agent\n  scope (draft, upload media, request approval, schedule; blocked from approve and\n  publish-now) is documented in llms.txt and the OpenAPI. The same scopes apply to\n  API keys and to OAuth on /mcp.\nagent_docs: https://plansend.io/llms.txt\n"
source_yaml_url: https://artifacts.apis.io/plansend-io/scopes/plansend-io-scopes.yml
summary_line: 4 scopes · authorizationCode
tags:
- Company
- Social Media
- Scheduling
- Content Approval
- Marketing Agencies
- MCP
- AI Agents
- Publishing
token_bound: false
token_urls:
- https://plansend.io/oauth/token
---
