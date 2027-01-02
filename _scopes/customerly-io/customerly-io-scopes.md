---
api_specs:
- filename: customerly-io-companies-api-openapi.yml
  format: yaml
  label: Customerly Companies API
  slug: customerly-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customerly-io/openapi/customerly-io-companies-api-openapi.yml
- filename: customerly-io-contacts-api-openapi.yml
  format: yaml
  label: Customerly Contacts API
  slug: customerly-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customerly-io/openapi/customerly-io-contacts-api-openapi.yml
- filename: customerly-io-conversations-api-openapi.yml
  format: yaml
  label: Customerly Conversations API
  slug: customerly-io-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customerly-io/openapi/customerly-io-conversations-api-openapi.yml
- filename: customerly-io-documents-api-openapi.yml
  format: yaml
  label: Customerly Documents API
  slug: customerly-io-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customerly-io/openapi/customerly-io-documents-api-openapi.yml
- filename: customerly-io-knowledge-base-api-openapi.yml
  format: yaml
  label: Customerly Knowledge Base API
  slug: customerly-io-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customerly-io/openapi/customerly-io-knowledge-base-api-openapi.yml
- filename: customerly-io-me-api-openapi.yml
  format: yaml
  label: Customerly Me API
  slug: customerly-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customerly-io/openapi/customerly-io-me-api-openapi.yml
- filename: customerly-io-messages-api-openapi.yml
  format: yaml
  label: Customerly Messages API
  slug: customerly-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customerly-io/openapi/customerly-io-messages-api-openapi.yml
- filename: customerly-io-segments-api-openapi.yml
  format: yaml
  label: Customerly Segments API
  slug: customerly-io-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customerly-io/openapi/customerly-io-segments-api-openapi.yml
- filename: customerly-io-tags-api-openapi.yml
  format: yaml
  label: Customerly Tags API
  slug: customerly-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customerly-io/openapi/customerly-io-tags-api-openapi.yml
- filename: customerly-io-webhooks-api-openapi.yml
  format: yaml
  label: Customerly Webhooks API
  slug: customerly-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customerly-io/openapi/customerly-io-webhooks-api-openapi.yml
- filename: customerly-io-whats-app-api-openapi.yml
  format: yaml
  label: Customerly Whats App API
  slug: customerly-io-whats-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customerly-io/openapi/customerly-io-whats-app-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.customerly.io/en/articles/63988-connect-customerly-mcp-to-claude
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Customerly Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Customerly publishes 8 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Customerly API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Customerly
provider_slug: customerly-io
schemes: []
scope_count: 8
scope_names:
- Lists
- Emails (Outbound)
- Inbox
- Inbox complete access
- Flows
- Insights
- Help Center
- Surveys (Feedback)
scopes:
- description: Lists resource
  flows: []
  scope: Lists
- description: Outbound emails
  flows: []
  scope: Emails (Outbound)
- description: Inbox conversations assigned to the user
  flows: []
  scope: Inbox
- description: Extends reach to all inboxes instead of only the ones assigned to you
  flows: []
  scope: Inbox complete access
- description: Flows
  flows: []
  scope: Flows
- description: Insights
  flows: []
  scope: Insights
- description: Help center articles
  flows: []
  scope: Help Center
- description: Surveys
  flows: []
  scope: Surveys (Feedback)
slug: customerly-io-scopes
source_filename: customerly-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Customerly MCP permissions\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://docs.customerly.io/en/articles/63988-connect-customerly-mcp-to-claude\ndocs: https://docs.customerly.io/en/articles/63988-connect-customerly-mcp-to-claude\napplies_to: MCP OAuth authorization (per-resource levels chosen on the Customerly authorize screen); REST access tokens carry permissions chosen at token creation, which cannot exceed the creating user.\nscopes:\n- name: Lists\n  levels:\n  - None\n  - Read\n  - Write\n  description: Lists resource\n- name: Emails (Outbound)\n  levels:\n  - None\n  - Read\n  - Write\n  description: Outbound emails\n- name: Inbox\n  levels:\n  - None\n  - Read\n  - Write\n  description: Inbox conversations assigned to the user\n- name: Inbox complete access\n  levels:\n  - None\n  - Read\n  - Write\n  description: Extends reach to all inboxes instead of only the ones assigned to you\n- name: Flows\n  levels:\n  - None\n  - Read\n  - Write\n  description:\
  \ Flows\n- name: Insights\n  levels:\n  - None\n  - Read\n  - Write\n  description: Insights\n- name: Help Center\n  levels:\n  - None\n  - Read\n  - Write\n  description: Help center articles\n- name: Surveys (Feedback)\n  levels:\n  - None\n  - Read\n  - Write\n  description: Surveys\n"
source_yaml_url: https://artifacts.apis.io/customerly-io/scopes/customerly-io-scopes.yml
summary_line: 8 scopes
tags:
- Company
- Customer Service
- Help Desk
- Live Chat
- AI Agents
- Software-as-a-Service
- MCP
token_bound: false
token_urls: []
---
