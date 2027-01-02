---
api_specs:
- filename: marq-approvals-api-openapi.yml
  format: yaml
  label: Marq Approvals API
  slug: marq-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-approvals-api-openapi.yml
- filename: marq-datasetgrants-api-openapi.yml
  format: yaml
  label: Marq Data Set Grants API
  slug: marq-datasetgrants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-datasetgrants-api-openapi.yml
- filename: marq-exportjobs-api-openapi.yml
  format: yaml
  label: Marq Export Jobs API
  slug: marq-exportjobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-exportjobs-api-openapi.yml
- filename: marq-folders-api-openapi.yml
  format: yaml
  label: Marq Folders API
  slug: marq-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-folders-api-openapi.yml
- filename: marq-print-api-openapi.yml
  format: yaml
  label: Marq Print API
  slug: marq-print-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-print-api-openapi.yml
- filename: marq-projects-api-openapi.yml
  format: yaml
  label: Marq Projects API
  slug: marq-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-projects-api-openapi.yml
- filename: marq-sourcegrants-api-openapi.yml
  format: yaml
  label: Marq Source Grants API
  slug: marq-sourcegrants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-sourcegrants-api-openapi.yml
- filename: marq-template-categories-api-openapi.yml
  format: yaml
  label: Marq Template Categories API
  slug: marq-template-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-template-categories-api-openapi.yml
- filename: marq-templates-api-openapi.yml
  format: yaml
  label: Marq Templates API
  slug: marq-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-templates-api-openapi.yml
- filename: marq-token-api-openapi.yml
  format: yaml
  label: Marq Token API
  slug: marq-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-token-api-openapi.yml
- filename: marq-users-api-openapi.yml
  format: yaml
  label: Marq Users API
  slug: marq-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-users-api-openapi.yml
- filename: marq-webhooks-api-openapi.yml
  format: yaml
  label: Marq Webhooks API
  slug: marq-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-webhooks-api-openapi.yml
- filename: marq-data-sources-api-openapi.yml
  format: yaml
  label: Marq Data Sources API
  slug: marq-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-data-sources-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: none
name: Marq Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Marq uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://example.com/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Marq
provider_slug: marq
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://example.com/oauth2/token
  name: sec0
  source: openapi/marq-create-access-token-api-openapi.yml
- flows:
  - flow: clientCredentials
    tokenUrl: https://example.com/oauth2/token
  name: sec0
  source: openapi/marq-data-services-api-openapi.yml
- flows:
  - flow: clientCredentials
    tokenUrl: https://example.com/oauth2/token
  name: sec0
  source: openapi/marq-scim-api-openapi.yml
- flows:
  - flow: clientCredentials
    tokenUrl: https://example.com/oauth2/token
  name: sec0
  source: openapi/marq-v1-api-openapi.yml
- flows:
  - flow: clientCredentials
    tokenUrl: https://example.com/oauth2/token
  name: sec0
  source: openapi/marq-webhooks-api-openapi.yml
scope_count: 0
scope_names: []
scopes: []
slug: marq-scopes
source_filename: marq-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: none\nsource: openapi/marq-create-access-token-api-openapi.yml, openapi/marq-data-services-api-openapi.yml,\n  openapi/marq-scim-api-openapi.yml, openapi/marq-v1-api-openapi.yml, openapi/marq-webhooks-api-openapi.yml\nschemes:\n- name: sec0\n  source: openapi/marq-create-access-token-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://example.com/oauth2/token\n- name: sec0\n  source: openapi/marq-data-services-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://example.com/oauth2/token\n- name: sec0\n  source: openapi/marq-scim-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://example.com/oauth2/token\n- name: sec0\n  source: openapi/marq-v1-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://example.com/oauth2/token\n- name: sec0\n  source: openapi/marq-webhooks-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://example.com/oauth2/token\n\
  scopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/marq/scopes/marq-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Company
- Brands
- Software-as-a-Service
- Design
- Marketing
token_bound: false
token_urls:
- https://example.com/oauth2/token
---
