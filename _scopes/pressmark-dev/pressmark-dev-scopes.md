---
api_specs:
- filename: pressmark-dev-auth-api-openapi.yml
  format: yaml
  label: Pressmark Auth API
  slug: pressmark-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-auth-api-openapi.yml
- filename: pressmark-dev-copilot-api-openapi.yml
  format: yaml
  label: Pressmark Copilot API
  slug: pressmark-dev-copilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-copilot-api-openapi.yml
- filename: pressmark-dev-feedback-api-openapi.yml
  format: yaml
  label: Pressmark Feedback API
  slug: pressmark-dev-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-feedback-api-openapi.yml
- filename: pressmark-dev-generate-api-openapi.yml
  format: yaml
  label: Pressmark Generate API
  slug: pressmark-dev-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-generate-api-openapi.yml
- filename: pressmark-dev-lifecycle-api-openapi.yml
  format: yaml
  label: Pressmark Lifecycle API
  slug: pressmark-dev-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-lifecycle-api-openapi.yml
- filename: pressmark-dev-preview-api-openapi.yml
  format: yaml
  label: Pressmark Preview API
  slug: pressmark-dev-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-preview-api-openapi.yml
- filename: pressmark-dev-pricing-api-openapi.yml
  format: yaml
  label: Pressmark Pricing API
  slug: pressmark-dev-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-pricing-api-openapi.yml
authorization_urls:
- https://auth.openai.com/api/accounts/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Pressmark Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Pressmark publishes 4 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Pressmark API on a user''s behalf.


  Tokens are issued from https://auth.openai.com/api/accounts/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Pressmark
provider_slug: pressmark-dev
schemes:
- description: Sign in with ChatGPT to delegate AI Copilot generation and OCR to your ChatGPT Plus/Pro/Team subscription quota.
  flows:
  - authorizationUrl: https://auth.openai.com/api/accounts/authorize
    flow: authorizationCode
    tokenUrl: https://auth.openai.com/api/accounts/oauth/token
  name: chatgpt_oauth
  source: openapi/pressmark-dev-openapi.yml
scope_count: 4
scope_names:
- email
- model.request
- openid
- profile
scopes:
- description: User email address
  flows:
  - authorizationCode
  scope: email
- description: Pass-through ChatGPT subscription compute allowance
  flows:
  - authorizationCode
  scope: model.request
- description: OpenID Connect user profile
  flows:
  - authorizationCode
  scope: openid
- description: User profile information
  flows:
  - authorizationCode
  scope: profile
slug: pressmark-dev-scopes
source_filename: pressmark-dev-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/pressmark-dev-openapi.yml\nschemes:\n- name: chatgpt_oauth\n  source: openapi/pressmark-dev-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://auth.openai.com/api/accounts/authorize\n    tokenUrl: https://auth.openai.com/api/accounts/oauth/token\n  description: Sign in with ChatGPT to delegate AI Copilot generation and OCR to your ChatGPT\n    Plus/Pro/Team subscription quota.\nscopes:\n- scope: email\n  description: User email address\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/pressmark-dev-openapi.yml\n- scope: model.request\n  description: Pass-through ChatGPT subscription compute allowance\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/pressmark-dev-openapi.yml\n- scope: openid\n  description: OpenID Connect user profile\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/pressmark-dev-openapi.yml\n- scope: profile\n  description: User profile information\n\
  \  flows:\n  - authorizationCode\n  sources:\n  - openapi/pressmark-dev-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/pressmark-dev/scopes/pressmark-dev-scopes.yml
summary_line: 4 scopes · authorizationCode
tags:
- Company
- PDF Generation
- Documents
- Invoicing
- Contracts
- Real Estate
- MCP
- AI Agents
token_bound: false
token_urls:
- https://auth.openai.com/api/accounts/oauth/token
---
