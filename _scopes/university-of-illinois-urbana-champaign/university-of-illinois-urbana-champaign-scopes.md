---
api_specs:
- filename: university-of-illinois-urbana-champaign-services-api-openapi.yml
  format: yaml
  label: Rokwire Core Building Block API
  slug: rokwire-core-building-block
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-services-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-client-api-openapi.yml
  format: yaml
  label: Rokwire Gateway Building Block API
  slug: rokwire-gateway-building-block
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-client-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-app-configuration-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign App Configuration API
  slug: university-of-illinois-urbana-champaign-app-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-app-configuration-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-capabilities-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign Capabilities API
  slug: university-of-illinois-urbana-champaign-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-capabilities-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-catalog-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign Catalog API
  slug: university-of-illinois-urbana-champaign-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-catalog-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-contributions-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign Contributions API
  slug: university-of-illinois-urbana-champaign-contributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-contributions-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-schedule-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign Schedule API
  slug: university-of-illinois-urbana-champaign-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-schedule-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-talents-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign Talents API
  slug: university-of-illinois-urbana-champaign-talents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-talents-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-admin-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign Admin API
  slug: university-of-illinois-urbana-champaign-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-admin-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-bbs-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign BBs API
  slug: university-of-illinois-urbana-champaign-bbs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-bbs-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-system-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign System API
  slug: university-of-illinois-urbana-champaign-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-system-api-openapi.yml
authorization_urls:
- https://github.com/login/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: none
name: University of Illinois Urbana-Champaign Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'University of Illinois Urbana-Champaign uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://github.com/login/oauth/access_token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: University of Illinois Urbana-Champaign
provider_slug: university-of-illinois-urbana-champaign
schemes:
- description: The client must send a unexpired GitHub OAuth2 access_token in the Authorization header when making requests to API endpoints that require GitHub authentication.
  flows:
  - authorizationUrl: https://github.com/login/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://github.com/login/oauth/access_token
  name: GitHubAuth
  source: openapi/university-of-illinois-urbana-champaign-rokwire-contributions-api-openapi.yml
scope_count: 0
scope_names: []
scopes: []
slug: university-of-illinois-urbana-champaign-scopes
source_filename: university-of-illinois-urbana-champaign-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: none\nsource: openapi/university-of-illinois-urbana-champaign-rokwire-contributions-api-openapi.yml\nschemes:\n- name: GitHubAuth\n  source: openapi/university-of-illinois-urbana-champaign-rokwire-contributions-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://github.com/login/oauth/authorize\n    tokenUrl: https://github.com/login/oauth/access_token\n  description: The client must send a unexpired GitHub OAuth2 access_token in the Authorization\n    header when making requests to API endpoints that require GitHub authentication.\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/scopes/university-of-illinois-urbana-champaign-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- University
- Higher Education
- Education
- Public Research University
- United States
- Illinois
- Big Ten
- Land-Grant University
- Course Catalog
- Research Data
- Research Repository
- Open Data
- Identity Federation
- OAI-PMH
- Library
- Research Computing
- Open Source
token_bound: false
token_urls:
- https://github.com/login/oauth/access_token
---
