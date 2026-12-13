---
api_specs:
- filename: papergarden-ai-books-api-openapi.yml
  format: yaml
  label: Papergarden Books API
  slug: papergarden-ai-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-books-api-openapi.yml
- filename: papergarden-ai-credits-api-openapi.yml
  format: yaml
  label: Papergarden Credits API
  slug: papergarden-ai-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-credits-api-openapi.yml
- filename: papergarden-ai-feedback-api-openapi.yml
  format: yaml
  label: Papergarden Feedback API
  slug: papergarden-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-feedback-api-openapi.yml
- filename: papergarden-ai-guide-api-openapi.yml
  format: yaml
  label: Papergarden Guide API
  slug: papergarden-ai-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-guide-api-openapi.yml
- filename: papergarden-ai-image-jobs-api-openapi.yml
  format: yaml
  label: Papergarden Image Jobs API
  slug: papergarden-ai-image-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-image-jobs-api-openapi.yml
- filename: papergarden-ai-images-api-openapi.yml
  format: yaml
  label: Papergarden Images API
  slug: papergarden-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-images-api-openapi.yml
- filename: papergarden-ai-orders-api-openapi.yml
  format: yaml
  label: Papergarden Orders API
  slug: papergarden-ai-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-orders-api-openapi.yml
- filename: papergarden-ai-shared-api-openapi.yml
  format: yaml
  label: Papergarden Shared API
  slug: papergarden-ai-shared-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-shared-api-openapi.yml
authorization_urls:
- https://papergarden.ai/api/auth/oauth2/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Papergarden Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Papergarden publishes 4 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Papergarden API on a user''s behalf.


  Tokens are issued from https://papergarden.ai/api/auth/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Papergarden
provider_slug: papergarden-ai
schemes:
- description: 'Sign in to the user''s papergarden account. Optional for most operations (the bookId is the key); needed for list_books and get_orders without ids. Dynamic client registration: POST https://papergarden.ai/api/auth/oauth2/register. Metadata: https://papergarden.ai/.well-known/oauth-authorization-server/api/auth.'
  flows:
  - authorizationUrl: https://papergarden.ai/api/auth/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://papergarden.ai/api/auth/oauth2/token
  name: oauth2
  source: openapi/papergarden-ai-openapi.json
scope_count: 4
scope_names:
- email
- offline_access
- openid
- profile
scopes:
- description: The user's email.
  flows:
  - authorizationCode
  scope: email
- description: Stay connected (refresh token).
  flows:
  - authorizationCode
  scope: offline_access
- description: Who the user is.
  flows:
  - authorizationCode
  scope: openid
- description: The user's name.
  flows:
  - authorizationCode
  scope: profile
slug: papergarden-ai-scopes
source_filename: papergarden-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: derived\nsource: openapi/papergarden-ai-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/papergarden-ai-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://papergarden.ai/api/auth/oauth2/authorize\n    tokenUrl: https://papergarden.ai/api/auth/oauth2/token\n  description: 'Sign in to the user''s papergarden account. Optional for most operations (the\n    bookId is the key); needed for list_books and get_orders without ids. Dynamic client registration:\n    POST https://papergarden.ai/api/auth/oauth2/register. Metadata: https://papergarden.ai/.well-known/oauth-authorization-server/api/auth.'\nscopes:\n- scope: email\n  description: The user's email.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/papergarden-ai-openapi.json\n- scope: offline_access\n  description: Stay connected (refresh token).\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/papergarden-ai-openapi.json\n- scope: openid\n\
  \  description: Who the user is.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/papergarden-ai-openapi.json\n- scope: profile\n  description: The user's name.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/papergarden-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/papergarden-ai/scopes/papergarden-ai-scopes.yml
summary_line: 4 scopes · authorizationCode
tags:
- Company
- Artificial Intelligence
- Children
- Storytelling
- Printing
token_bound: false
token_urls:
- https://papergarden.ai/api/auth/oauth2/token
---
