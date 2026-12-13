---
api_specs:
- filename: dailypayinc-accounts-api-openapi.yml
  format: yaml
  label: Dailypayinc Accounts API
  slug: dailypayinc-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-accounts-api-openapi.yml
- filename: dailypayinc-card-tokenization-api-openapi.yml
  format: yaml
  label: Dailypayinc Card Tokenization API
  slug: dailypayinc-card-tokenization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-card-tokenization-api-openapi.yml
- filename: dailypayinc-health-api-openapi.yml
  format: yaml
  label: Dailypayinc Health API
  slug: dailypayinc-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-health-api-openapi.yml
- filename: dailypayinc-jobs-api-openapi.yml
  format: yaml
  label: Dailypayinc Jobs API
  slug: dailypayinc-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-jobs-api-openapi.yml
- filename: dailypayinc-organizations-api-openapi.yml
  format: yaml
  label: Dailypayinc Organizations API
  slug: dailypayinc-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-organizations-api-openapi.yml
- filename: dailypayinc-paychecks-api-openapi.yml
  format: yaml
  label: Dailypayinc Paychecks API
  slug: dailypayinc-paychecks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-paychecks-api-openapi.yml
- filename: dailypayinc-people-api-openapi.yml
  format: yaml
  label: Dailypayinc People API
  slug: dailypayinc-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-people-api-openapi.yml
- filename: dailypayinc-transfers-api-openapi.yml
  format: yaml
  label: Dailypayinc Transfers API
  slug: dailypayinc-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-transfers-api-openapi.yml
authorization_urls:
- https://auth.dailypay.com/oauth2/auth
description: ''
docs: ''
flows:
- clientCredentials
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Dailypayinc Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Dailypayinc publishes 5 OAuth 2.0 scopes via the clientCredentials and authorizationCode flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Dailypayinc API on a user''s behalf.


  Tokens are issued from https://auth.dailypay.com/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Dailypayinc
provider_slug: dailypayinc
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://auth.dailypay.com/oauth2/token
  name: oauth_client_credentials_token
  source: openapi/dailypayinc-openapi.yml
- flows:
  - authorizationUrl: https://auth.dailypay.com/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://auth.dailypay.com/oauth2/token
  name: oauth_user_token
  source: openapi/dailypayinc-openapi.yml
scope_count: 5
scope_names:
- client:admin
- client:lookup
- health:read
- user:read
- user:read_write
scopes:
- description: ''
  flows: []
  scope: client:admin
- description: Read access to resources necessary to find a person by known identifiers.
  flows:
  - clientCredentials
  scope: client:lookup
- description: ''
  flows: []
  scope: health:read
- description: Read access to all relevant objects for a non-application user, including accounts, jobs, people, transfers, and paychecks.
  flows:
  - authorizationCode
  scope: user:read
- description: Read and write access to all relevant objects for a non-application user, including accounts, jobs, people, transfers, and paychecks.
  flows:
  - authorizationCode
  scope: user:read_write
slug: dailypayinc-scopes
source_filename: dailypayinc-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: derived\nsource: openapi/dailypayinc-openapi.yml\nschemes:\n- name: oauth_client_credentials_token\n  source: openapi/dailypayinc-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://auth.dailypay.com/oauth2/token\n- name: oauth_user_token\n  source: openapi/dailypayinc-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://auth.dailypay.com/oauth2/auth\n    tokenUrl: https://auth.dailypay.com/oauth2/token\nscopes:\n- scope: client:admin\n  sources:\n  - openapi/dailypayinc-openapi.yml\n- scope: client:lookup\n  description: Read access to resources necessary to find a person by known identifiers.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/dailypayinc-openapi.yml\n- scope: health:read\n  sources:\n  - openapi/dailypayinc-openapi.yml\n- scope: user:read\n  description: Read access to all relevant objects for a non-application user,  including accounts,\n    jobs, people, transfers,\
  \ and paychecks.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/dailypayinc-openapi.yml\n- scope: user:read_write\n  description: Read and write access to all relevant objects for a non-application user, including\n    accounts, jobs, people, transfers, and paychecks.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/dailypayinc-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/dailypayinc/scopes/dailypayinc-scopes.yml
summary_line: 5 scopes · clientCredentials/authorizationCode
tags:
- Company
token_bound: false
token_urls:
- https://auth.dailypay.com/oauth2/token
---
