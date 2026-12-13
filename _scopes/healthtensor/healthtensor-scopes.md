---
api_specs:
- filename: healthtensor-customers-api-openapi.yml
  format: yaml
  label: Regard Customers API
  slug: healthtensor-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-customers-api-openapi.yml
- filename: healthtensor-dragon-copilot-api-openapi.yml
  format: yaml
  label: Regard Dragon Copilot API
  slug: healthtensor-dragon-copilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-dragon-copilot-api-openapi.yml
- filename: healthtensor-emr-auth-api-openapi.yml
  format: yaml
  label: Regard Emr Auth API
  slug: healthtensor-emr-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-emr-auth-api-openapi.yml
- filename: healthtensor-hcc-mapping-api-openapi.yml
  format: yaml
  label: Regard Hcc Mapping API
  slug: healthtensor-hcc-mapping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-hcc-mapping-api-openapi.yml
- filename: healthtensor-internal-api-openapi.yml
  format: yaml
  label: Regard Internal API
  slug: healthtensor-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-internal-api-openapi.yml
- filename: healthtensor-internal-review-api-openapi.yml
  format: yaml
  label: Regard Internal Review API
  slug: healthtensor-internal-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-internal-review-api-openapi.yml
- filename: healthtensor-outpatient-api-openapi.yml
  format: yaml
  label: Regard Outpatient API
  slug: healthtensor-outpatient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-outpatient-api-openapi.yml
- filename: healthtensor-patient-hccs-api-openapi.yml
  format: yaml
  label: Regard Patient Hccs API
  slug: healthtensor-patient-hccs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-patient-hccs-api-openapi.yml
- filename: healthtensor-patients-api-openapi.yml
  format: yaml
  label: Regard Patients API
  slug: healthtensor-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-patients-api-openapi.yml
- filename: healthtensor-health-check-api-openapi.yml
  format: yaml
  label: Regard Health Check API
  slug: healthtensor-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-health-check-api-openapi.yml
authorization_urls:
- https://regard.us.auth0.com/authorize?audience=regard-admin
description: ''
docs: ''
flows:
- implicit
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: Regard Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Regard publishes 4 OAuth 2.0 scopes via the implicit and clientCredentials flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Regard API on a user''s behalf.


  Tokens are issued from https://regard.us.auth0.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Regard
provider_slug: healthtensor
schemes:
- flows:
  - authorizationUrl: https://regard.us.auth0.com/authorize?audience=regard-admin
    flow: implicit
  - flow: clientCredentials
    tokenUrl: https://regard.us.auth0.com/oauth/token
  name: OAuth2RegardHybridAuth
  source: openapi/healthtensor-openapi.json
scope_count: 4
scope_names:
- arc:read
- outpatient:read
- outpatient:write
- scout:read
scopes:
- description: ''
  flows: []
  scope: arc:read
- description: ''
  flows: []
  scope: outpatient:read
- description: ''
  flows: []
  scope: outpatient:write
- description: ''
  flows: []
  scope: scout:read
slug: healthtensor-scopes
source_filename: healthtensor-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: derived\nsource: openapi/healthtensor-openapi.json\nschemes:\n- name: OAuth2RegardHybridAuth\n  source: openapi/healthtensor-openapi.json\n  flows:\n  - flow: implicit\n    authorizationUrl: https://regard.us.auth0.com/authorize?audience=regard-admin\n  - flow: clientCredentials\n    tokenUrl: https://regard.us.auth0.com/oauth/token\nscopes:\n- scope: arc:read\n  sources:\n  - openapi/healthtensor-openapi.json\n- scope: outpatient:read\n  sources:\n  - openapi/healthtensor-openapi.json\n- scope: outpatient:write\n  sources:\n  - openapi/healthtensor-openapi.json\n- scope: scout:read\n  sources:\n  - openapi/healthtensor-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/healthtensor/scopes/healthtensor-scopes.yml
summary_line: 4 scopes · implicit/clientCredentials
tags:
- Company
- Artificial Intelligence
- Healthcare
- Clinical Documentation
- Revenue Cycle
token_bound: false
token_urls:
- https://regard.us.auth0.com/oauth/token
---
