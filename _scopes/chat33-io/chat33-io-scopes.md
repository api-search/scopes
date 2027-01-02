---
api_specs:
- filename: chat33-io-account-api-openapi.yml
  format: yaml
  label: Chat33 Account API
  slug: chat33-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-account-api-openapi.yml
- filename: chat33-io-accounts-api-openapi.yml
  format: yaml
  label: Chat33 Accounts API
  slug: chat33-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-accounts-api-openapi.yml
- filename: chat33-io-analytics-api-openapi.yml
  format: yaml
  label: Chat33 Analytics API
  slug: chat33-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-analytics-api-openapi.yml
- filename: chat33-io-api-keys-api-openapi.yml
  format: yaml
  label: Chat33 API Keys API
  slug: chat33-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-api-keys-api-openapi.yml
- filename: chat33-io-approvals-api-openapi.yml
  format: yaml
  label: Chat33 Approvals API
  slug: chat33-io-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-approvals-api-openapi.yml
- filename: chat33-io-comments-api-openapi.yml
  format: yaml
  label: Chat33 Comments API
  slug: chat33-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-comments-api-openapi.yml
- filename: chat33-io-connect-api-openapi.yml
  format: yaml
  label: Chat33 Connect API
  slug: chat33-io-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-connect-api-openapi.yml
- filename: chat33-io-flows-api-openapi.yml
  format: yaml
  label: Chat33 Flows API
  slug: chat33-io-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-flows-api-openapi.yml
- filename: chat33-io-inbox-api-openapi.yml
  format: yaml
  label: Chat33 Inbox API
  slug: chat33-io-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-inbox-api-openapi.yml
- filename: chat33-io-media-api-openapi.yml
  format: yaml
  label: Chat33 Media API
  slug: chat33-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-media-api-openapi.yml
- filename: chat33-io-posts-api-openapi.yml
  format: yaml
  label: Chat33 Posts API
  slug: chat33-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-posts-api-openapi.yml
- filename: chat33-io-webhooks-api-openapi.yml
  format: yaml
  label: Chat33 Webhooks API
  slug: chat33-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://chat33.io/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Chat33 Scopes
name_suffix: OAuth Scopes
note: scopes_supported read from the protected-resource metadata (HTTP 200); tool mapping and connect:write from https://chat33.io/mcp and the OpenAPI ApiKeyAuth description. The same scopes apply to API keys.
oauth_evidence: true
overview: 'Chat33 publishes 12 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Chat33 API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Chat33
provider_slug: chat33-io
schemes: []
scope_count: 12
scope_names:
- accounts:read
- accounts:write
- posts:read
- posts:write
- media:write
- flows:read
- flows:write
- inbox:read
- inbox:write
- comments:read
- comments:write
- connect:write
scopes:
- description: List connected social accounts
  flows: []
  scope: accounts:read
- description: Manage connected accounts (default scope on API keys)
  flows: []
  scope: accounts:write
- description: Read posts, logs, analytics and approvals
  flows: []
  scope: posts:read
- description: Create, validate, delete posts; request approval; add notes
  flows: []
  scope: posts:write
- description: Upload media
  flows: []
  scope: media:write
- description: Read DM-automation flows
  flows: []
  scope: flows:read
- description: Create flows and change status
  flows: []
  scope: flows:write
- description: Read DM conversations (opt-in)
  flows: []
  scope: inbox:read
- description: Send DM replies (opt-in)
  flows: []
  scope: inbox:write
- description: Read post comments (opt-in)
  flows: []
  scope: comments:read
- description: Reply to comments (opt-in)
  flows: []
  scope: comments:write
- description: Connect your users' own social accounts via the developer connect API; never granted by default
  flows: []
  scope: connect:write
slug: chat33-io-scopes
source_filename: chat33-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://chat33.io/.well-known/oauth-protected-resource\ndocs: https://chat33.io/mcp\nnote: scopes_supported read from the protected-resource metadata (HTTP 200); tool mapping and connect:write from https://chat33.io/mcp and the OpenAPI ApiKeyAuth description. The same scopes apply to API\n  keys.\nscopes:\n- name: accounts:read\n  description: List connected social accounts\n  mcp_tools: list_accounts\n- name: accounts:write\n  description: Manage connected accounts (default scope on API keys)\n- name: posts:read\n  description: Read posts, logs, analytics and approvals\n  mcp_tools: list_posts, get_post, get_post_logs, get_analytics, list_approvals\n- name: posts:write\n  description: Create, validate, delete posts; request approval; add notes\n  mcp_tools: create_post, validate_post, delete_post, request_approval, add_post_note\n- name: media:write\n  description: Upload media\n  mcp_tools: upload_media, create_upload_url\n\
  - name: flows:read\n  description: Read DM-automation flows\n  mcp_tools: list_flows, get_flow\n- name: flows:write\n  description: Create flows and change status\n  mcp_tools: create_flow, set_flow_status\n- name: inbox:read\n  description: Read DM conversations (opt-in)\n  mcp_tools: list_conversations, get_messages\n- name: inbox:write\n  description: Send DM replies (opt-in)\n  mcp_tools: reply_to_conversation\n- name: comments:read\n  description: Read post comments (opt-in)\n  mcp_tools: list_post_comments\n- name: comments:write\n  description: Reply to comments (opt-in)\n  mcp_tools: reply_to_comment\n- name: connect:write\n  description: Connect your users' own social accounts via the developer connect API; never granted by default\n"
source_yaml_url: https://artifacts.apis.io/chat33-io/scopes/chat33-io-scopes.yml
summary_line: 12 scopes
tags:
- Company
- Social Media
- Instagram
- DM Automation
- Social Media Scheduling
- Chatbots
- MCP
- Marketing Automation
token_bound: false
token_urls: []
---
