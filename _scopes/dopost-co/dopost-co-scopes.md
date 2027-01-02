---
api_specs:
- filename: dopost-co-social-accounts-api-openapi.yml
  format: yaml
  label: dopost Social Accounts API
  slug: dopost-co-social-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-social-accounts-api-openapi.yml
- filename: dopost-co-analytics-api-openapi.yml
  format: yaml
  label: dopost Analytics API
  slug: dopost-co-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-analytics-api-openapi.yml
- filename: dopost-co-automations-api-openapi.yml
  format: yaml
  label: dopost Automations API
  slug: dopost-co-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-automations-api-openapi.yml
- filename: dopost-co-bio-page-api-openapi.yml
  format: yaml
  label: dopost Bio page API
  slug: dopost-co-bio-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-bio-page-api-openapi.yml
- filename: dopost-co-media-api-openapi.yml
  format: yaml
  label: dopost Media API
  slug: dopost-co-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-media-api-openapi.yml
- filename: dopost-co-posts-api-openapi.yml
  format: yaml
  label: dopost Posts API
  slug: dopost-co-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-posts-api-openapi.yml
- filename: dopost-co-public-downloads-api-openapi.yml
  format: yaml
  label: dopost Public downloads API
  slug: dopost-co-public-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-public-downloads-api-openapi.yml
- filename: dopost-co-recurring-posts-api-openapi.yml
  format: yaml
  label: dopost Recurring posts API
  slug: dopost-co-recurring-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-recurring-posts-api-openapi.yml
- filename: dopost-co-workspaces-api-openapi.yml
  format: yaml
  label: dopost Workspaces API
  slug: dopost-co-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-workspaces-api-openapi.yml
authorization_urls:
- https://dopost.co/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: dopost Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'dopost publishes 16 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the dopost API on a user''s behalf.


  Tokens are issued from https://dopost.co/api/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: dopost
provider_slug: dopost-co
schemes:
- description: OAuth 2.0 authorization code flow with PKCE (S256) and dynamic client registration. Send the access token in the x-api-key header.
  flows:
  - authorizationUrl: https://dopost.co/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://dopost.co/api/oauth/token
  name: oauth2
  source: openapi/dopost-co-openapi.json
scope_count: 16
scope_names:
- analytics:read
- automations:read
- automations:write
- bio:read
- bio:write
- media:delete
- media:list
- media:read
- media:upload
- offline_access
- posts:create
- posts:delete
- posts:read
- posts:reschedule
- social:accounts
- social:limits
scopes:
- description: Read account, post, content insight, and aggregated audience analytics
  flows:
  - authorizationCode
  scope: analytics:read
- description: Read automation templates, eligible accounts and posts, rules, and activity summaries.
  flows:
  - authorizationCode
  scope: automations:read
- description: Create and edit draft rules, activate them, and pause automated replies.
  flows:
  - authorizationCode
  scope: automations:write
- description: Read Bio page settings, variants, and aggregate analytics.
  flows:
  - authorizationCode
  scope: bio:read
- description: Edit and activate Bio variants, manage images, and publish or unpublish the existing link.
  flows:
  - authorizationCode
  scope: bio:write
- description: Permanently delete an uploaded media file
  flows:
  - authorizationCode
  scope: media:delete
- description: List all media files in the workspace
  flows:
  - authorizationCode
  scope: media:list
- description: Get details of an uploaded media file
  flows:
  - authorizationCode
  scope: media:read
- description: Get a presigned URL to upload a media file
  flows:
  - authorizationCode
  scope: media:upload
- description: Issue a refresh token.
  flows:
  - authorizationCode
  scope: offline_access
- description: Save drafts, publish or schedule posts for one or several accounts, reply, create a thread, manage saved X Communities, or create and update recurring post series
  flows:
  - authorizationCode
  scope: posts:create
- description: Permanently delete a post and cancel its schedule (not valid for published posts)
  flows:
  - authorizationCode
  scope: posts:delete
- description: List posts and recurring series or get details of a specific post
  flows:
  - authorizationCode
  scope: posts:read
- description: Change the scheduled date of a pending post
  flows:
  - authorizationCode
  scope: posts:reschedule
- description: List connected social accounts and their saved X Communities
  flows:
  - authorizationCode
  scope: social:accounts
- description: Get character and media limits for a social platform
  flows:
  - authorizationCode
  scope: social:limits
slug: dopost-co-scopes
source_filename: dopost-co-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: derived\nsource: openapi/dopost-co-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/dopost-co-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://dopost.co/oauth/authorize\n    tokenUrl: https://dopost.co/api/oauth/token\n  description: OAuth 2.0 authorization code flow with PKCE (S256) and dynamic client registration.\n    Send the access token in the x-api-key header.\nscopes:\n- scope: analytics:read\n  description: Read account, post, content insight, and aggregated audience analytics\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/dopost-co-openapi.json\n- scope: automations:read\n  description: Read automation templates, eligible accounts and posts, rules, and activity summaries.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/dopost-co-openapi.json\n- scope: automations:write\n  description: Create and edit draft rules, activate them, and pause automated replies.\n  flows:\n\
  \  - authorizationCode\n  sources:\n  - openapi/dopost-co-openapi.json\n- scope: bio:read\n  description: Read Bio page settings, variants, and aggregate analytics.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/dopost-co-openapi.json\n- scope: bio:write\n  description: Edit and activate Bio variants, manage images, and publish or unpublish the existing\n    link.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/dopost-co-openapi.json\n- scope: media:delete\n  description: Permanently delete an uploaded media file\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/dopost-co-openapi.json\n- scope: media:list\n  description: List all media files in the workspace\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/dopost-co-openapi.json\n- scope: media:read\n  description: Get details of an uploaded media file\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/dopost-co-openapi.json\n- scope: media:upload\n  description: Get a presigned URL to upload\
  \ a media file\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/dopost-co-openapi.json\n- scope: offline_access\n  description: Issue a refresh token.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/dopost-co-openapi.json\n- scope: posts:create\n  description: Save drafts, publish or schedule posts for one or several accounts, reply, create\n    a thread, manage saved X Communities, or create and update recurring post series\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/dopost-co-openapi.json\n- scope: posts:delete\n  description: Permanently delete a post and cancel its schedule (not valid for published posts)\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/dopost-co-openapi.json\n- scope: posts:read\n  description: List posts and recurring series or get details of a specific post\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/dopost-co-openapi.json\n- scope: posts:reschedule\n  description: Change the scheduled date of a pending post\n\
  \  flows:\n  - authorizationCode\n  sources:\n  - openapi/dopost-co-openapi.json\n- scope: social:accounts\n  description: List connected social accounts and their saved X Communities\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/dopost-co-openapi.json\n- scope: social:limits\n  description: Get character and media limits for a social platform\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/dopost-co-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/dopost-co/scopes/dopost-co-scopes.yml
summary_line: 16 scopes · authorizationCode
tags:
- Social Media
- Scheduling
- Publishing
- Instagram
- Facebook
- TikTok
- Pinterest
- X / Twitter
- YouTube
- Content Management
- REST
token_bound: false
token_urls:
- https://dopost.co/api/oauth/token
---
