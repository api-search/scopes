---
api_specs:
- filename: sentrydock-com-account-api-openapi.yml
  format: yaml
  label: SentryDock Account API
  slug: sentrydock-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-account-api-openapi.yml
- filename: sentrydock-com-alerts-api-openapi.yml
  format: yaml
  label: SentryDock Alerts API
  slug: sentrydock-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-alerts-api-openapi.yml
- filename: sentrydock-com-api-docs-md-api-openapi.yml
  format: yaml
  label: SentryDock Api Docs.md API
  slug: sentrydock-com-api-docs-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-api-docs-md-api-openapi.yml
- filename: sentrydock-com-delivery-api-openapi.yml
  format: yaml
  label: SentryDock Delivery API
  slug: sentrydock-com-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-delivery-api-openapi.yml
- filename: sentrydock-com-mcp-api-openapi.yml
  format: yaml
  label: SentryDock MCP API
  slug: sentrydock-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-mcp-api-openapi.yml
- filename: sentrydock-com-monitors-api-openapi.yml
  format: yaml
  label: SentryDock Monitors API
  slug: sentrydock-com-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-monitors-api-openapi.yml
- filename: sentrydock-com-news-api-openapi.yml
  format: yaml
  label: SentryDock News API
  slug: sentrydock-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-news-api-openapi.yml
- filename: sentrydock-com-usage-api-openapi.yml
  format: yaml
  label: SentryDock Usage API
  slug: sentrydock-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-usage-api-openapi.yml
- filename: sentrydock-com-well-known-api-openapi.yml
  format: yaml
  label: SentryDock .well Known API
  slug: sentrydock-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-well-known-api-openapi.yml
authorization_urls:
- https://ijreawnnhfsewublnhlc.supabase.co/auth/v1/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: SentryDock Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'SentryDock publishes 4 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the SentryDock API on a user''s behalf.


  Tokens are issued from https://ijreawnnhfsewublnhlc.supabase.co/auth/v1/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: SentryDock
provider_slug: sentrydock-com
schemes:
- flows:
  - authorizationUrl: https://ijreawnnhfsewublnhlc.supabase.co/auth/v1/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://ijreawnnhfsewublnhlc.supabase.co/auth/v1/oauth/token
  name: agentOAuth
  source: openapi/sentrydock-com-openapi.json
scope_count: 4
scope_names:
- email
- offline_access
- openid
- profile
scopes:
- description: Email address
  flows:
  - authorizationCode
  scope: email
- description: Refresh access
  flows:
  - authorizationCode
  scope: offline_access
- description: Account identity
  flows:
  - authorizationCode
  scope: openid
- description: Profile
  flows:
  - authorizationCode
  scope: profile
slug: sentrydock-com-scopes
source_filename: sentrydock-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/sentrydock-com-openapi.json\nschemes:\n- name: agentOAuth\n  source: openapi/sentrydock-com-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://ijreawnnhfsewublnhlc.supabase.co/auth/v1/oauth/authorize\n    tokenUrl: https://ijreawnnhfsewublnhlc.supabase.co/auth/v1/oauth/token\nscopes:\n- scope: email\n  description: Email address\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/sentrydock-com-openapi.json\n- scope: offline_access\n  description: Refresh access\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/sentrydock-com-openapi.json\n- scope: openid\n  description: Account identity\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/sentrydock-com-openapi.json\n- scope: profile\n  description: Profile\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/sentrydock-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/sentrydock-com/scopes/sentrydock-com-scopes.yml
summary_line: 4 scopes · authorizationCode
tags:
- Monitoring
- Alerts
- News
- Multilingual
token_bound: false
token_urls:
- https://ijreawnnhfsewublnhlc.supabase.co/auth/v1/oauth/token
---
