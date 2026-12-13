---
api_specs:
- filename: transcribe-so-account-api-openapi.yml
  format: yaml
  label: Transcribe.so Account API
  slug: transcribe-so-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-account-api-openapi.yml
- filename: transcribe-so-clips-api-openapi.yml
  format: yaml
  label: Transcribe.so Clips API
  slug: transcribe-so-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-clips-api-openapi.yml
- filename: transcribe-so-pipelines-api-openapi.yml
  format: yaml
  label: Transcribe.so Pipelines API
  slug: transcribe-so-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-pipelines-api-openapi.yml
- filename: transcribe-so-quotes-api-openapi.yml
  format: yaml
  label: Transcribe.so Quotes API
  slug: transcribe-so-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-quotes-api-openapi.yml
- filename: transcribe-so-realtime-api-openapi.yml
  format: yaml
  label: Transcribe.so Realtime API
  slug: transcribe-so-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-realtime-api-openapi.yml
- filename: transcribe-so-transcriptions-api-openapi.yml
  format: yaml
  label: Transcribe.so Transcriptions API
  slug: transcribe-so-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-transcriptions-api-openapi.yml
- filename: transcribe-so-translations-api-openapi.yml
  format: yaml
  label: Transcribe.so Translations API
  slug: transcribe-so-translations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-translations-api-openapi.yml
- filename: transcribe-so-uploads-api-openapi.yml
  format: yaml
  label: Transcribe.so Uploads API
  slug: transcribe-so-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-uploads-api-openapi.yml
- filename: transcribe-so-webhooks-api-openapi.yml
  format: yaml
  label: Transcribe.so Webhooks API
  slug: transcribe-so-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-webhooks-api-openapi.yml
authorization_urls:
- https://transcribe.so/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Transcribe.so Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Transcribe.so publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Transcribe.so API on a user''s behalf.


  Tokens are issued from https://transcribe.so/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Transcribe.so
provider_slug: transcribe-so
schemes:
- description: 'Per-user OAuth 2.1 (authorization code + PKCE S256) for agent

    clients (ChatGPT, Claude). The resulting access token is a JWT

    sent as `Authorization: Bearer <jwt>` on every request. Server

    metadata: https://transcribe.so/.well-known/oauth-authorization-server

    (dynamic client registration supported). Webhook endpoints reject

    OAuth tokens with 403. OAuth tokens are always full access; for a

    read-only integration use a read-only API key instead.'
  flows:
  - authorizationUrl: https://transcribe.so/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://transcribe.so/oauth/token
  name: OAuth2
  source: openapi/transcribe-so-openapi.yml
scope_count: 2
scope_names:
- email
- profile
scopes:
- description: Read the account email.
  flows:
  - authorizationCode
  scope: email
- description: Read the account profile.
  flows:
  - authorizationCode
  scope: profile
slug: transcribe-so-scopes
source_filename: transcribe-so-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/transcribe-so-openapi.yml\nschemes:\n- name: OAuth2\n  source: openapi/transcribe-so-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://transcribe.so/oauth/authorize\n    tokenUrl: https://transcribe.so/oauth/token\n  description: |-\n    Per-user OAuth 2.1 (authorization code + PKCE S256) for agent\n    clients (ChatGPT, Claude). The resulting access token is a JWT\n    sent as `Authorization: Bearer <jwt>` on every request. Server\n    metadata: https://transcribe.so/.well-known/oauth-authorization-server\n    (dynamic client registration supported). Webhook endpoints reject\n    OAuth tokens with 403. OAuth tokens are always full access; for a\n    read-only integration use a read-only API key instead.\nscopes:\n- scope: email\n  description: Read the account email.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/transcribe-so-openapi.yml\n- scope: profile\n  description: Read\
  \ the account profile.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/transcribe-so-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/transcribe-so/scopes/transcribe-so-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Speech-to-Text
- Artificial Intelligence
- Transcription
- Developer Tools
token_bound: false
token_urls:
- https://transcribe.so/oauth/token
---
