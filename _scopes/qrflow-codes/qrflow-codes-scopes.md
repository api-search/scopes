---
api_specs:
- filename: qrflow-codes-account-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Account API
  slug: qrflow-codes-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-account-api-openapi.yml
- filename: qrflow-codes-analytics-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Analytics API
  slug: qrflow-codes-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-analytics-api-openapi.yml
- filename: qrflow-codes-catalog-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Catalog API
  slug: qrflow-codes-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-catalog-api-openapi.yml
- filename: qrflow-codes-codes-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Codes API
  slug: qrflow-codes-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-codes-api-openapi.yml
- filename: qrflow-codes-domains-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Domains API
  slug: qrflow-codes-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-domains-api-openapi.yml
- filename: qrflow-codes-products-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Products API
  slug: qrflow-codes-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-products-api-openapi.yml
- filename: qrflow-codes-webhooks-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Webhooks API
  slug: qrflow-codes-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-webhooks-api-openapi.yml
authorization_urls:
- https://qrflow.codes/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: QRFLOW.codes Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'QRFLOW.codes publishes 6 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the QRFLOW.codes API on a user''s behalf.


  Tokens are issued from https://qrflow.codes/api/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: QRFLOW.codes
provider_slug: qrflow-codes
schemes:
- flows:
  - authorizationUrl: https://qrflow.codes/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://qrflow.codes/api/oauth/token
  name: oauth2
  source: openapi/qrflow-codes-openapi.yml
scope_count: 6
scope_names:
- analytics:read
- codes:read
- codes:write
- domains:read
- profile
- webhooks:manage
scopes:
- description: Scan analytics
  flows:
  - authorizationCode
  scope: analytics:read
- description: Read codes
  flows:
  - authorizationCode
  scope: codes:read
- description: Create, edit, delete codes
  flows:
  - authorizationCode
  scope: codes:write
- description: Link domains
  flows:
  - authorizationCode
  scope: domains:read
- description: Plan and email
  flows:
  - authorizationCode
  scope: profile
- description: Webhooks
  flows:
  - authorizationCode
  scope: webhooks:manage
slug: qrflow-codes-scopes
source_filename: qrflow-codes-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/qrflow-codes-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/qrflow-codes-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://qrflow.codes/oauth/authorize\n    tokenUrl: https://qrflow.codes/api/oauth/token\nscopes:\n- scope: analytics:read\n  description: Scan analytics\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/qrflow-codes-openapi.yml\n- scope: codes:read\n  description: Read codes\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/qrflow-codes-openapi.yml\n- scope: codes:write\n  description: Create, edit, delete codes\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/qrflow-codes-openapi.yml\n- scope: domains:read\n  description: Link domains\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/qrflow-codes-openapi.yml\n- scope: profile\n  description: Plan and email\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/qrflow-codes-openapi.yml\n\
  - scope: webhooks:manage\n  description: Webhooks\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/qrflow-codes-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/qrflow-codes/scopes/qrflow-codes-scopes.yml
summary_line: 6 scopes · authorizationCode
tags:
- QR Codes
- Dynamic QR
- Software-as-a-Service
token_bound: false
token_urls:
- https://qrflow.codes/api/oauth/token
---
