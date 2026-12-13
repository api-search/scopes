---
api_specs:
- filename: supabird-io-account-api-openapi.yml
  format: yaml
  label: SupaBird Account API
  slug: supabird-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-account-api-openapi.yml
- filename: supabird-io-analytics-api-openapi.yml
  format: yaml
  label: SupaBird Analytics API
  slug: supabird-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-analytics-api-openapi.yml
- filename: supabird-io-ideas-api-openapi.yml
  format: yaml
  label: SupaBird Ideas API
  slug: supabird-io-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-ideas-api-openapi.yml
- filename: supabird-io-library-api-openapi.yml
  format: yaml
  label: SupaBird Library API
  slug: supabird-io-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-library-api-openapi.yml
- filename: supabird-io-media-api-openapi.yml
  format: yaml
  label: SupaBird Media API
  slug: supabird-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-media-api-openapi.yml
- filename: supabird-io-posting-slots-api-openapi.yml
  format: yaml
  label: SupaBird Posting slots API
  slug: supabird-io-posting-slots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-posting-slots-api-openapi.yml
- filename: supabird-io-posts-api-openapi.yml
  format: yaml
  label: SupaBird Posts API
  slug: supabird-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-posts-api-openapi.yml
authorization_urls:
- https://api.supabird.io/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: SupaBird Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'SupaBird publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the SupaBird API on a user''s behalf.


  Tokens are issued from https://api.supabird.io/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: SupaBird
provider_slug: supabird-io
schemes:
- description: Connect SupaBird, for apps we registered. Confidential client (client_secret); PKCE (S256) supported.
  flows:
  - authorizationUrl: https://api.supabird.io/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.supabird.io/oauth/token
  name: oauth2
  source: openapi/supabird-io-openapi.yml
scope_count: 1
scope_names:
- supabird
scopes:
- description: Schedule posts, save and read drafts, and read ideas, analytics and posting slots.
  flows:
  - authorizationCode
  scope: supabird
slug: supabird-io-scopes
source_filename: supabird-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: derived\nsource: openapi/supabird-io-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/supabird-io-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.supabird.io/oauth/authorize\n    tokenUrl: https://api.supabird.io/oauth/token\n  description: Connect SupaBird, for apps we registered. Confidential client (client_secret);\n    PKCE (S256) supported.\nscopes:\n- scope: supabird\n  description: Schedule posts, save and read drafts, and read ideas, analytics and posting slots.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/supabird-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/supabird-io/scopes/supabird-io-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Company
- Social Media
- Artificial Intelligence
- Marketing
- Content Generation
token_bound: false
token_urls:
- https://api.supabird.io/oauth/token
---
