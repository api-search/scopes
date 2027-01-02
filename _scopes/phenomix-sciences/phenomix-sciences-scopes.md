---
api_specs:
- filename: phenomix-sciences-account-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Account APIs API
  slug: phenomix-sciences-account-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-account-apis-api-openapi.yml
- filename: phenomix-sciences-admin-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Admin APIs API
  slug: phenomix-sciences-admin-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-admin-apis-api-openapi.yml
- filename: phenomix-sciences-app-config-api-openapi.yml
  format: yaml
  label: Phenomix Sciences App Config API
  slug: phenomix-sciences-app-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-app-config-api-openapi.yml
- filename: phenomix-sciences-auth-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Auth apis API
  slug: phenomix-sciences-auth-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-auth-apis-api-openapi.yml
- filename: phenomix-sciences-check-sample-id-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Check Sample ID API
  slug: phenomix-sciences-check-sample-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-check-sample-id-api-openapi.yml
- filename: phenomix-sciences-external-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences External apis API
  slug: phenomix-sciences-external-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-external-apis-api-openapi.yml
- filename: phenomix-sciences-health-check-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Health check API
  slug: phenomix-sciences-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-health-check-api-openapi.yml
- filename: phenomix-sciences-kpi-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences KPI apis API
  slug: phenomix-sciences-kpi-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-kpi-apis-api-openapi.yml
- filename: phenomix-sciences-patient-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Patient APIs API
  slug: phenomix-sciences-patient-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-patient-apis-api-openapi.yml
- filename: phenomix-sciences-public-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Public APIs API
  slug: phenomix-sciences-public-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-public-apis-api-openapi.yml
- filename: phenomix-sciences-status-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Status apis API
  slug: phenomix-sciences-status-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-status-apis-api-openapi.yml
- filename: phenomix-sciences-status-simulate-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Status Simulate API
  slug: phenomix-sciences-status-simulate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-status-simulate-api-openapi.yml
- filename: phenomix-sciences-subdomain-validate-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Subdomain Validate API
  slug: phenomix-sciences-subdomain-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-subdomain-validate-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- password
- clientCredentials
kind: oauth-scopes
layout: scope
method: none
name: Phenomix Sciences Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Phenomix Sciences uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from /api/v1/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Phenomix Sciences
provider_slug: phenomix-sciences
schemes:
- flows:
  - flow: password
    tokenUrl: /api/v1/oauth/token
  - flow: clientCredentials
    tokenUrl: /api/v1/oauth/access-token
  name: OAuth2ClientCredentials
  source: openapi/aiq-openapi.json
- flows:
  - flow: password
    tokenUrl: /api/v1/oauth/token
  - flow: clientCredentials
    tokenUrl: /api/v1/oauth/access-token
  name: OAuth2ClientCredentials
  source: openapi/ct-openapi.json
- flows:
  - flow: password
    tokenUrl: /api/v1/oauth/token
  - flow: clientCredentials
    tokenUrl: /api/v1/oauth/access-token
  name: OAuth2ClientCredentials
  source: openapi/lab-openapi.json
scope_count: 0
scope_names: []
scopes: []
slug: phenomix-sciences-scopes
source_filename: phenomix-sciences-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: none\nsource: openapi/aiq-openapi.json, openapi/ct-openapi.json, openapi/lab-openapi.json\nschemes:\n- name: OAuth2ClientCredentials\n  source: openapi/aiq-openapi.json\n  flows:\n  - flow: password\n    tokenUrl: /api/v1/oauth/token\n  - flow: clientCredentials\n    tokenUrl: /api/v1/oauth/access-token\n- name: OAuth2ClientCredentials\n  source: openapi/ct-openapi.json\n  flows:\n  - flow: password\n    tokenUrl: /api/v1/oauth/token\n  - flow: clientCredentials\n    tokenUrl: /api/v1/oauth/access-token\n- name: OAuth2ClientCredentials\n  source: openapi/lab-openapi.json\n  flows:\n  - flow: password\n    tokenUrl: /api/v1/oauth/token\n  - flow: clientCredentials\n    tokenUrl: /api/v1/oauth/access-token\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/phenomix-sciences/scopes/phenomix-sciences-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Company
token_bound: false
token_urls:
- /api/v1/oauth/token
- /api/v1/oauth/access-token
---
