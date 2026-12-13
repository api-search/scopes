---
api_specs:
- filename: google-adsense-adsense-accounts-api-openapi.yml
  format: yaml
  label: Google AdSense Management Adsense Adsense Accounts API
  slug: google-adsense-adsense-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-adsense/openapi/google-adsense-adsense-accounts-api-openapi.yml
- filename: google-adsense-adsenseplatform-platforms-api-openapi.yml
  format: yaml
  label: Google AdSense Management Adsense Adsenseplatform Platforms API
  slug: google-adsense-adsenseplatform-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-adsense/openapi/google-adsense-adsenseplatform-platforms-api-openapi.yml
authorization_urls:
- https://accounts.google.com/o/oauth2/auth
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Google AdSense Management Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Google AdSense Management publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Google AdSense Management API on a user''s behalf.


  Tokens are issued from https://oauth2.googleapis.com/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Google AdSense Management
provider_slug: google-adsense
schemes:
- flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://oauth2.googleapis.com/token
  name: oauth2
  source: openapi/_superseded/google-adsense-accounts-api-openapi.yml
- flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://oauth2.googleapis.com/token
  name: oauth2
  source: openapi/_superseded/google-adsense-ad-units-api-openapi.yml
- flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://oauth2.googleapis.com/token
  name: oauth2
  source: openapi/_superseded/google-adsense-adclients-api-openapi.yml
- flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://oauth2.googleapis.com/token
  name: oauth2
  source: openapi/google-adsense-adsense-accounts-api-openapi.yml
- flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://oauth2.googleapis.com/token
  name: oauth2
  source: openapi/google-adsense-adsenseplatform-platforms-api-openapi.yml
- flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://oauth2.googleapis.com/token
  name: oauth2
  source: openapi/_superseded/google-adsense-payments-api-openapi.yml
- flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://oauth2.googleapis.com/token
  name: oauth2
  source: openapi/_superseded/google-adsense-reports-generate-api-openapi.yml
scope_count: 2
scope_names:
- https://www.googleapis.com/auth/adsense
- https://www.googleapis.com/auth/adsense.readonly
scopes:
- description: View and manage AdSense data
  flows:
  - authorizationCode
  scope: https://www.googleapis.com/auth/adsense
- description: View AdSense data
  flows:
  - authorizationCode
  scope: https://www.googleapis.com/auth/adsense.readonly
slug: google-adsense-scopes
source_filename: google-adsense-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: derived\nsource: openapi/_superseded/google-adsense-accounts-api-openapi.yml, openapi/_superseded/google-adsense-ad-units-api-openapi.yml,\n  openapi/_superseded/google-adsense-adclients-api-openapi.yml, openapi/google-adsense-adsense-accounts-api-openapi.yml,\n  openapi/google-adsense-adsenseplatform-platforms-api-openapi.yml, openapi/_superseded/google-adsense-payments-api-openapi.yml,\n  openapi/_superseded/google-adsense-reports-generate-api-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/_superseded/google-adsense-accounts-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\n- name: oauth2\n  source: openapi/_superseded/google-adsense-ad-units-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\n\
  - name: oauth2\n  source: openapi/_superseded/google-adsense-adclients-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\n- name: oauth2\n  source: openapi/google-adsense-adsense-accounts-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\n- name: oauth2\n  source: openapi/google-adsense-adsenseplatform-platforms-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\n- name: oauth2\n  source: openapi/_superseded/google-adsense-payments-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\n- name: oauth2\n  source: openapi/_superseded/google-adsense-reports-generate-api-openapi.yml\n\
  \  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\nscopes:\n- scope: https://www.googleapis.com/auth/adsense\n  description: View and manage AdSense data\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/_superseded/google-adsense-accounts-api-openapi.yml\n  - openapi/_superseded/google-adsense-ad-units-api-openapi.yml\n  - openapi/_superseded/google-adsense-adclients-api-openapi.yml\n  - openapi/google-adsense-adsense-accounts-api-openapi.yml\n  - openapi/google-adsense-adsenseplatform-platforms-api-openapi.yml\n  - openapi/_superseded/google-adsense-payments-api-openapi.yml\n  - openapi/_superseded/google-adsense-reports-generate-api-openapi.yml\n- scope: https://www.googleapis.com/auth/adsense.readonly\n  description: View AdSense data\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/_superseded/google-adsense-accounts-api-openapi.yml\n  - openapi/_superseded/google-adsense-ad-units-api-openapi.yml\n\
  \  - openapi/_superseded/google-adsense-adclients-api-openapi.yml\n  - openapi/google-adsense-adsense-accounts-api-openapi.yml\n  - openapi/google-adsense-adsenseplatform-platforms-api-openapi.yml\n  - openapi/_superseded/google-adsense-payments-api-openapi.yml\n  - openapi/_superseded/google-adsense-reports-generate-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/google-adsense/scopes/google-adsense-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Ad Units
- AD Sense
- Advertising
- Monetization
- Publishers
- Reports
- Revenue
token_bound: false
token_urls:
- https://oauth2.googleapis.com/token
---
