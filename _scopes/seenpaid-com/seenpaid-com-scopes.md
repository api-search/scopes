---
api_specs:
- filename: seenpaid-com-accounts-api-openapi.yml
  format: yaml
  label: Seenpaid Accounts API
  slug: seenpaid-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-accounts-api-openapi.yml
- filename: seenpaid-com-analytics-api-openapi.yml
  format: yaml
  label: Seenpaid Analytics API
  slug: seenpaid-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-analytics-api-openapi.yml
- filename: seenpaid-com-api-keys-api-openapi.yml
  format: yaml
  label: Seenpaid Api Keys API
  slug: seenpaid-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-api-keys-api-openapi.yml
- filename: seenpaid-com-autopilot-api-openapi.yml
  format: yaml
  label: Seenpaid Autopilot API
  slug: seenpaid-com-autopilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-autopilot-api-openapi.yml
- filename: seenpaid-com-billing-api-openapi.yml
  format: yaml
  label: Seenpaid Billing API
  slug: seenpaid-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-billing-api-openapi.yml
- filename: seenpaid-com-bio-api-openapi.yml
  format: yaml
  label: Seenpaid Bio API
  slug: seenpaid-com-bio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-bio-api-openapi.yml
- filename: seenpaid-com-experiments-api-openapi.yml
  format: yaml
  label: Seenpaid Experiments API
  slug: seenpaid-com-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-experiments-api-openapi.yml
- filename: seenpaid-com-health-api-openapi.yml
  format: yaml
  label: Seenpaid Health API
  slug: seenpaid-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-health-api-openapi.yml
- filename: seenpaid-com-insights-api-openapi.yml
  format: yaml
  label: Seenpaid Insights API
  slug: seenpaid-com-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-insights-api-openapi.yml
- filename: seenpaid-com-media-api-openapi.yml
  format: yaml
  label: Seenpaid Media API
  slug: seenpaid-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-media-api-openapi.yml
- filename: seenpaid-com-notifications-api-openapi.yml
  format: yaml
  label: Seenpaid Notifications API
  slug: seenpaid-com-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-notifications-api-openapi.yml
- filename: seenpaid-com-posts-api-openapi.yml
  format: yaml
  label: Seenpaid Posts API
  slug: seenpaid-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-posts-api-openapi.yml
- filename: seenpaid-com-proof-api-openapi.yml
  format: yaml
  label: Seenpaid Proof API
  slug: seenpaid-com-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-proof-api-openapi.yml
- filename: seenpaid-com-recycle-api-openapi.yml
  format: yaml
  label: Seenpaid Recycle API
  slug: seenpaid-com-recycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-recycle-api-openapi.yml
- filename: seenpaid-com-referrals-api-openapi.yml
  format: yaml
  label: Seenpaid Referrals API
  slug: seenpaid-com-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-referrals-api-openapi.yml
- filename: seenpaid-com-revenue-api-openapi.yml
  format: yaml
  label: Seenpaid Revenue API
  slug: seenpaid-com-revenue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-revenue-api-openapi.yml
- filename: seenpaid-com-revenue-connectors-api-openapi.yml
  format: yaml
  label: Seenpaid Revenue Connectors API
  slug: seenpaid-com-revenue-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-revenue-connectors-api-openapi.yml
- filename: seenpaid-com-stats-api-openapi.yml
  format: yaml
  label: Seenpaid Stats API
  slug: seenpaid-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-stats-api-openapi.yml
- filename: seenpaid-com-stripe-connect-api-openapi.yml
  format: yaml
  label: Seenpaid Stripe Connect API
  slug: seenpaid-com-stripe-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-stripe-connect-api-openapi.yml
authorization_urls:
- https://api.seenpaid.com/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Seenpaid Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Seenpaid publishes 9 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Seenpaid API on a user''s behalf.


  Tokens are issued from https://api.seenpaid.com/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Seenpaid
provider_slug: seenpaid-com
schemes:
- description: 'OAuth 2.1 authorization-code flow with PKCE, for clients that can''t send a static bearer header (e.g. the claude.ai web MCP connector). Consent happens in the seenpaid dashboard; the minted access token (`spa_...`) resolves to the same org context as an API key. Discovery: GET /.well-known/oauth-protected-resource (RFC 9728) and GET /.well-known/oauth-authorization-server.'
  flows:
  - authorizationUrl: https://api.seenpaid.com/authorize
    flow: authorizationCode
    tokenUrl: https://api.seenpaid.com/token
  name: OAuth2
  source: openapi/openapi.json
- description: 'OAuth 2.1 authorization-code flow with PKCE, for clients that can''t send a static bearer header (e.g. the claude.ai web MCP connector). Consent happens in the seenpaid dashboard; the minted access token (`spa_...`) resolves to the same org context as an API key. Discovery: GET /.well-known/oauth-protected-resource (RFC 9728) and GET /.well-known/oauth-authorization-server.'
  flows:
  - authorizationUrl: https://api.seenpaid.com/authorize
    flow: authorizationCode
    tokenUrl: https://api.seenpaid.com/token
  name: OAuth2
  source: openapi/seenpaid-com-openapi.json
scope_count: 9
scope_names:
- accounts:delete
- accounts:read
- accounts:write
- mcp
- org:billing
- org:manage_members
- posts:delete
- posts:read
- posts:write
scopes:
- description: Disconnect a social account.
  flows:
  - authorizationCode
  scope: accounts:delete
- description: List connected social accounts and revenue-connector connections.
  flows:
  - authorizationCode
  scope: accounts:read
- description: Connect a new social account or revenue connector.
  flows:
  - authorizationCode
  scope: accounts:write
- description: Full access to the org's seenpaid workspace (superset scope — currently the only scope actually enforced at the token layer; the granular scopes below are declared for forward compatibility with per-scope OAuth clients and mirror the REST API's real RBAC permissions).
  flows:
  - authorizationCode
  scope: mcp
- description: Manage subscription, Stripe Connect, and billing portal access.
  flows:
  - authorizationCode
  scope: org:billing
- description: Manage organization membership and roles.
  flows:
  - authorizationCode
  scope: org:manage_members
- description: Permanently delete a post.
  flows:
  - authorizationCode
  scope: posts:delete
- description: Read posts, analytics, revenue, insights, notifications, autopilot, experiments and recycle state.
  flows:
  - authorizationCode
  scope: posts:read
- description: Create, edit, or generate posts, media, autopilot config, experiments and recycle rules.
  flows:
  - authorizationCode
  scope: posts:write
slug: seenpaid-com-scopes
source_filename: seenpaid-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/openapi.json, openapi/seenpaid-com-openapi.json\nschemes:\n- name: OAuth2\n  source: openapi/openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.seenpaid.com/authorize\n    tokenUrl: https://api.seenpaid.com/token\n  description: 'OAuth 2.1 authorization-code flow with PKCE, for clients that can''t send a\n    static bearer header (e.g. the claude.ai web MCP connector). Consent happens in the seenpaid\n    dashboard; the minted access token (`spa_...`) resolves to the same org context as an API\n    key. Discovery: GET /.well-known/oauth-protected-resource (RFC 9728) and GET /.well-known/oauth-authorization-server.'\n- name: OAuth2\n  source: openapi/seenpaid-com-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.seenpaid.com/authorize\n    tokenUrl: https://api.seenpaid.com/token\n  description: 'OAuth 2.1 authorization-code flow with PKCE, for clients\
  \ that can''t send a\n    static bearer header (e.g. the claude.ai web MCP connector). Consent happens in the seenpaid\n    dashboard; the minted access token (`spa_...`) resolves to the same org context as an API\n    key. Discovery: GET /.well-known/oauth-protected-resource (RFC 9728) and GET /.well-known/oauth-authorization-server.'\nscopes:\n- scope: accounts:delete\n  description: Disconnect a social account.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/openapi.json\n  - openapi/seenpaid-com-openapi.json\n- scope: accounts:read\n  description: List connected social accounts and revenue-connector connections.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/openapi.json\n  - openapi/seenpaid-com-openapi.json\n- scope: accounts:write\n  description: Connect a new social account or revenue connector.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/openapi.json\n  - openapi/seenpaid-com-openapi.json\n- scope: mcp\n  description: Full access to the org's\
  \ seenpaid workspace (superset scope — currently the only\n    scope actually enforced at the token layer; the granular scopes below are declared for forward\n    compatibility with per-scope OAuth clients and mirror the REST API's real RBAC permissions).\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/openapi.json\n  - openapi/seenpaid-com-openapi.json\n- scope: org:billing\n  description: Manage subscription, Stripe Connect, and billing portal access.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/openapi.json\n  - openapi/seenpaid-com-openapi.json\n- scope: org:manage_members\n  description: Manage organization membership and roles.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/openapi.json\n  - openapi/seenpaid-com-openapi.json\n- scope: posts:delete\n  description: Permanently delete a post.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/openapi.json\n  - openapi/seenpaid-com-openapi.json\n- scope: posts:read\n  description: Read posts,\
  \ analytics, revenue, insights, notifications, autopilot, experiments\n    and recycle state.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/openapi.json\n  - openapi/seenpaid-com-openapi.json\n- scope: posts:write\n  description: Create, edit, or generate posts, media, autopilot config, experiments and recycle\n    rules.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/openapi.json\n  - openapi/seenpaid-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/seenpaid-com/scopes/seenpaid-com-scopes.yml
summary_line: 9 scopes · authorizationCode
tags:
- Social Media
- Scheduler
- AI Integration
- Marketing
- Automation
token_bound: false
token_urls:
- https://api.seenpaid.com/token
---
