---
api_specs:
- filename: enmacc-openapi-generated.yml
  format: yaml
  label: Enmacc API
  slug: enmacc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enmacc/openapi/_ae-authored/enmacc-openapi-generated.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: none
name: Enmacc Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Enmacc uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from /v2.3/authenticate.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Enmacc
provider_slug: enmacc
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: /v2.3/authenticate
  name: OAuth2_Client_Credentials
  source: openapi/enmacc-openapi-generated.yml
scope_count: 0
scope_names: []
scopes: []
slug: enmacc-scopes
source_filename: enmacc-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: none\nsource: openapi/enmacc-openapi-generated.yml\nschemes:\n- name: OAuth2_Client_Credentials\n  source: openapi/enmacc-openapi-generated.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: /v2.3/authenticate\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/enmacc/scopes/enmacc-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Energy
- Trading
- OTC
- Platform
- Energy Trading
token_bound: false
token_urls:
- /v2.3/authenticate
---
