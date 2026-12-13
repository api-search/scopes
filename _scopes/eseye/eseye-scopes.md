---
api_specs:
- filename: eseye-openapi-generated.yml
  format: yaml
  label: Eseye API
  slug: eseye-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eseye/openapi/_ae-authored/eseye-openapi-generated.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: Eseye Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Eseye publishes 1 OAuth 2.0 scope via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Eseye API on a user''s behalf.


  Tokens are issued from https://eseye-idp-prod.auth.<region>.amazoncognito.com/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Eseye
provider_slug: eseye
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://eseye-idp-prod.auth.<region>.amazoncognito.com/oauth2/token
  name: OAuth_2.0_Client_Credentials
  source: openapi/eseye-openapi-generated.yml
scope_count: 1
scope_names:
- api/api
scopes:
- description: ''
  flows:
  - clientCredentials
  scope: api/api
slug: eseye-scopes
source_filename: eseye-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: derived\nsource: openapi/eseye-openapi-generated.yml\nschemes:\n- name: OAuth_2.0_Client_Credentials\n  source: openapi/eseye-openapi-generated.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://eseye-idp-prod.auth.<region>.amazoncognito.com/oauth2/token\nscopes:\n- scope: api/api\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/eseye-openapi-generated.yml\n"
source_yaml_url: https://artifacts.apis.io/eseye/scopes/eseye-scopes.yml
summary_line: 1 scope · clientCredentials
tags:
- IoT
- Connectivity
- eSIM
- Platform
- Enterprise
token_bound: false
token_urls:
- https://eseye-idp-prod.auth.<region>.amazoncognito.com/oauth2/token
---
