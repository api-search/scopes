---
api_specs:
- filename: awen-billing-api-openapi.yml
  format: yaml
  label: Awen Billing API
  slug: awen-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awen/openapi/awen-billing-api-openapi.yml
- filename: awen-create-api-openapi.yml
  format: yaml
  label: Awen Create API
  slug: awen-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awen/openapi/awen-create-api-openapi.yml
- filename: awen-key-api-openapi.yml
  format: yaml
  label: Awen Key API
  slug: awen-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awen/openapi/awen-key-api-openapi.yml
- filename: awen-organise-api-openapi.yml
  format: yaml
  label: Awen Organise API
  slug: awen-organise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awen/openapi/awen-organise-api-openapi.yml
- filename: awen-read-api-openapi.yml
  format: yaml
  label: Awen Read API
  slug: awen-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awen/openapi/awen-read-api-openapi.yml
authorization_urls:
- https://app.awen.ai/oauth/authorize?resource=https%3A%2F%2Fapp.awen.ai%2Fapi%2Fv1
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Awen Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Awen publishes 4 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Awen API on a user''s behalf.


  Tokens are issued from https://app.awen.ai/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Awen
provider_slug: awen
schemes:
- description: An opaque OAuth 2.0 access token bound to `<app>/api/v1` via RFC 8707 resource indicator (discover endpoints at `/.well-known/oauth-protected-resource/api/v1`). Required for Owner-only `awen:billing` operations.
  flows:
  - authorizationUrl: https://app.awen.ai/oauth/authorize?resource=https%3A%2F%2Fapp.awen.ai%2Fapi%2Fv1
    flow: authorizationCode
    tokenUrl: https://app.awen.ai/oauth/token
  name: oauth
  source: openapi/awen-openapi.json
scope_count: 4
scope_names:
- awen:billing
- awen:create
- awen:read
- awen:write
scopes:
- description: Inspect plans and billing status, quote changes, create checkout/portal handoffs, and execute opt-in autonomous billing mutations within organisation spend caps (Owners only).
  flows:
  - authorizationCode
  scope: awen:billing
- description: Run creative agent turns and media actions.
  flows:
  - authorizationCode
  scope: awen:create
- description: Read projects, files, conversations, lineage and turns.
  flows:
  - authorizationCode
  scope: awen:read
- description: Create and organise projects, folders, files and conversations.
  flows:
  - authorizationCode
  scope: awen:write
slug: awen-scopes
source_filename: awen-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: derived\nsource: openapi/awen-openapi.json\nschemes:\n- name: oauth\n  source: openapi/awen-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.awen.ai/oauth/authorize?resource=https%3A%2F%2Fapp.awen.ai%2Fapi%2Fv1\n    tokenUrl: https://app.awen.ai/oauth/token\n  description: An opaque OAuth 2.0 access token bound to `<app>/api/v1` via RFC 8707 resource\n    indicator (discover endpoints at `/.well-known/oauth-protected-resource/api/v1`). Required\n    for Owner-only `awen:billing` operations.\nscopes:\n- scope: awen:billing\n  description: Inspect plans and billing status, quote changes, create checkout/portal handoffs,\n    and execute opt-in autonomous billing mutations within organisation spend caps (Owners only).\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/awen-openapi.json\n- scope: awen:create\n  description: Run creative agent turns and media actions.\n  flows:\n  - authorizationCode\n\
  \  sources:\n  - openapi/awen-openapi.json\n- scope: awen:read\n  description: Read projects, files, conversations, lineage and turns.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/awen-openapi.json\n- scope: awen:write\n  description: Create and organise projects, folders, files and conversations.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/awen-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/awen/scopes/awen-scopes.yml
summary_line: 4 scopes · authorizationCode
tags:
- Artificial Intelligence
- Visual Creation
- Creative Tools
- Software-as-a-Service
- Y Combinator
token_bound: false
token_urls:
- https://app.awen.ai/oauth/token
---
