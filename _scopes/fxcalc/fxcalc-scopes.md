---
api_specs:
- filename: fxcalc-exchange-api-openapi.yml
  format: yaml
  label: fxCalc Exchange API
  slug: fxcalc-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxcalc/openapi/fxcalc-exchange-api-openapi.yml
- filename: fxcalc-health-api-openapi.yml
  format: yaml
  label: fxCalc Health API
  slug: fxcalc-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxcalc/openapi/fxcalc-health-api-openapi.yml
- filename: fxcalc-quote-api-openapi.yml
  format: yaml
  label: fxCalc Quote API
  slug: fxcalc-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxcalc/openapi/fxcalc-quote-api-openapi.yml
- filename: fxcalc-symbol-api-openapi.yml
  format: yaml
  label: fxCalc Symbol API
  slug: fxcalc-symbol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxcalc/openapi/fxcalc-symbol-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: fxCalc Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'fxCalc publishes 1 OAuth 2.0 scope via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the fxCalc API on a user''s behalf.


  Tokens are issued from https://api.fxcalc.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: fxCalc
provider_slug: fxcalc
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://api.fxcalc.com/oauth/token
  name: oauth
  source: openapi/fxcalc-openapi.yml
scope_count: 1
scope_names:
- forex.read
scopes:
- description: Read FOREX data and usage.
  flows:
  - clientCredentials
  scope: forex.read
slug: fxcalc-scopes
source_filename: fxcalc-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: derived\nsource: openapi/fxcalc-openapi.yml\nschemes:\n- name: oauth\n  source: openapi/fxcalc-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.fxcalc.com/oauth/token\nscopes:\n- scope: forex.read\n  description: Read FOREX data and usage.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/fxcalc-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/fxcalc/scopes/fxcalc-scopes.yml
summary_line: 1 scope · clientCredentials
tags:
- Finance
- Currency
- Data
- Conversion
token_bound: false
token_urls:
- https://api.fxcalc.com/oauth/token
---
