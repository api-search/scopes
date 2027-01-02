---
api_specs:
- filename: messengeragent-dev-account-setup-api-openapi.yml
  format: yaml
  label: Agent Messenger Account setup API
  slug: messengeragent-dev-account-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messengeragent-dev/openapi/messengeragent-dev-account-setup-api-openapi.yml
- filename: messengeragent-dev-accounts-api-openapi.yml
  format: yaml
  label: Agent Messenger Accounts API
  slug: messengeragent-dev-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messengeragent-dev/openapi/messengeragent-dev-accounts-api-openapi.yml
- filename: messengeragent-dev-contacts-api-openapi.yml
  format: yaml
  label: Agent Messenger Contacts API
  slug: messengeragent-dev-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messengeragent-dev/openapi/messengeragent-dev-contacts-api-openapi.yml
- filename: messengeragent-dev-conversations-api-openapi.yml
  format: yaml
  label: Agent Messenger Conversations API
  slug: messengeragent-dev-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messengeragent-dev/openapi/messengeragent-dev-conversations-api-openapi.yml
- filename: messengeragent-dev-embedding-api-openapi.yml
  format: yaml
  label: Agent Messenger Embedding API
  slug: messengeragent-dev-embedding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messengeragent-dev/openapi/messengeragent-dev-embedding-api-openapi.yml
- filename: messengeragent-dev-messages-api-openapi.yml
  format: yaml
  label: Agent Messenger Messages API
  slug: messengeragent-dev-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messengeragent-dev/openapi/messengeragent-dev-messages-api-openapi.yml
- filename: messengeragent-dev-webhooks-api-openapi.yml
  format: yaml
  label: Agent Messenger Webhooks API
  slug: messengeragent-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messengeragent-dev/openapi/messengeragent-dev-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://messengeragent.dev/agents
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Agent Messenger Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares only an http bearer API key. OAuth scopes apply to the remote MCP server; the REST API key carries comparable permissions documented at https://messengeragent.dev/api-docs (recorded under api_key_permissions).
oauth_evidence: true
overview: 'Agent Messenger publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Agent Messenger API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Agent Messenger
provider_slug: messengeragent-dev
schemes: []
scope_count: 3
scope_names:
- read
- manage
- send
scopes:
- description: Read — connected accounts, chats, message history, contacts
  flows: []
  scope: read
- description: Manage — create and organize contacts and tags, without sending anything
  flows: []
  scope: manage
- description: Send — send messages from your connected accounts
  flows: []
  scope: send
slug: messengeragent-dev-scopes
source_filename: messengeragent-dev-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://messengeragent.dev/agents\ndocs: https://messengeragent.dev/agents\nnote: The OpenAPI declares only an http bearer API key. OAuth scopes apply to the remote MCP server; the REST API key carries comparable\n  permissions documented at https://messengeragent.dev/api-docs (recorded under api_key_permissions).\nscopes:\n- name: read\n  label: Read\n  description: Read — connected accounts, chats, message history, contacts\n  surface: mcp-oauth\n- name: manage\n  label: Manage\n  description: Manage — create and organize contacts and tags, without sending anything\n  surface: mcp-oauth\n- name: send\n  label: Send\n  description: Send — send messages from your connected accounts\n  surface: mcp-oauth\napi_key_permissions:\n- name: read\n  description: Read — list accounts, conversations, messages and contacts.\n- name: send\n  description: Send — send messages. Each one spends a credit, so withhold it from a reporting job.\n\
  - name: embed\n  description: Embed — make links that show an account's chat in an iframe on your site.\n- name: accounts\n  description: Accounts — create accounts, sign them in and out, and delete them. Enterprise plan only.\n"
source_yaml_url: https://artifacts.apis.io/messengeragent-dev/scopes/messengeragent-dev-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Messaging
- WhatsApp
- Telegram
- LinkedIn
- Facebook Messenger
- MCP
- AI Agents
- Chat
token_bound: false
token_urls: []
---
