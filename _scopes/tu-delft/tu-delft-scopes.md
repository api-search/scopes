---
api_specs:
- filename: tu-delft-account-api-openapi.yml
  format: yaml
  label: Delft University of Technology Account API
  slug: tu-delft-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tu-delft/openapi/tu-delft-account-api-openapi.yml
- filename: tu-delft-collections-api-openapi.yml
  format: yaml
  label: Delft University of Technology Collections API
  slug: tu-delft-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tu-delft/openapi/tu-delft-collections-api-openapi.yml
- filename: tu-delft-datasets-api-openapi.yml
  format: yaml
  label: Delft University of Technology Datasets API
  slug: tu-delft-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tu-delft/openapi/tu-delft-datasets-api-openapi.yml
- filename: tu-delft-reference-api-openapi.yml
  format: yaml
  label: Delft University of Technology Reference API
  slug: tu-delft-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tu-delft/openapi/tu-delft-reference-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Delft University of Technology Scopes
name_suffix: OAuth Scopes
note: TU Delft publishes no authorization scope vocabulary for any surface it operates. The only public institutional API, 4TU.ResearchData, authorizes with an opaque personal bearer token that carries no scope claims; there is no OAuth 2.0 authorization server, no OIDC discovery document, and no consent screen enumerating permissions. This file records the absence deliberately rather than leaving the slot empty — an empty scopes/ directory reads as "not checked", and this was checked.
oauth_evidence: false
overview: 'No OAuth 2.0 scopes were found for Delft University of Technology, and nothing on record shows it using OAuth 2.0: no flow, authorization server or token endpoint appears in its published security definitions or documentation.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Delft University of Technology
provider_slug: tu-delft
schemes: []
scope_count: 0
scope_names: []
scopes: []
slug: tu-delft-scopes
source_filename: tu-delft-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-08-19'\nmethod: probed\nsource: >-\n  https://data.4tu.nl/v2/account/articles (HTTP 403), djehuty docs/api.md, and a check for\n  https://data.4tu.nl/.well-known/openid-configuration and /.well-known/oauth-authorization-server\n  (both HTTP 404, \"This resource does not exist.\").\nx-operator: institution\nscopes_published: false\nnote: >-\n  TU Delft publishes no authorization scope vocabulary for any surface it operates. The only\n  public institutional API, 4TU.ResearchData, authorizes with an opaque personal bearer token\n  that carries no scope claims; there is no OAuth 2.0 authorization server, no OIDC discovery\n  document, and no consent screen enumerating permissions. This file records the absence\n  deliberately rather than leaving the slot empty — an empty scopes/ directory reads as\n  \"not checked\", and this was checked.\nscopes: []\nauthorization_model:\n  type: all-or-nothing-token\n  granularity: account\n  delegation: none\n  consent_surface:\
  \ none\n  revocation: Token can be revoked from the depositor dashboard; no programmatic revocation endpoint found.\n"
source_yaml_url: https://artifacts.apis.io/tu-delft/scopes/tu-delft-scopes.yml
summary_line: no OAuth scopes found
tags:
- University
- Higher Education
- Education
- Technical University
- Research Data
- Open Access
- Identity Federation
- Research Repository
- Research Computing
- 4TU.Federation
- Netherlands
- Europe
- Research
- Engineering
token_bound: false
token_urls: []
---
