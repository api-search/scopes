---
api_specs:
- filename: turepo-com-alertas-sub-api-openapi.yml
  format: yaml
  label: Tu Repo Alertas Sub API
  slug: turepo-com-alertas-sub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turepo-com/openapi/turepo-com-alertas-sub-api-openapi.yml
- filename: turepo-com-perfil-api-openapi.yml
  format: yaml
  label: Tu Repo Perfil API
  slug: turepo-com-perfil-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turepo-com/openapi/turepo-com-perfil-api-openapi.yml
- filename: turepo-com-tasas-api-openapi.yml
  format: yaml
  label: Tu Repo Tasas API
  slug: turepo-com-tasas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turepo-com/openapi/turepo-com-tasas-api-openapi.yml
authorization_urls:
- https://lheknlauezomlmjiivsb.supabase.co/auth/v1/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Tu Repo Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Tu Repo publishes 4 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Tu Repo API on a user''s behalf.


  Tokens are issued from https://lheknlauezomlmjiivsb.supabase.co/auth/v1/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Tu Repo
provider_slug: turepo-com
schemes:
- description: OAuth 2.0 Authorization Code flow (via Supabase Auth / Google) used ONLY for user-owned payment profiles and synced collections. Public rate endpoints (/api/tasas, /api/v1/tasas, /mcp) require no authentication.
  flows:
  - authorizationUrl: https://lheknlauezomlmjiivsb.supabase.co/auth/v1/authorize
    flow: authorizationCode
    tokenUrl: https://lheknlauezomlmjiivsb.supabase.co/auth/v1/token
  name: oauth2
  source: openapi/turepo-com-openapi.json
scope_count: 4
scope_names:
- alerts:write
- profile:read
- profile:write
- rates:read
scopes:
- description: Manage BCV rate change Web Push alert subscriptions
  flows:
  - authorizationCode
  scope: alerts:write
- description: Read public payment profile details
  flows:
  - authorizationCode
  scope: profile:read
- description: Create and edit your own payment profile and payment methods
  flows:
  - authorizationCode
  scope: profile:write
- description: Read live and historical Venezuelan exchange rates
  flows:
  - authorizationCode
  scope: rates:read
slug: turepo-com-scopes
source_filename: turepo-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: derived\nsource: openapi/turepo-com-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/turepo-com-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://lheknlauezomlmjiivsb.supabase.co/auth/v1/authorize\n    tokenUrl: https://lheknlauezomlmjiivsb.supabase.co/auth/v1/token\n  description: OAuth 2.0 Authorization Code flow (via Supabase Auth / Google) used ONLY for\n    user-owned payment profiles and synced collections. Public rate endpoints (/api/tasas, /api/v1/tasas,\n    /mcp) require no authentication.\nscopes:\n- scope: alerts:write\n  description: Manage BCV rate change Web Push alert subscriptions\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/turepo-com-openapi.json\n- scope: profile:read\n  description: Read public payment profile details\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/turepo-com-openapi.json\n- scope: profile:write\n  description: Create and edit your own payment\
  \ profile and payment methods\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/turepo-com-openapi.json\n- scope: rates:read\n  description: Read live and historical Venezuelan exchange rates\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/turepo-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/turepo-com/scopes/turepo-com-scopes.yml
summary_line: 4 scopes · authorizationCode
tags:
- Company
- Exchange Rate
- Venezuela
- Finance
token_bound: false
token_urls:
- https://lheknlauezomlmjiivsb.supabase.co/auth/v1/token
---
