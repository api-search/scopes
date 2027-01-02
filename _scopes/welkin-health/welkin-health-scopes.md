---
api_specs:
- filename: welkin-health-openapi-generated.yml
  format: yaml
  label: Welkin Health API
  slug: welkin-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/welkin-health/openapi/_ae-authored/welkin-health-openapi-generated.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: none
name: Welkin Health Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Welkin Health uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://api.live.welkincloud.io/{tenantName}/admin/api_clients/{clientName}.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Welkin Health
provider_slug: welkin-health
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://api.live.welkincloud.io/{tenantName}/admin/api_clients/{clientName}
  name: Client_Credentials_Token
  source: openapi/welkin-health-openapi-generated.yml
scope_count: 0
scope_names: []
scopes: []
slug: welkin-health-scopes
source_filename: welkin-health-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: none\nsource: openapi/welkin-health-openapi-generated.yml\nschemes:\n- name: Client_Credentials_Token\n  source: openapi/welkin-health-openapi-generated.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.live.welkincloud.io/{tenantName}/admin/api_clients/{clientName}\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/welkin-health/scopes/welkin-health-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Company
- Healthcare
- Care Management
- Telehealth
- Remote Patient Monitoring
- Patient Engagement
- Digital Health
token_bound: false
token_urls:
- https://api.live.welkincloud.io/{tenantName}/admin/api_clients/{clientName}
---
