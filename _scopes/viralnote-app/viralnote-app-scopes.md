---
api_specs:
- filename: viralnote-app-accounts-api-openapi.yml
  format: yaml
  label: ViralNote Accounts API
  slug: viralnote-app-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-accounts-api-openapi.yml
- filename: viralnote-app-ai-visibility-api-openapi.yml
  format: yaml
  label: ViralNote AI Visibility API
  slug: viralnote-app-ai-visibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-ai-visibility-api-openapi.yml
- filename: viralnote-app-analytics-api-openapi.yml
  format: yaml
  label: ViralNote Analytics API
  slug: viralnote-app-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-analytics-api-openapi.yml
- filename: viralnote-app-api-keys-api-openapi.yml
  format: yaml
  label: ViralNote API keys API
  slug: viralnote-app-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-api-keys-api-openapi.yml
- filename: viralnote-app-billing-api-openapi.yml
  format: yaml
  label: ViralNote Billing API
  slug: viralnote-app-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-billing-api-openapi.yml
- filename: viralnote-app-brands-api-openapi.yml
  format: yaml
  label: ViralNote Brands API
  slug: viralnote-app-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-brands-api-openapi.yml
- filename: viralnote-app-comments-api-openapi.yml
  format: yaml
  label: ViralNote Comments API
  slug: viralnote-app-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-comments-api-openapi.yml
- filename: viralnote-app-credits-api-openapi.yml
  format: yaml
  label: ViralNote Credits API
  slug: viralnote-app-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-credits-api-openapi.yml
- filename: viralnote-app-generate-api-openapi.yml
  format: yaml
  label: ViralNote Generate API
  slug: viralnote-app-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-generate-api-openapi.yml
- filename: viralnote-app-media-api-openapi.yml
  format: yaml
  label: ViralNote Media API
  slug: viralnote-app-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-media-api-openapi.yml
- filename: viralnote-app-posts-api-openapi.yml
  format: yaml
  label: ViralNote Posts API
  slug: viralnote-app-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-posts-api-openapi.yml
- filename: viralnote-app-products-api-openapi.yml
  format: yaml
  label: ViralNote Products API
  slug: viralnote-app-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-products-api-openapi.yml
- filename: viralnote-app-social-accounts-api-openapi.yml
  format: yaml
  label: ViralNote Social Accounts API
  slug: viralnote-app-social-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-social-accounts-api-openapi.yml
- filename: viralnote-app-system-api-openapi.yml
  format: yaml
  label: ViralNote System API
  slug: viralnote-app-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-system-api-openapi.yml
- filename: viralnote-app-webhooks-api-openapi.yml
  format: yaml
  label: ViralNote Webhooks API
  slug: viralnote-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralnote-app/openapi/viralnote-app-webhooks-api-openapi.yml
authorization_urls:
- https://dashboard.viralnote.app/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: ViralNote Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'ViralNote publishes 10 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the ViralNote API on a user''s behalf.


  Tokens are issued from https://dashboard.viralnote.app/api/mcp/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ViralNote
provider_slug: viralnote-app
schemes:
- description: OAuth 2.0 authorization code with PKCE. Dynamic client registration is open (RFC 7591) at the registration endpoint; metadata at /.well-known/oauth-authorization-server. Tokens carry the scopes granted by the user.
  flows:
  - authorizationUrl: https://dashboard.viralnote.app/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://dashboard.viralnote.app/api/mcp/oauth/token
  name: oauth2
  source: openapi/viralnote-app-openapi.json
scope_count: 10
scope_names:
- analytics:read
- comments:moderate
- comments:read
- comments:reply
- credits:read
- credits:write
- posts:publish
- posts:read
- posts:write
- webhooks:manage
scopes:
- description: Read published-post metrics, per-post metric history, and audience history. Does not grant access to drafts or comments.
  flows:
  - authorizationCode
  scope: analytics:read
- description: Hide, unhide, delete, or report comments on the connected network, and mark comments handled. Does not allow sending replies.
  flows:
  - authorizationCode
  scope: comments:moderate
- description: List synced comments, refresh the inbox from connected networks, and read saved replies.
  flows:
  - authorizationCode
  scope: comments:read
- description: Send public replies as the connected brand account, and manage saved replies and handled state.
  flows:
  - authorizationCode
  scope: comments:reply
- description: Read the account's video-processing credit balance, estimates, transaction history, and per-brand usage breakdown.
  flows:
  - authorizationCode
  scope: credits:read
- description: Spend credits on AI generation, and enable recurring credit spending such as Compass automation.
  flows:
  - authorizationCode
  scope: credits:write
- description: Publish immediately, schedule, and edit content that stays queued. Requires an eligible plan.
  flows:
  - authorizationCode
  scope: posts:publish
- description: List and read posts, drafts, schedules, publish results, media, accounts, and brands. Also satisfies analytics:read and comments:read, which were carved out of it.
  flows:
  - authorizationCode
  scope: posts:read
- description: Create and edit drafts; cancel scheduled posts; manage media, brand profile, saved replies, and content generation. Scheduling and publishing require posts:publish; replying and moderating require the comments scopes.
  flows:
  - authorizationCode
  scope: posts:write
- description: Register, update, and delete webhook subscriptions.
  flows:
  - authorizationCode
  scope: webhooks:manage
slug: viralnote-app-scopes
source_filename: viralnote-app-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/viralnote-app-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/viralnote-app-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://dashboard.viralnote.app/oauth/authorize\n    tokenUrl: https://dashboard.viralnote.app/api/mcp/oauth/token\n  description: OAuth 2.0 authorization code with PKCE. Dynamic client registration is open (RFC\n    7591) at the registration endpoint; metadata at /.well-known/oauth-authorization-server.\n    Tokens carry the scopes granted by the user.\nscopes:\n- scope: analytics:read\n  description: Read published-post metrics, per-post metric history, and audience history. Does\n    not grant access to drafts or comments.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/viralnote-app-openapi.json\n- scope: comments:moderate\n  description: Hide, unhide, delete, or report comments on the connected network, and mark comments\n    handled. Does not\
  \ allow sending replies.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/viralnote-app-openapi.json\n- scope: comments:read\n  description: List synced comments, refresh the inbox from connected networks, and read saved\n    replies.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/viralnote-app-openapi.json\n- scope: comments:reply\n  description: Send public replies as the connected brand account, and manage saved replies\n    and handled state.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/viralnote-app-openapi.json\n- scope: credits:read\n  description: Read the account's video-processing credit balance, estimates, transaction history,\n    and per-brand usage breakdown.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/viralnote-app-openapi.json\n- scope: credits:write\n  description: Spend credits on AI generation, and enable recurring credit spending such as\n    Compass automation.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/viralnote-app-openapi.json\n\
  - scope: posts:publish\n  description: Publish immediately, schedule, and edit content that stays queued. Requires an\n    eligible plan.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/viralnote-app-openapi.json\n- scope: posts:read\n  description: List and read posts, drafts, schedules, publish results, media, accounts, and\n    brands. Also satisfies analytics:read and comments:read, which were carved out of it.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/viralnote-app-openapi.json\n- scope: posts:write\n  description: Create and edit drafts; cancel scheduled posts; manage media, brand profile,\n    saved replies, and content generation. Scheduling and publishing require posts:publish;\n    replying and moderating require the comments scopes.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/viralnote-app-openapi.json\n- scope: webhooks:manage\n  description: Register, update, and delete webhook subscriptions.\n  flows:\n  - authorizationCode\n  sources:\n\
  \  - openapi/viralnote-app-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/viralnote-app/scopes/viralnote-app-scopes.yml
summary_line: 10 scopes · authorizationCode
tags:
- Artificial Intelligence
- Social Media
- Scheduler
- Marketing
- Automation
token_bound: false
token_urls:
- https://dashboard.viralnote.app/api/mcp/oauth/token
---
