---
api_specs:
- filename: vermillio-openapi-generated.yml
  format: yaml
  label: Vermillio API
  slug: vermillio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermillio/openapi/_ae-authored/vermillio-openapi-generated.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: none
name: Vermillio Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Vermillio uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://auth.cloud.vermill.io/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Vermillio
provider_slug: vermillio
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://auth.cloud.vermill.io/oauth2/token
  name: OAuth2_Client_Credentials
  source: openapi/vermillio-openapi-generated.yml
scope_count: 0
scope_names: []
scopes: []
slug: vermillio-scopes
source_filename: vermillio-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: none\nsource: openapi/vermillio-openapi-generated.yml\nschemes:\n- name: OAuth2_Client_Credentials\n  source: openapi/vermillio-openapi-generated.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://auth.cloud.vermill.io/oauth2/token\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/vermillio/scopes/vermillio-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Company
- Artificial Intelligence
- TrustLayer
- Intellectual Property
- Content Protection
token_bound: false
token_urls:
- https://auth.cloud.vermill.io/oauth2/token
---
