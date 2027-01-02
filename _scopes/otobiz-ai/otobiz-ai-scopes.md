---
api_specs:
- filename: otobiz-ai-openapi-generated.yml
  format: yaml
  label: Otobiz API
  slug: otobiz-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/otobiz-ai/openapi/_ae-authored/otobiz-ai-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://otobiz.ai/docs/developers/scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Otobiz Scopes
name_suffix: OAuth Scopes
note: Your role always limits your scopes, and it is checked on every call.
oauth_evidence: true
overview: 'Otobiz publishes 17 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Otobiz API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Otobiz
provider_slug: otobiz-ai
schemes: []
scope_count: 17
scope_names:
- inbox:read
- inbox:write
- contacts:read
- contacts:write
- automations:read
- automations:write
- posts:read
- posts:write
- analytics:read
- analytics:write
- connections:read
- connections:write
- account:read
- account:write
- ai_agent:read
- ai_agent:write
- offline_access
scopes:
- description: Read the Inbox
  flows: []
  scope: inbox:read
- description: Read and change the Inbox
  flows: []
  scope: inbox:write
- description: Read contacts
  flows: []
  scope: contacts:read
- description: Read and change contacts
  flows: []
  scope: contacts:write
- description: Read automations and sequence enrolments
  flows: []
  scope: automations:read
- description: Read and change automations and sequence enrolments
  flows: []
  scope: automations:write
- description: Read posts
  flows: []
  scope: posts:read
- description: Read and change posts
  flows: []
  scope: posts:write
- description: Read analytics
  flows: []
  scope: analytics:read
- description: Read and change analytics
  flows: []
  scope: analytics:write
- description: Read connections, and connected mailboxes' mail, calendar and drive files
  flows: []
  scope: connections:read
- description: Read and change connections, and connected mailboxes' mail, calendar and drive files
  flows: []
  scope: connections:write
- description: Read your account, team and who gets conversations
  flows: []
  scope: account:read
- description: Read and change your account, team and who gets conversations
  flows: []
  scope: account:write
- description: ''
  flows: []
  scope: ai_agent:read
- description: ''
  flows: []
  scope: ai_agent:write
- description: ''
  flows: []
  scope: offline_access
slug: otobiz-ai-scopes
source_filename: otobiz-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://otobiz.ai/docs/developers/scopes\n- https://app.otobiz.ai/.well-known/oauth-authorization-server\ndocs: https://otobiz.ai/docs/developers/scopes\nscopes:\n- scope: inbox:read\n  description: Read the Inbox\n- scope: inbox:write\n  description: Read and change the Inbox\n- scope: contacts:read\n  description: Read contacts\n- scope: contacts:write\n  description: Read and change contacts\n- scope: automations:read\n  description: Read automations and sequence enrolments\n- scope: automations:write\n  description: Read and change automations and sequence enrolments\n- scope: posts:read\n  description: Read posts\n- scope: posts:write\n  description: Read and change posts\n- scope: analytics:read\n  description: Read analytics\n- scope: analytics:write\n  description: Read and change analytics\n- scope: connections:read\n  description: Read connections, and connected mailboxes' mail, calendar and drive files\n- scope:\
  \ connections:write\n  description: Read and change connections, and connected mailboxes' mail, calendar and drive files\n- scope: account:read\n  description: Read your account, team and who gets conversations\n- scope: account:write\n  description: Read and change your account, team and who gets conversations\n- scope: ai_agent:read\n  description: null\n  note: In scopes_supported of the published authorization server metadata; not described on the scopes page.\n- scope: ai_agent:write\n  description: null\n  note: In scopes_supported of the published authorization server metadata; not described on the scopes page.\n- scope: offline_access\n  description: null\n  note: In scopes_supported of the published authorization server metadata; not described on the scopes page.\nnote: Your role always limits your scopes, and it is checked on every call.\n"
source_yaml_url: https://artifacts.apis.io/otobiz-ai/scopes/otobiz-ai-scopes.yml
summary_line: 17 scopes
tags:
- Social Media Automation
- Unified Inbox
- Creator Tools
- Business Messaging
- AI Agents
- Scheduler
- MCP
- Instagram
- Automation
- Webhook
token_bound: false
token_urls: []
---
