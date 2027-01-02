---
api_specs:
- filename: acrios-com-firmware-api-openapi.yml
  format: yaml
  label: ACRIOS Systems Firmware API
  slug: acrios-com-firmware-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-firmware-api-openapi.yml
- filename: acrios-com-groups-api-openapi.yml
  format: yaml
  label: ACRIOS Systems Groups API
  slug: acrios-com-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-groups-api-openapi.yml
- filename: acrios-com-lua-api-openapi.yml
  format: yaml
  label: ACRIOS Systems Lua API
  slug: acrios-com-lua-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-lua-api-openapi.yml
- filename: acrios-com-meters-api-openapi.yml
  format: yaml
  label: ACRIOS Systems Meters API
  slug: acrios-com-meters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-meters-api-openapi.yml
- filename: acrios-com-other-api-openapi.yml
  format: yaml
  label: ACRIOS Systems Other API
  slug: acrios-com-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-other-api-openapi.yml
- filename: acrios-com-others-api-openapi.yml
  format: yaml
  label: ACRIOS Systems Others API
  slug: acrios-com-others-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-others-api-openapi.yml
- filename: acrios-com-parsers-api-openapi.yml
  format: yaml
  label: ACRIOS Systems Parsers API
  slug: acrios-com-parsers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-parsers-api-openapi.yml
- filename: acrios-com-units-api-openapi.yml
  format: yaml
  label: ACRIOS Systems Units API
  slug: acrios-com-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-units-api-openapi.yml
- filename: acrios-com-user-api-openapi.yml
  format: yaml
  label: ACRIOS Systems User API
  slug: acrios-com-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrios-com/openapi/acrios-com-user-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- password
kind: oauth-scopes
layout: scope
method: none
name: ACRIOS Systems Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'ACRIOS Systems uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ACRIOS Systems
provider_slug: acrios-com
schemes:
- flows:
  - flow: password
    tokenUrl: token
  name: OAuth2PasswordBearer
  source: openapi/acrios-com-wmbus-backend-api-openapi.yml
scope_count: 0
scope_names: []
scopes: []
slug: acrios-com-scopes
source_filename: acrios-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: none\nsource: openapi/acrios-com-wmbus-backend-api-openapi.yml\nschemes:\n- name: OAuth2PasswordBearer\n  source: openapi/acrios-com-wmbus-backend-api-openapi.yml\n  flows:\n  - flow: password\n    tokenUrl: token\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/acrios-com/scopes/acrios-com-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Company
- IoT
- Smart Metering
- LoRaWAN
- NB-IoT
- M-Bus
- Utilities
- Hardware
token_bound: false
token_urls:
- token
---
