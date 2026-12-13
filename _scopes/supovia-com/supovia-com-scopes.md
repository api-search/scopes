---
api_specs:
- filename: supovia-com-batch-api-openapi.yml
  format: yaml
  label: Supovia Batch API
  slug: supovia-com-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-batch-api-openapi.yml
- filename: supovia-com-conversations-api-openapi.yml
  format: yaml
  label: Supovia Conversations API
  slug: supovia-com-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-conversations-api-openapi.yml
- filename: supovia-com-customers-api-openapi.yml
  format: yaml
  label: Supovia Customers API
  slug: supovia-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-customers-api-openapi.yml
- filename: supovia-com-documents-api-openapi.yml
  format: yaml
  label: Supovia Documents API
  slug: supovia-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-documents-api-openapi.yml
- filename: supovia-com-messages-api-openapi.yml
  format: yaml
  label: Supovia Messages API
  slug: supovia-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-messages-api-openapi.yml
- filename: supovia-com-sandbox-api-openapi.yml
  format: yaml
  label: Supovia Sandbox API
  slug: supovia-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-sandbox-api-openapi.yml
- filename: supovia-com-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: Supovia Webhook subscriptions API
  slug: supovia-com-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-webhook-subscriptions-api-openapi.yml
- filename: supovia-com-websites-api-openapi.yml
  format: yaml
  label: Supovia Websites API
  slug: supovia-com-websites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-websites-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.supovia.com/auth.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Supovia Scopes
name_suffix: OAuth Scopes
note: The REST API uses scoped API keys (HTTP Basic), not OAuth; its per-resource scopes are named in the OpenAPI operation descriptions. OAuth scopes apply only to the MCP server.
oauth_evidence: true
overview: 'Supovia publishes 9 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Supovia API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Supovia
provider_slug: supovia-com
schemes: []
scope_count: 9
scope_names:
- conversations:read
- customers:read
- customers:write
- documents:read
- messages:read
- messages:write
- websites:read
- supovia:read
- supovia:write
scopes:
- description: Read conversations.
  flows: []
  scope: conversations:read
- description: Read customers.
  flows: []
  scope: customers:read
- description: Create and update customers.
  flows: []
  scope: customers:write
- description: Read help-center documents.
  flows: []
  scope: documents:read
- description: Read messages.
  flows: []
  scope: messages:read
- description: Send messages and post reads, ratings and reactions.
  flows: []
  scope: messages:write
- description: Read websites.
  flows: []
  scope: websites:read
- description: Read operations use `supovia:read`.
  flows: []
  scope: supovia:read
- description: Approved support mutations use `supovia:write`.
  flows: []
  scope: supovia:write
slug: supovia-com-scopes
source_filename: supovia-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://www.supovia.com/auth.md\ndocs: https://www.supovia.com/auth.md\nnote: The REST API uses scoped API keys (HTTP Basic), not OAuth; its per-resource scopes are named in the OpenAPI operation descriptions. OAuth scopes apply only to the MCP server.\nscopes:\n- name: conversations:read\n  applies_to: REST API key\n  description: Read conversations.\n  source: openapi/supovia-com-openapi.yml\n- name: customers:read\n  applies_to: REST API key\n  description: Read customers.\n  source: openapi/supovia-com-openapi.yml\n- name: customers:write\n  applies_to: REST API key\n  description: Create and update customers.\n  source: openapi/supovia-com-openapi.yml\n- name: documents:read\n  applies_to: REST API key\n  description: Read help-center documents.\n  source: openapi/supovia-com-openapi.yml\n- name: messages:read\n  applies_to: REST API key\n  description: Read messages.\n  source: openapi/supovia-com-openapi.yml\n- name:\
  \ messages:write\n  applies_to: REST API key\n  description: Send messages and post reads, ratings and reactions.\n  source: openapi/supovia-com-openapi.yml\n- name: websites:read\n  applies_to: REST API key\n  description: Read websites.\n  source: openapi/supovia-com-openapi.yml\n- name: supovia:read\n  applies_to: MCP OAuth\n  description: Read operations use `supovia:read`.\n  source: https://www.supovia.com/auth.md\n- name: supovia:write\n  applies_to: MCP OAuth\n  description: Approved support mutations use `supovia:write`.\n  source: https://www.supovia.com/auth.md\n"
source_yaml_url: https://artifacts.apis.io/supovia-com/scopes/supovia-com-scopes.yml
summary_line: 9 scopes
tags:
- Company
- Customer Service
- Live Chat
- Help Desk
- Shared Inbox
- AI Agents
- WhatsApp
- Webhook
- MCP
token_bound: false
token_urls: []
---
