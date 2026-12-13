---
api_specs:
- filename: google-distributed-cloud-networks-api-openapi.yml
  format: yaml
  label: Google Distributed Cloud Networks API
  slug: google-distributed-cloud-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-distributed-cloud/openapi/google-distributed-cloud-networks-api-openapi.yml
- filename: google-distributed-cloud-routers-api-openapi.yml
  format: yaml
  label: Google Distributed Cloud Routers API
  slug: google-distributed-cloud-routers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-distributed-cloud/openapi/google-distributed-cloud-routers-api-openapi.yml
- filename: google-distributed-cloud-subnets-api-openapi.yml
  format: yaml
  label: Google Distributed Cloud Subnets API
  slug: google-distributed-cloud-subnets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-distributed-cloud/openapi/google-distributed-cloud-subnets-api-openapi.yml
- filename: google-distributed-cloud-zones-api-openapi.yml
  format: yaml
  label: Google Distributed Cloud Zones API
  slug: google-distributed-cloud-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-distributed-cloud/openapi/google-distributed-cloud-zones-api-openapi.yml
authorization_urls:
- https://accounts.google.com/o/oauth2/auth
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Google Distributed Cloud Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Google Distributed Cloud publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Google Distributed Cloud API on a user''s behalf.


  Tokens are issued from https://oauth2.googleapis.com/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Google Distributed Cloud
provider_slug: google-distributed-cloud
schemes:
- flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://oauth2.googleapis.com/token
  name: oauth2
  source: openapi/google-distributed-cloud-networks-api-openapi.yml
- flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://oauth2.googleapis.com/token
  name: oauth2
  source: openapi/google-distributed-cloud-routers-api-openapi.yml
- flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://oauth2.googleapis.com/token
  name: oauth2
  source: openapi/google-distributed-cloud-subnets-api-openapi.yml
- flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://oauth2.googleapis.com/token
  name: oauth2
  source: openapi/google-distributed-cloud-zones-api-openapi.yml
scope_count: 1
scope_names:
- https://www.googleapis.com/auth/cloud-platform
scopes:
- description: Full access to Google Cloud resources
  flows:
  - authorizationCode
  scope: https://www.googleapis.com/auth/cloud-platform
slug: google-distributed-cloud-scopes
source_filename: google-distributed-cloud-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: derived\nsource: openapi/google-distributed-cloud-networks-api-openapi.yml, openapi/google-distributed-cloud-routers-api-openapi.yml,\n  openapi/google-distributed-cloud-subnets-api-openapi.yml, openapi/google-distributed-cloud-zones-api-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/google-distributed-cloud-networks-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\n- name: oauth2\n  source: openapi/google-distributed-cloud-routers-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\n- name: oauth2\n  source: openapi/google-distributed-cloud-subnets-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\n\
  - name: oauth2\n  source: openapi/google-distributed-cloud-zones-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\nscopes:\n- scope: https://www.googleapis.com/auth/cloud-platform\n  description: Full access to Google Cloud resources\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/google-distributed-cloud-networks-api-openapi.yml\n  - openapi/google-distributed-cloud-routers-api-openapi.yml\n  - openapi/google-distributed-cloud-subnets-api-openapi.yml\n  - openapi/google-distributed-cloud-zones-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/google-distributed-cloud/scopes/google-distributed-cloud-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Distributed Infrastructure
- Edge Computing
- Hardware
- Hybrid Cloud
- Kubernetes
- On-Premises
token_bound: false
token_urls:
- https://oauth2.googleapis.com/token
---
