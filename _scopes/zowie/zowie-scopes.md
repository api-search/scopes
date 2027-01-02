---
api_specs:
- filename: zowie-chatbot-api-openapi.yml
  format: yaml
  label: Zowie Chatbot API
  slug: zowie-chatbot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-chatbot-api-openapi.yml
- filename: zowie-config-mirror-api-openapi.yml
  format: yaml
  label: Zowie Config Mirror API
  slug: zowie-config-mirror-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-config-mirror-api-openapi.yml
- filename: zowie-conversation-context-api-openapi.yml
  format: yaml
  label: Zowie Conversation Context API
  slug: zowie-conversation-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-conversation-context-api-openapi.yml
- filename: zowie-crm-api-openapi.yml
  format: yaml
  label: Zowie CRM API
  slug: zowie-crm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-crm-api-openapi.yml
- filename: zowie-genai-search-api-openapi.yml
  format: yaml
  label: Zowie Genai Search API
  slug: zowie-genai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-genai-search-api-openapi.yml
- filename: zowie-import-api-openapi.yml
  format: yaml
  label: Zowie Import API
  slug: zowie-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-import-api-openapi.yml
- filename: zowie-inbox-api-openapi.yml
  format: yaml
  label: Zowie Inbox API
  slug: zowie-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-inbox-api-openapi.yml
- filename: zowie-interactions-api-openapi.yml
  format: yaml
  label: Zowie Interactions API
  slug: zowie-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-interactions-api-openapi.yml
- filename: zowie-knowledge-base-api-openapi.yml
  format: yaml
  label: Zowie Knowledge Base API
  slug: zowie-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-knowledge-base-api-openapi.yml
- filename: zowie-outbound-calls-api-openapi.yml
  format: yaml
  label: Zowie Outbound Calls API
  slug: zowie-outbound-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-outbound-calls-api-openapi.yml
- filename: zowie-sales-skills-api-openapi.yml
  format: yaml
  label: Zowie Sales Skills API
  slug: zowie-sales-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-sales-skills-api-openapi.yml
- filename: zowie-saml-api-openapi.yml
  format: yaml
  label: Zowie SAML API
  slug: zowie-saml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-saml-api-openapi.yml
- filename: zowie-sms-api-openapi.yml
  format: yaml
  label: Zowie Sms API
  slug: zowie-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-sms-api-openapi.yml
- filename: zowie-tr-api-openapi.yml
  format: yaml
  label: Zowie Tr API
  slug: zowie-tr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-tr-api-openapi.yml
- filename: zowie-user-management-api-openapi.yml
  format: yaml
  label: Zowie User Management API
  slug: zowie-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-user-management-api-openapi.yml
- filename: zowie-whatsapp-api-openapi.yml
  format: yaml
  label: Zowie WhatsApp API
  slug: zowie-whatsapp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zowie/openapi/zowie-whatsapp-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.zowie.ai/docs/zowie-mcp-permissions.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Zowie Scopes
name_suffix: OAuth Scopes
note: The docs publish the consent-screen permission labels, not machine scope strings; names below are the labels verbatim. Each call is also checked against the user's own Zowie permissions (e.g. PROCESS_VIEW, PROCESS_UPDATE) and the per-AI-agent "What can agents do?" setting (Nothing / Read / Write to staging / Write to live; default Write to staging).
oauth_evidence: true
overview: 'Zowie publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Zowie API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Zowie
provider_slug: zowie
schemes: []
scope_count: 6
scope_names:
- List environments & AI Agents
- Read configuration & conversations
- Edit the staging version
- Publish to production
- Read usage analytics
- Test conversations
scopes:
- description: See which environments and AI Agents you can access.
  flows: []
  scope: List environments & AI Agents
- description: View AI Agent configuration and interaction history — transcripts, event logs and the prompts behind them.
  flows: []
  scope: Read configuration & conversations
- description: Create and update configuration on the staging version only, never production.
  flows: []
  scope: Edit the staging version
- description: Promote reviewed changes to the live production version, and edit the few things that have no staging copy. Granted on top of Edit the staging version, never on its own. Not granted by default to any AI client.
  flows: []
  scope: Publish to production
- description: Access aggregated usage and performance analytics. Only for accounts onboarded to Unified Data Access.
  flows: []
  scope: Read usage analytics
- description: Hold test conversations with the AI agent to verify changes.
  flows: []
  scope: Test conversations
slug: zowie-scopes
source_filename: zowie-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: searched\nsource: https://docs.zowie.ai/docs/zowie-mcp-permissions.md\ndocs: https://docs.zowie.ai/docs/zowie-mcp-permissions.md\napplies_to: Zowie MCP server OAuth consent (the REST API uses an X-API-Key header and declares no oauth2 scheme)\nnote: >-\n  The docs publish the consent-screen permission labels, not machine scope strings; names below are the labels\n  verbatim. Each call is also checked against the user's own Zowie permissions (e.g. PROCESS_VIEW, PROCESS_UPDATE)\n  and the per-AI-agent \"What can agents do?\" setting (Nothing / Read / Write to staging / Write to live; default\n  Write to staging).\nscopes:\n- name: List environments & AI Agents\n  description: See which environments and AI Agents you can access.\n  required: true\n- name: Read configuration & conversations\n  description: View AI Agent configuration and interaction history — transcripts, event logs and the prompts behind them.\n  required: true\n- name: Edit the\
  \ staging version\n  description: Create and update configuration on the staging version only, never production.\n- name: Publish to production\n  description: >-\n    Promote reviewed changes to the live production version, and edit the few things that have no staging copy.\n    Granted on top of Edit the staging version, never on its own. Not granted by default to any AI client.\n- name: Read usage analytics\n  description: Access aggregated usage and performance analytics. Only for accounts onboarded to Unified Data Access.\n- name: Test conversations\n  description: Hold test conversations with the AI agent to verify changes.\n"
source_yaml_url: https://artifacts.apis.io/zowie/scopes/zowie-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Customer Service
- Artificial Intelligence
- AI Agents
- Chatbots
- E-Commerce
token_bound: false
token_urls: []
---
