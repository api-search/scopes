---
api_specs:
- filename: codev-auth-api-openapi.yml
  format: yaml
  label: Codev Auth API
  slug: codev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-auth-api-openapi.yml
- filename: codev-campaigns-api-openapi.yml
  format: yaml
  label: Codev Campaigns API
  slug: codev-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-campaigns-api-openapi.yml
- filename: codev-companies-api-openapi.yml
  format: yaml
  label: Codev Companies API
  slug: codev-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-companies-api-openapi.yml
- filename: codev-coverage-api-openapi.yml
  format: yaml
  label: Codev Coverage API
  slug: codev-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-coverage-api-openapi.yml
- filename: codev-credits-api-openapi.yml
  format: yaml
  label: Codev Credits API
  slug: codev-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-credits-api-openapi.yml
- filename: codev-email-api-api-openapi.yml
  format: yaml
  label: Codev Email API
  slug: codev-email-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-email-api-api-openapi.yml
- filename: codev-health-api-openapi.yml
  format: yaml
  label: Codev Health API
  slug: codev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-health-api-openapi.yml
- filename: codev-instantly-api-openapi.yml
  format: yaml
  label: Codev Instantly API
  slug: codev-instantly-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-instantly-api-openapi.yml
- filename: codev-leads-api-openapi.yml
  format: yaml
  label: Codev Leads API
  slug: codev-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-leads-api-openapi.yml
- filename: codev-lookups-api-openapi.yml
  format: yaml
  label: Codev Lookups API
  slug: codev-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-lookups-api-openapi.yml
- filename: codev-projects-api-openapi.yml
  format: yaml
  label: Codev Projects API
  slug: codev-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-projects-api-openapi.yml
- filename: codev-users-api-openapi.yml
  format: yaml
  label: Codev Users API
  slug: codev-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-users-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- password
kind: oauth-scopes
layout: scope
method: none
name: Codev Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Codev uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from auth/login.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Codev
provider_slug: codev
schemes:
- flows:
  - flow: password
    tokenUrl: auth/login
  name: OAuth2PasswordBearer
  source: openapi/emailmarketing-openapi.json
scope_count: 0
scope_names: []
scopes: []
slug: codev-scopes
source_filename: codev-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: none\nsource: openapi/emailmarketing-openapi.json\nschemes:\n- name: OAuth2PasswordBearer\n  source: openapi/emailmarketing-openapi.json\n  flows:\n  - flow: password\n    tokenUrl: auth/login\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/codev/scopes/codev-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Company
token_bound: false
token_urls:
- auth/login
---
