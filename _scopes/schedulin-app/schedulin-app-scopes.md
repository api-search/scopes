---
api_specs:
- filename: schedulin-app-analytics-api-openapi.yml
  format: yaml
  label: Schedulin Analytics API
  slug: schedulin-app-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-analytics-api-openapi.yml
- filename: schedulin-app-client-profiles-api-openapi.yml
  format: yaml
  label: Schedulin Client Profiles API
  slug: schedulin-app-client-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-client-profiles-api-openapi.yml
- filename: schedulin-app-ideas-api-openapi.yml
  format: yaml
  label: Schedulin Ideas API
  slug: schedulin-app-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-ideas-api-openapi.yml
- filename: schedulin-app-media-api-openapi.yml
  format: yaml
  label: Schedulin Media API
  slug: schedulin-app-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-media-api-openapi.yml
- filename: schedulin-app-platforms-api-openapi.yml
  format: yaml
  label: Schedulin Platforms API
  slug: schedulin-app-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-platforms-api-openapi.yml
- filename: schedulin-app-posts-api-openapi.yml
  format: yaml
  label: Schedulin Posts API
  slug: schedulin-app-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-posts-api-openapi.yml
- filename: schedulin-app-social-accounts-api-openapi.yml
  format: yaml
  label: Schedulin Social Accounts API
  slug: schedulin-app-social-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-social-accounts-api-openapi.yml
- filename: schedulin-app-studio-api-openapi.yml
  format: yaml
  label: Schedulin Studio API
  slug: schedulin-app-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-studio-api-openapi.yml
- filename: schedulin-app-tags-api-openapi.yml
  format: yaml
  label: Schedulin Tags API
  slug: schedulin-app-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-tags-api-openapi.yml
- filename: schedulin-app-webhooks-api-openapi.yml
  format: yaml
  label: Schedulin Webhooks API
  slug: schedulin-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-webhooks-api-openapi.yml
- filename: schedulin-app-workspace-api-openapi.yml
  format: yaml
  label: Schedulin Workspace API
  slug: schedulin-app-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-workspace-api-openapi.yml
authorization_urls:
- https://api.schedulin.app/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Schedulin Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Schedulin publishes 15 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Schedulin API on a user''s behalf.


  Tokens are issued from https://api.schedulin.app/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Schedulin
provider_slug: schedulin-app
schemes:
- description: OAuth2 authorization code flow (PKCE supported). Each operation lists the scope it requires.
  flows:
  - authorizationUrl: https://api.schedulin.app/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.schedulin.app/oauth/token
  name: oauth2
  source: openapi/schedulin-app-openapi.json
scope_count: 15
scope_names:
- ai:read
- ai:write
- analytics:read
- channels:read
- media:read
- media:write
- org:read
- posts:read
- posts:write
- social-accounts:read
- social-accounts:write
- tags:read
- tags:write
- webhooks:read
- webhooks:write
scopes:
- description: View AI generation jobs and available voices
  flows:
  - authorizationCode
  scope: ai:read
- description: Generate AI images and videos (spends AI credits)
  flows:
  - authorizationCode
  scope: ai:write
- description: View analytics data
  flows:
  - authorizationCode
  scope: analytics:read
- description: View channels
  flows:
  - authorizationCode
  scope: channels:read
- description: View media files
  flows:
  - authorizationCode
  scope: media:read
- description: Upload and delete media files
  flows:
  - authorizationCode
  scope: media:write
- description: View organization details
  flows:
  - authorizationCode
  scope: org:read
- description: View posts and drafts
  flows:
  - authorizationCode
  scope: posts:read
- description: Create, edit, and delete posts
  flows:
  - authorizationCode
  scope: posts:write
- description: View connected social accounts
  flows:
  - authorizationCode
  scope: social-accounts:read
- description: Update and disconnect social accounts
  flows:
  - authorizationCode
  scope: social-accounts:write
- description: View tags
  flows:
  - authorizationCode
  scope: tags:read
- description: Create, edit, and delete tags
  flows:
  - authorizationCode
  scope: tags:write
- description: View webhook endpoints and delivery history
  flows:
  - authorizationCode
  scope: webhooks:read
- description: Create, edit, and delete webhook endpoints
  flows:
  - authorizationCode
  scope: webhooks:write
slug: schedulin-app-scopes
source_filename: schedulin-app-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/schedulin-app-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/schedulin-app-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.schedulin.app/oauth/authorize\n    tokenUrl: https://api.schedulin.app/oauth/token\n  description: OAuth2 authorization code flow (PKCE supported). Each operation lists the scope\n    it requires.\nscopes:\n- scope: ai:read\n  description: View AI generation jobs and available voices\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/schedulin-app-openapi.json\n- scope: ai:write\n  description: Generate AI images and videos (spends AI credits)\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/schedulin-app-openapi.json\n- scope: analytics:read\n  description: View analytics data\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/schedulin-app-openapi.json\n- scope: channels:read\n  description: View channels\n  flows:\n  - authorizationCode\n\
  \  sources:\n  - openapi/schedulin-app-openapi.json\n- scope: media:read\n  description: View media files\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/schedulin-app-openapi.json\n- scope: media:write\n  description: Upload and delete media files\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/schedulin-app-openapi.json\n- scope: org:read\n  description: View organization details\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/schedulin-app-openapi.json\n- scope: posts:read\n  description: View posts and drafts\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/schedulin-app-openapi.json\n- scope: posts:write\n  description: Create, edit, and delete posts\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/schedulin-app-openapi.json\n- scope: social-accounts:read\n  description: View connected social accounts\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/schedulin-app-openapi.json\n- scope: social-accounts:write\n  description: Update\
  \ and disconnect social accounts\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/schedulin-app-openapi.json\n- scope: tags:read\n  description: View tags\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/schedulin-app-openapi.json\n- scope: tags:write\n  description: Create, edit, and delete tags\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/schedulin-app-openapi.json\n- scope: webhooks:read\n  description: View webhook endpoints and delivery history\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/schedulin-app-openapi.json\n- scope: webhooks:write\n  description: Create, edit, and delete webhook endpoints\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/schedulin-app-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/schedulin-app/scopes/schedulin-app-scopes.yml
summary_line: 15 scopes · authorizationCode
tags:
- Social Media Scheduling
- AI Assistant
- REST API
- Analytics
token_bound: false
token_urls:
- https://api.schedulin.app/oauth/token
---
