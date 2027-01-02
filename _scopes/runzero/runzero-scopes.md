---
api_specs:
- filename: runzero-account-api-openapi.yml
  format: yaml
  label: runZero Account API
  slug: runzero-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runzero/openapi/runzero-account-api-openapi.yml
- filename: runzero-cisco-sntc-api-openapi.yml
  format: yaml
  label: runZero Cisco SNTC API
  slug: runzero-cisco-sntc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runzero/openapi/runzero-cisco-sntc-api-openapi.yml
- filename: runzero-export-api-openapi.yml
  format: yaml
  label: runZero Export API
  slug: runzero-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runzero/openapi/runzero-export-api-openapi.yml
- filename: runzero-import-api-openapi.yml
  format: yaml
  label: runZero Import API
  slug: runzero-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runzero/openapi/runzero-import-api-openapi.yml
- filename: runzero-organization-api-openapi.yml
  format: yaml
  label: runZero Organization API
  slug: runzero-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runzero/openapi/runzero-organization-api-openapi.yml
- filename: runzero-public-api-openapi.yml
  format: yaml
  label: runZero Public API
  slug: runzero-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runzero/openapi/runzero-public-api-openapi.yml
- filename: runzero-servicenow-api-openapi.yml
  format: yaml
  label: runZero Service Now API
  slug: runzero-servicenow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runzero/openapi/runzero-servicenow-api-openapi.yml
- filename: runzero-splunk-api-openapi.yml
  format: yaml
  label: runZero Splunk API
  slug: runzero-splunk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runzero/openapi/runzero-splunk-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: none
name: runZero Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'runZero uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://console.runzero.com/api/v1.0/account/api/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: runZero
provider_slug: runzero
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://console.runzero.com/api/v1.0/account/api/token
  name: oauthDefaults
  source: openapi/runzero-openapi.yml
scope_count: 0
scope_names: []
scopes: []
slug: runzero-scopes
source_filename: runzero-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: none\nsource: openapi/runzero-openapi.yml\nschemes:\n- name: oauthDefaults\n  source: openapi/runzero-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://console.runzero.com/api/v1.0/account/api/token\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/runzero/scopes/runzero-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Exposure Management
- Asset Fingerprinting
- IT Security
- OT Security
- IoT Security
- Compliance
- Vulnerability Management
token_bound: false
token_urls:
- https://console.runzero.com/api/v1.0/account/api/token
---
