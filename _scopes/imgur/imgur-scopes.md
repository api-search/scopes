---
api_specs:
- filename: imgur-account-api-openapi.yml
  format: yaml
  label: Imgur Account API
  slug: imgur-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-account-api-openapi.yml
- filename: imgur-album-api-openapi.yml
  format: yaml
  label: Imgur Album API
  slug: imgur-album-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-album-api-openapi.yml
- filename: imgur-auth-api-openapi.yml
  format: yaml
  label: Imgur Auth API
  slug: imgur-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-auth-api-openapi.yml
- filename: imgur-comment-api-openapi.yml
  format: yaml
  label: Imgur Comment API
  slug: imgur-comment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-comment-api-openapi.yml
- filename: imgur-gallery-api-openapi.yml
  format: yaml
  label: Imgur Gallery API
  slug: imgur-gallery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-gallery-api-openapi.yml
- filename: imgur-image-api-openapi.yml
  format: yaml
  label: Imgur Image API
  slug: imgur-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-image-api-openapi.yml
- filename: imgur-memegen-api-openapi.yml
  format: yaml
  label: Imgur Memegen API
  slug: imgur-memegen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-memegen-api-openapi.yml
- filename: imgur-notification-api-openapi.yml
  format: yaml
  label: Imgur Notification API
  slug: imgur-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-notification-api-openapi.yml
- filename: imgur-tags-api-openapi.yml
  format: yaml
  label: Imgur Tags API
  slug: imgur-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-tags-api-openapi.yml
- filename: imgur-topic-api-openapi.yml
  format: yaml
  label: Imgur Topic API
  slug: imgur-topic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgur/openapi/imgur-topic-api-openapi.yml
authorization_urls:
- https://api.imgur.com/oauth2/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: none
name: Imgur Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Imgur uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://api.imgur.com/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Imgur
provider_slug: imgur
schemes:
- description: Per-user OAuth2 authorization.
  flows:
  - authorizationUrl: https://api.imgur.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://api.imgur.com/oauth2/token
  name: OAuth2
  source: openapi/imgur-account-api-openapi.yml
- description: Per-user OAuth2 authorization.
  flows:
  - authorizationUrl: https://api.imgur.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://api.imgur.com/oauth2/token
  name: OAuth2
  source: openapi/imgur-album-api-openapi.yml
- description: Per-user OAuth2 authorization.
  flows:
  - authorizationUrl: https://api.imgur.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://api.imgur.com/oauth2/token
  name: OAuth2
  source: openapi/imgur-auth-api-openapi.yml
- description: Per-user OAuth2 authorization.
  flows:
  - authorizationUrl: https://api.imgur.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://api.imgur.com/oauth2/token
  name: OAuth2
  source: openapi/imgur-comment-api-openapi.yml
- description: Per-user OAuth2 authorization.
  flows:
  - authorizationUrl: https://api.imgur.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://api.imgur.com/oauth2/token
  name: OAuth2
  source: openapi/imgur-gallery-api-openapi.yml
- description: Per-user OAuth2 authorization.
  flows:
  - authorizationUrl: https://api.imgur.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://api.imgur.com/oauth2/token
  name: OAuth2
  source: openapi/imgur-image-api-openapi.yml
- description: Per-user OAuth2 authorization.
  flows:
  - authorizationUrl: https://api.imgur.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://api.imgur.com/oauth2/token
  name: OAuth2
  source: openapi/imgur-memegen-api-openapi.yml
- description: Per-user OAuth2 authorization.
  flows:
  - authorizationUrl: https://api.imgur.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://api.imgur.com/oauth2/token
  name: OAuth2
  source: openapi/imgur-notification-api-openapi.yml
- description: Per-user OAuth2 authorization.
  flows:
  - authorizationUrl: https://api.imgur.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://api.imgur.com/oauth2/token
  name: OAuth2
  source: openapi/imgur-tags-api-openapi.yml
- description: Per-user OAuth2 authorization.
  flows:
  - authorizationUrl: https://api.imgur.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://api.imgur.com/oauth2/token
  name: OAuth2
  source: openapi/imgur-topic-api-openapi.yml
scope_count: 0
scope_names: []
scopes: []
slug: imgur-scopes
source_filename: imgur-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: none\nsource: openapi/imgur-account-api-openapi.yml, openapi/imgur-album-api-openapi.yml, openapi/imgur-auth-api-openapi.yml,\n  openapi/imgur-comment-api-openapi.yml, openapi/imgur-gallery-api-openapi.yml, openapi/imgur-image-api-openapi.yml,\n  openapi/imgur-memegen-api-openapi.yml, openapi/imgur-notification-api-openapi.yml, openapi/imgur-tags-api-openapi.yml,\n  openapi/imgur-topic-api-openapi.yml\nschemes:\n- name: OAuth2\n  source: openapi/imgur-account-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.imgur.com/oauth2/authorize\n    tokenUrl: https://api.imgur.com/oauth2/token\n  description: Per-user OAuth2 authorization.\n- name: OAuth2\n  source: openapi/imgur-album-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.imgur.com/oauth2/authorize\n    tokenUrl: https://api.imgur.com/oauth2/token\n  description: Per-user OAuth2 authorization.\n- name: OAuth2\n\
  \  source: openapi/imgur-auth-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.imgur.com/oauth2/authorize\n    tokenUrl: https://api.imgur.com/oauth2/token\n  description: Per-user OAuth2 authorization.\n- name: OAuth2\n  source: openapi/imgur-comment-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.imgur.com/oauth2/authorize\n    tokenUrl: https://api.imgur.com/oauth2/token\n  description: Per-user OAuth2 authorization.\n- name: OAuth2\n  source: openapi/imgur-gallery-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.imgur.com/oauth2/authorize\n    tokenUrl: https://api.imgur.com/oauth2/token\n  description: Per-user OAuth2 authorization.\n- name: OAuth2\n  source: openapi/imgur-image-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.imgur.com/oauth2/authorize\n    tokenUrl: https://api.imgur.com/oauth2/token\n  description:\
  \ Per-user OAuth2 authorization.\n- name: OAuth2\n  source: openapi/imgur-memegen-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.imgur.com/oauth2/authorize\n    tokenUrl: https://api.imgur.com/oauth2/token\n  description: Per-user OAuth2 authorization.\n- name: OAuth2\n  source: openapi/imgur-notification-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.imgur.com/oauth2/authorize\n    tokenUrl: https://api.imgur.com/oauth2/token\n  description: Per-user OAuth2 authorization.\n- name: OAuth2\n  source: openapi/imgur-tags-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.imgur.com/oauth2/authorize\n    tokenUrl: https://api.imgur.com/oauth2/token\n  description: Per-user OAuth2 authorization.\n- name: OAuth2\n  source: openapi/imgur-topic-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.imgur.com/oauth2/authorize\n    tokenUrl:\
  \ https://api.imgur.com/oauth2/token\n  description: Per-user OAuth2 authorization.\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/imgur/scopes/imgur-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Photography
- Image
- Image Hosting
- Albums
- Gallery
- Social
- Memes
- Content Sharing
- Public APIs
token_bound: false
token_urls:
- https://api.imgur.com/oauth2/token
---
