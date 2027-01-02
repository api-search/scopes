---
api_specs:
- filename: workonit-ai-approvals-api-openapi.yml
  format: yaml
  label: workonit Approvals API
  slug: workonit-ai-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-approvals-api-openapi.yml
- filename: workonit-ai-companies-api-openapi.yml
  format: yaml
  label: workonit Companies API
  slug: workonit-ai-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-companies-api-openapi.yml
- filename: workonit-ai-connection-api-openapi.yml
  format: yaml
  label: workonit Connection API
  slug: workonit-ai-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-connection-api-openapi.yml
- filename: workonit-ai-customers-api-openapi.yml
  format: yaml
  label: workonit Customers API
  slug: workonit-ai-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-customers-api-openapi.yml
- filename: workonit-ai-issues-api-openapi.yml
  format: yaml
  label: workonit Issues API
  slug: workonit-ai-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-issues-api-openapi.yml
- filename: workonit-ai-links-api-openapi.yml
  format: yaml
  label: workonit Links API
  slug: workonit-ai-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-links-api-openapi.yml
- filename: workonit-ai-payments-api-openapi.yml
  format: yaml
  label: workonit Payments API
  slug: workonit-ai-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-payments-api-openapi.yml
- filename: workonit-ai-presenter-api-openapi.yml
  format: yaml
  label: workonit Presenter API
  slug: workonit-ai-presenter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-presenter-api-openapi.yml
- filename: workonit-ai-recruiting-api-openapi.yml
  format: yaml
  label: workonit Recruiting API
  slug: workonit-ai-recruiting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-recruiting-api-openapi.yml
- filename: workonit-ai-requests-api-openapi.yml
  format: yaml
  label: workonit Requests API
  slug: workonit-ai-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-requests-api-openapi.yml
- filename: workonit-ai-social-api-openapi.yml
  format: yaml
  label: workonit Social API
  slug: workonit-ai-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-social-api-openapi.yml
- filename: workonit-ai-state-api-openapi.yml
  format: yaml
  label: workonit State API
  slug: workonit-ai-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-state-api-openapi.yml
- filename: workonit-ai-subscriptions-api-openapi.yml
  format: yaml
  label: workonit Subscriptions API
  slug: workonit-ai-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workonit-ai/openapi/workonit-ai-subscriptions-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.workonit.ai/developers
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: workonit Scopes
name_suffix: OAuth Scopes
note: Server API keys carry domains (תחומים) reported by GET /v1/connection; the OAuth scopes apply to the MCP account endpoint.
oauth_evidence: true
overview: 'workonit publishes 12 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the workonit API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: workonit
provider_slug: workonit-ai
schemes: []
scope_count: 12
scope_names:
- payments
- issues
- customers
- approvals
- recruiting
- state
- presenter
- social.write
- links
- openid
- email
- profile
scopes:
- description: Server API domain; a key without it gets 403 SCOPE_DENIED
  flows: []
  scope: payments
- description: Server API domain; a key without it gets 403 SCOPE_DENIED
  flows: []
  scope: issues
- description: Server API domain; a key without it gets 403 SCOPE_DENIED
  flows: []
  scope: customers
- description: Server API domain; a key without it gets 403 SCOPE_DENIED
  flows: []
  scope: approvals
- description: Server API domain; a key without it gets 403 SCOPE_DENIED
  flows: []
  scope: recruiting
- description: Server API domain; a key without it gets 403 SCOPE_DENIED
  flows: []
  scope: state
- description: Server API domain; a key without it gets 403 SCOPE_DENIED
  flows: []
  scope: presenter
- description: Server API domain; a key without it gets 403 SCOPE_DENIED
  flows: []
  scope: social.write
- description: Server API domain; a key without it gets 403 SCOPE_DENIED
  flows: []
  scope: links
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: email
- description: ''
  flows: []
  scope: profile
slug: workonit-ai-scopes
source_filename: workonit-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.workonit.ai/api/ext/v1/openapi.json\n- https://www.workonit.ai/.well-known/oauth-protected-resource\ndocs: https://www.workonit.ai/developers\nscopes:\n- name: payments\n  kind: api-key domain\n  description: Server API domain; a key without it gets 403 SCOPE_DENIED\n- name: issues\n  kind: api-key domain\n  description: Server API domain; a key without it gets 403 SCOPE_DENIED\n- name: customers\n  kind: api-key domain\n  description: Server API domain; a key without it gets 403 SCOPE_DENIED\n- name: approvals\n  kind: api-key domain\n  description: Server API domain; a key without it gets 403 SCOPE_DENIED\n- name: recruiting\n  kind: api-key domain\n  description: Server API domain; a key without it gets 403 SCOPE_DENIED\n- name: state\n  kind: api-key domain\n  description: Server API domain; a key without it gets 403 SCOPE_DENIED\n- name: presenter\n  kind: api-key domain\n  description: Server API domain;\
  \ a key without it gets 403 SCOPE_DENIED\n- name: social.write\n  kind: api-key domain\n  description: Server API domain; a key without it gets 403 SCOPE_DENIED\n- name: links\n  kind: api-key domain\n  description: Server API domain; a key without it gets 403 SCOPE_DENIED\n- name: openid\n  kind: oauth2\n  resource: https://www.workonit.ai/mcp/account\n- name: email\n  kind: oauth2\n  resource: https://www.workonit.ai/mcp/account\n- name: profile\n  kind: oauth2\n  resource: https://www.workonit.ai/mcp/account\nnote: Server API keys carry domains (תחומים) reported by GET /v1/connection; the OAuth scopes apply to the MCP account endpoint.\n"
source_yaml_url: https://artifacts.apis.io/workonit-ai/scopes/workonit-ai-scopes.yml
summary_line: 12 scopes
tags:
- Company
- AI Agents
- AI Workers
- Business Operations
- Human Resources
- Payroll
- CRM
- Payments
- MCP
- Israel
token_bound: false
token_urls: []
---
