---
api_specs:
- filename: fetchai-hosting-v1-api-openapi.yml
  format: yaml
  label: Fetchai Hosting v1 API
  slug: fetchai-hosting-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchai/openapi/fetchai-hosting-v1-api-openapi.yml
- filename: fetchai-hosting-v2-api-openapi.yml
  format: yaml
  label: Fetchai Hosting v2 API
  slug: fetchai-hosting-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchai/openapi/fetchai-hosting-v2-api-openapi.yml
- filename: fetchai-internal-api-openapi.yml
  format: yaml
  label: Fetchai Internal API
  slug: fetchai-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchai/openapi/fetchai-internal-api-openapi.yml
- filename: fetchai-search-api-openapi.yml
  format: yaml
  label: Fetchai Search API
  slug: fetchai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchai/openapi/fetchai-search-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: none
name: Fetchai Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Fetchai uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Fetchai
provider_slug: fetchai
schemes:
- flows:
  - flow: authorizationCode
    tokenUrl: token
  name: FaunaAuthorizationScheme
  source: openapi/hosting_openapi.json
scope_count: 0
scope_names: []
scopes: []
slug: fetchai-scopes
source_filename: fetchai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: none\nsource: openapi/hosting_openapi.json\nschemes:\n- name: FaunaAuthorizationScheme\n  source: openapi/hosting_openapi.json\n  flows:\n  - flow: authorizationCode\n    tokenUrl: token\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/fetchai/scopes/fetchai-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Company
- Artificial Intelligence
- Blockchain
- Decentralized
- Autonomous Agents
token_bound: false
token_urls:
- token
---
