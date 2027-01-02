---
api_specs:
- filename: gramgpt-io-accounts-api-openapi.yml
  format: yaml
  label: GramGPT Accounts API
  slug: gramgpt-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-accounts-api-openapi.yml
- filename: gramgpt-io-blacklists-api-openapi.yml
  format: yaml
  label: GramGPT Blacklists API
  slug: gramgpt-io-blacklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-blacklists-api-openapi.yml
- filename: gramgpt-io-history-api-openapi.yml
  format: yaml
  label: GramGPT History API
  slug: gramgpt-io-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-history-api-openapi.yml
- filename: gramgpt-io-marketplace-api-openapi.yml
  format: yaml
  label: GramGPT Marketplace API
  slug: gramgpt-io-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-marketplace-api-openapi.yml
- filename: gramgpt-io-me-api-openapi.yml
  format: yaml
  label: GramGPT Me API
  slug: gramgpt-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-me-api-openapi.yml
- filename: gramgpt-io-media-api-openapi.yml
  format: yaml
  label: GramGPT Media API
  slug: gramgpt-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-media-api-openapi.yml
- filename: gramgpt-io-meta-api-openapi.yml
  format: yaml
  label: GramGPT Meta API
  slug: gramgpt-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-meta-api-openapi.yml
- filename: gramgpt-io-parsing-api-openapi.yml
  format: yaml
  label: GramGPT Parsing API
  slug: gramgpt-io-parsing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-parsing-api-openapi.yml
- filename: gramgpt-io-photos-api-openapi.yml
  format: yaml
  label: GramGPT Photos API
  slug: gramgpt-io-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-photos-api-openapi.yml
- filename: gramgpt-io-prompts-api-openapi.yml
  format: yaml
  label: GramGPT Prompts API
  slug: gramgpt-io-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-prompts-api-openapi.yml
- filename: gramgpt-io-proxies-api-openapi.yml
  format: yaml
  label: GramGPT Proxies API
  slug: gramgpt-io-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-proxies-api-openapi.yml
- filename: gramgpt-io-reminder-templates-api-openapi.yml
  format: yaml
  label: GramGPT Reminder Templates API
  slug: gramgpt-io-reminder-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-reminder-templates-api-openapi.yml
- filename: gramgpt-io-stats-api-openapi.yml
  format: yaml
  label: GramGPT Stats API
  slug: gramgpt-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-stats-api-openapi.yml
- filename: gramgpt-io-tasks-api-openapi.yml
  format: yaml
  label: GramGPT Tasks API
  slug: gramgpt-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-tasks-api-openapi.yml
- filename: gramgpt-io-tools-api-openapi.yml
  format: yaml
  label: GramGPT Tools API
  slug: gramgpt-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-tools-api-openapi.yml
- filename: gramgpt-io-webhooks-api-openapi.yml
  format: yaml
  label: GramGPT Webhooks API
  slug: gramgpt-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://gramgpt.io/api/v1/docs/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: GramGPT Scopes
name_suffix: OAuth Scopes
note: Scopes are advertised in scopes_supported of the protected-resource and authorization-server metadata and described in the API docs as the per-key scope (full | read).
oauth_evidence: true
overview: 'GramGPT publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the GramGPT API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: GramGPT
provider_slug: gramgpt-io
schemes: []
scope_count: 2
scope_names:
- full
- read
scopes:
- description: 'Full access: every REST endpoint and MCP tool, including Telegram service chats (777000 / 42777).'
  flows: []
  scope: full
- description: GET endpoints and read-only tools; every other call is 403 read_only_key. Does not see Telegram service chats.
  flows: []
  scope: read
slug: gramgpt-io-scopes
source_filename: gramgpt-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://gramgpt.io/.well-known/oauth-protected-resource\ndocs: https://gramgpt.io/api/v1/docs/\nscopes:\n- name: full\n  description: 'Full access: every REST endpoint and MCP tool, including Telegram service chats (777000 / 42777).'\n- name: read\n  description: GET endpoints and read-only tools; every other call is 403 read_only_key. Does not see Telegram service chats.\nnote: Scopes are advertised in scopes_supported of the protected-resource and authorization-server metadata and described\n  in the API docs as the per-key scope (full | read).\n"
source_yaml_url: https://artifacts.apis.io/gramgpt-io/scopes/gramgpt-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Telegram
- Social Media Automation
- Marketing Automation
- Artificial Intelligence
- MCP
- Messaging
token_bound: false
token_urls: []
---
