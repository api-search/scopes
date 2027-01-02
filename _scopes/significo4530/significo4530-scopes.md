---
api_specs:
- filename: significo4530-app-user-api-openapi.yml
  format: yaml
  label: Significo App user API
  slug: significo4530-app-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/significo4530/openapi/significo4530-app-user-api-openapi.yml
- filename: significo4530-authentication-api-openapi.yml
  format: yaml
  label: Significo Authentication API
  slug: significo4530-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/significo4530/openapi/significo4530-authentication-api-openapi.yml
- filename: significo4530-feed-api-openapi.yml
  format: yaml
  label: Significo Feed API
  slug: significo4530-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/significo4530/openapi/significo4530-feed-api-openapi.yml
- filename: significo4530-metric-api-openapi.yml
  format: yaml
  label: Significo Metric API
  slug: significo4530-metric-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/significo4530/openapi/significo4530-metric-api-openapi.yml
- filename: significo4530-questionnaire-api-openapi.yml
  format: yaml
  label: Significo Questionnaire API
  slug: significo4530-questionnaire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/significo4530/openapi/significo4530-questionnaire-api-openapi.yml
- filename: significo4530-recommendation-api-openapi.yml
  format: yaml
  label: Significo Recommendation API
  slug: significo4530-recommendation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/significo4530/openapi/significo4530-recommendation-api-openapi.yml
authorization_urls:
- to_be_defined
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: none
name: Significo Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Significo uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from to_be_defined.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Significo
provider_slug: significo4530
schemes:
- flows:
  - authorizationUrl: to_be_defined
    flow: authorizationCode
    tokenUrl: to_be_defined
  name: oauth2
  source: openapi/significo4530-recco-openapi.yml
scope_count: 0
scope_names: []
scopes: []
slug: significo4530-scopes
source_filename: significo4530-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: none\nsource: openapi/significo4530-recco-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/significo4530-recco-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: to_be_defined\n    tokenUrl: to_be_defined\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/significo4530/scopes/significo4530-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Company
- Healthcare
- Digital Health
- Health Insurance
- Employee Wellbeing
- HR Technology
- Software Development
token_bound: false
token_urls:
- to_be_defined
---
