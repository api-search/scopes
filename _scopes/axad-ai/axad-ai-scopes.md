---
api_specs:
- filename: axad-ai-account-and-billing-api-openapi.yml
  format: yaml
  label: Axad Account and billing API
  slug: axad-ai-account-and-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-account-and-billing-api-openapi.yml
- filename: axad-ai-cards-api-openapi.yml
  format: yaml
  label: Axad Cards API
  slug: axad-ai-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-cards-api-openapi.yml
- filename: axad-ai-lessons-and-materials-api-openapi.yml
  format: yaml
  label: Axad Lessons and materials API
  slug: axad-ai-lessons-and-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-lessons-and-materials-api-openapi.yml
- filename: axad-ai-library-api-openapi.yml
  format: yaml
  label: Axad Library API
  slug: axad-ai-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-library-api-openapi.yml
- filename: axad-ai-oauth-api-openapi.yml
  format: yaml
  label: Axad OAuth API
  slug: axad-ai-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-oauth-api-openapi.yml
- filename: axad-ai-practice-api-openapi.yml
  format: yaml
  label: Axad Practice API
  slug: axad-ai-practice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-practice-api-openapi.yml
- filename: axad-ai-profile-api-openapi.yml
  format: yaml
  label: Axad Profile API
  slug: axad-ai-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-profile-api-openapi.yml
- filename: axad-ai-runbooks-api-openapi.yml
  format: yaml
  label: Axad Runbooks API
  slug: axad-ai-runbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-runbooks-api-openapi.yml
- filename: axad-ai-speech-and-pictures-api-openapi.yml
  format: yaml
  label: Axad Speech and pictures API
  slug: axad-ai-speech-and-pictures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-speech-and-pictures-api-openapi.yml
authorization_urls:
- https://axad.ai/oauth/authorize
description: ''
docs: https://axad.ai/developers
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Axad Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Axad publishes 3 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Axad API on a user''s behalf.


  Tokens are issued from https://axad.ai/v1/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Axad
provider_slug: axad-ai
schemes:
- description: 'OAuth 2.1, PKCE S256; public clients, or private_key_jwt for a client named by a metadata document. Metadata: https://axad.ai/.well-known/oauth-authorization-server (RFC 8414).'
  flows:
  - authorizationUrl: https://axad.ai/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://axad.ai/v1/oauth/token
  name: oauth2
  source: openapi/axad-ai-openapi.yml
scope_count: 3
scope_names:
- axad
- openid
- email
scopes:
- description: Everything the learner's Axad account can do.
  flows:
  - authorizationCode
  scope: axad
- description: OpenID Connect sign-in (listed in scopes_supported of the authorization server and protected resource metadata).
  flows: []
  scope: openid
- description: The learner's email address (listed in scopes_supported).
  flows: []
  scope: email
slug: axad-ai-scopes
source_filename: axad-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://axad.ai/developers\n- https://axad.ai/.well-known/oauth-authorization-server\nschemes:\n- name: oauth2\n  source: openapi/axad-ai-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://axad.ai/oauth/authorize\n    tokenUrl: https://axad.ai/v1/oauth/token\n  description: 'OAuth 2.1, PKCE S256; public clients, or private_key_jwt for a client named by a metadata document. Metadata: https://axad.ai/.well-known/oauth-authorization-server (RFC 8414).'\nscopes:\n- scope: axad\n  description: Everything the learner's Axad account can do.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/axad-ai-openapi.yml\n- scope: openid\n  description: OpenID Connect sign-in (listed in scopes_supported of the authorization server and protected resource metadata).\n  sources:\n  - https://axad.ai/.well-known/oauth-authorization-server\n- scope: email\n  description: The learner's email address (listed\
  \ in scopes_supported).\n  sources:\n  - https://axad.ai/.well-known/oauth-authorization-server\ndocs: https://axad.ai/developers\n"
source_yaml_url: https://artifacts.apis.io/axad-ai/scopes/axad-ai-scopes.yml
summary_line: 3 scopes · authorizationCode
tags:
- Company
- Language Learning
- Education
- AI Tutor
- MCP
- Flashcards
- Dutch
- Exam Preparation
- OAuth 2.1
token_bound: false
token_urls:
- https://axad.ai/v1/oauth/token
---
