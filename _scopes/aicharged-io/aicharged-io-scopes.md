---
api_specs:
- filename: aicharged-io-account-api-openapi.yml
  format: yaml
  label: aicharged.io Account API
  slug: aicharged-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aicharged-io/openapi/aicharged-io-account-api-openapi.yml
- filename: aicharged-io-auth-api-openapi.yml
  format: yaml
  label: aicharged.io Auth API
  slug: aicharged-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aicharged-io/openapi/aicharged-io-auth-api-openapi.yml
- filename: aicharged-io-discovery-api-openapi.yml
  format: yaml
  label: aicharged.io Discovery API
  slug: aicharged-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aicharged-io/openapi/aicharged-io-discovery-api-openapi.yml
- filename: aicharged-io-integrations-api-openapi.yml
  format: yaml
  label: aicharged.io Integrations API
  slug: aicharged-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aicharged-io/openapi/aicharged-io-integrations-api-openapi.yml
- filename: aicharged-io-mcp-api-openapi.yml
  format: yaml
  label: aicharged.io MCP API
  slug: aicharged-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aicharged-io/openapi/aicharged-io-mcp-api-openapi.yml
- filename: aicharged-io-storage-api-openapi.yml
  format: yaml
  label: aicharged.io Storage API
  slug: aicharged-io-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aicharged-io/openapi/aicharged-io-storage-api-openapi.yml
- filename: aicharged-io-tasks-api-openapi.yml
  format: yaml
  label: aicharged.io Tasks API
  slug: aicharged-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aicharged-io/openapi/aicharged-io-tasks-api-openapi.yml
- filename: aicharged-io-tools-api-openapi.yml
  format: yaml
  label: aicharged.io Tools API
  slug: aicharged-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aicharged-io/openapi/aicharged-io-tools-api-openapi.yml
authorization_urls:
- https://aicharged.io/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: aicharged.io Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'aicharged.io publishes 26 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the aicharged.io API on a user''s behalf.


  Tokens are issued from https://aicharged.io/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: aicharged.io
provider_slug: aicharged-io
schemes:
- description: 'OAuth 2.1 authorization code with PKCE (S256 only) and rotating refresh tokens, for clients that cannot send a static key (ChatGPT). Discovery: /.well-known/oauth-authorization-server and /.well-known/oauth-protected-resource.'
  flows:
  - authorizationUrl: https://aicharged.io/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://aicharged.io/oauth/token
  name: oauth2
  source: openapi/aicharged-io-openapi.yml
scope_count: 26
scope_names:
- agents_message_send
- cloud
- gmail
- google
- gpu
- integrations
- lanes:claude-sub
- lanes:codex-chatgpt
- lanes:llm-node
- lanes:native
- lanes:openrouter
- leads
- leads_write
- mac
- projects
- projects_write
- questionnaires
- runs
- servers
- storage
- tasks_steer
- time
- ui
- vast
- voice
- workspace
scopes:
- description: agents_message_send
  flows:
  - authorizationCode
  scope: agents_message_send
- description: cloud
  flows:
  - authorizationCode
  scope: cloud
- description: Search, read, send and label your connected mailbox.
  flows:
  - authorizationCode
  scope: gmail
- description: google
  flows:
  - authorizationCode
  scope: google
- description: gpu
  flows:
  - authorizationCode
  scope: gpu
- description: Configure your own provider credentials.
  flows:
  - authorizationCode
  scope: integrations
- description: lanes:claude-sub
  flows:
  - authorizationCode
  scope: lanes:claude-sub
- description: lanes:codex-chatgpt
  flows:
  - authorizationCode
  scope: lanes:codex-chatgpt
- description: lanes:llm-node
  flows:
  - authorizationCode
  scope: lanes:llm-node
- description: lanes:native
  flows:
  - authorizationCode
  scope: lanes:native
- description: lanes:openrouter
  flows:
  - authorizationCode
  scope: lanes:openrouter
- description: Read lead-generation data.
  flows:
  - authorizationCode
  scope: leads
- description: Write lead-generation data (explicit only).
  flows:
  - authorizationCode
  scope: leads_write
- description: mac
  flows:
  - authorizationCode
  scope: mac
- description: Read your projects, journal and agent sessions.
  flows:
  - authorizationCode
  scope: projects
- description: Write files in projects you granted (explicit only).
  flows:
  - authorizationCode
  scope: projects_write
- description: Manage your questionnaires.
  flows:
  - authorizationCode
  scope: questionnaires
- description: Run AI tools and read your runs.
  flows:
  - authorizationCode
  scope: runs
- description: Your servers (Hetzner) and machine actions.
  flows:
  - authorizationCode
  scope: servers
- description: Read and write your buckets.
  flows:
  - authorizationCode
  scope: storage
- description: tasks_steer
  flows:
  - authorizationCode
  scope: tasks_steer
- description: Time items and views.
  flows:
  - authorizationCode
  scope: time
- description: Adaptive UI profile and proposals.
  flows:
  - authorizationCode
  scope: ui
- description: Search, rent and destroy Vast.ai GPU instances.
  flows:
  - authorizationCode
  scope: vast
- description: Voice sessions and voice agents.
  flows:
  - authorizationCode
  scope: voice
- description: workspace
  flows:
  - authorizationCode
  scope: workspace
slug: aicharged-io-scopes
source_filename: aicharged-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/aicharged-io-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/aicharged-io-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://aicharged.io/oauth/authorize\n    tokenUrl: https://aicharged.io/oauth/token\n  description: 'OAuth 2.1 authorization code with PKCE (S256 only) and rotating refresh tokens,\n    for clients that cannot send a static key (ChatGPT). Discovery: /.well-known/oauth-authorization-server\n    and /.well-known/oauth-protected-resource.'\nscopes:\n- scope: agents_message_send\n  description: agents_message_send\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/aicharged-io-openapi.yml\n- scope: cloud\n  description: cloud\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/aicharged-io-openapi.yml\n- scope: gmail\n  description: Search, read, send and label your connected mailbox.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/aicharged-io-openapi.yml\n\
  - scope: google\n  description: google\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/aicharged-io-openapi.yml\n- scope: gpu\n  description: gpu\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/aicharged-io-openapi.yml\n- scope: integrations\n  description: Configure your own provider credentials.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/aicharged-io-openapi.yml\n- scope: lanes:claude-sub\n  description: lanes:claude-sub\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/aicharged-io-openapi.yml\n- scope: lanes:codex-chatgpt\n  description: lanes:codex-chatgpt\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/aicharged-io-openapi.yml\n- scope: lanes:llm-node\n  description: lanes:llm-node\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/aicharged-io-openapi.yml\n- scope: lanes:native\n  description: lanes:native\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/aicharged-io-openapi.yml\n- scope: lanes:openrouter\n  description:\
  \ lanes:openrouter\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/aicharged-io-openapi.yml\n- scope: leads\n  description: Read lead-generation data.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/aicharged-io-openapi.yml\n- scope: leads_write\n  description: Write lead-generation data (explicit only).\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/aicharged-io-openapi.yml\n- scope: mac\n  description: mac\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/aicharged-io-openapi.yml\n- scope: projects\n  description: Read your projects, journal and agent sessions.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/aicharged-io-openapi.yml\n- scope: projects_write\n  description: Write files in projects you granted (explicit only).\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/aicharged-io-openapi.yml\n- scope: questionnaires\n  description: Manage your questionnaires.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/aicharged-io-openapi.yml\n\
  - scope: runs\n  description: Run AI tools and read your runs.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/aicharged-io-openapi.yml\n- scope: servers\n  description: Your servers (Hetzner) and machine actions.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/aicharged-io-openapi.yml\n- scope: storage\n  description: Read and write your buckets.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/aicharged-io-openapi.yml\n- scope: tasks_steer\n  description: tasks_steer\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/aicharged-io-openapi.yml\n- scope: time\n  description: Time items and views.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/aicharged-io-openapi.yml\n- scope: ui\n  description: Adaptive UI profile and proposals.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/aicharged-io-openapi.yml\n- scope: vast\n  description: Search, rent and destroy Vast.ai GPU instances.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/aicharged-io-openapi.yml\n\
  - scope: voice\n  description: Voice sessions and voice agents.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/aicharged-io-openapi.yml\n- scope: workspace\n  description: workspace\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/aicharged-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/aicharged-io/scopes/aicharged-io-scopes.yml
summary_line: 26 scopes · authorizationCode
tags:
- Company
- AI Agents
- MCP
- Image Generation
- Video
- Audio
- 3D
- Data
- Developer Tools
- CLI
token_bound: false
token_urls:
- https://aicharged.io/oauth/token
---
