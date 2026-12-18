---
api_specs:
- filename: elastifile-com-auth-api-openapi.yml
  format: yaml
  label: Elastifile Auth API
  slug: elastifile-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastifile-com/openapi/elastifile-com-auth-api-openapi.yml
- filename: elastifile-com-projects-api-openapi.yml
  format: yaml
  label: Elastifile Projects API
  slug: elastifile-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastifile-com/openapi/elastifile-com-projects-api-openapi.yml
- filename: elastifile-com-projects-project-events-api-openapi.yml
  format: yaml
  label: Elastifile Projects/<project>/events API
  slug: elastifile-com-projects-project-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastifile-com/openapi/elastifile-com-projects-project-events-api-openapi.yml
- filename: elastifile-com-projects-project-instances-api-openapi.yml
  format: yaml
  label: Elastifile Projects/<project>/instances API
  slug: elastifile-com-projects-project-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastifile-com/openapi/elastifile-com-projects-project-instances-api-openapi.yml
- filename: elastifile-com-projects-project-operation-api-openapi.yml
  format: yaml
  label: Elastifile Projects/<project>/operation API
  slug: elastifile-com-projects-project-operation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastifile-com/openapi/elastifile-com-projects-project-operation-api-openapi.yml
- filename: elastifile-com-projects-project-service-class-api-openapi.yml
  format: yaml
  label: Elastifile Projects/<project>/service Class API
  slug: elastifile-com-projects-project-service-class-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastifile-com/openapi/elastifile-com-projects-project-service-class-api-openapi.yml
- filename: elastifile-com-projects-project-snapshots-api-openapi.yml
  format: yaml
  label: Elastifile Projects/<project>/snapshots API
  slug: elastifile-com-projects-project-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastifile-com/openapi/elastifile-com-projects-project-snapshots-api-openapi.yml
- filename: elastifile-com-regions-api-openapi.yml
  format: yaml
  label: Elastifile Regions API
  slug: elastifile-com-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastifile-com/openapi/elastifile-com-regions-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- implicit
kind: oauth-scopes
layout: scope
method: none
name: Elastifile Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Elastifile uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Elastifile
provider_slug: elastifile-com
schemes:
- flows:
  - flow: implicit
  name: cloud-console-partner-local
  source: openapi/elastifile-com-efaas-v2-openapi.yml
- flows:
  - flow: implicit
  name: cloud-console-partner
  source: openapi/elastifile-com-efaas-v2-openapi.yml
- flows:
  - flow: implicit
  name: cloud-console-partner-autopush
  source: openapi/elastifile-com-efaas-v2-openapi.yml
- flows:
  - flow: implicit
  name: google-id
  source: openapi/elastifile-com-efaas-v2-openapi.yml
scope_count: 0
scope_names: []
scopes: []
slug: elastifile-com-scopes
source_filename: elastifile-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: none\nsource: openapi/elastifile-com-efaas-v2-openapi.yml\nschemes:\n- name: cloud-console-partner-local\n  source: openapi/elastifile-com-efaas-v2-openapi.yml\n  flows:\n  - flow: implicit\n- name: cloud-console-partner\n  source: openapi/elastifile-com-efaas-v2-openapi.yml\n  flows:\n  - flow: implicit\n- name: cloud-console-partner-autopush\n  source: openapi/elastifile-com-efaas-v2-openapi.yml\n  flows:\n  - flow: implicit\n- name: google-id\n  source: openapi/elastifile-com-efaas-v2-openapi.yml\n  flows:\n  - flow: implicit\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/elastifile-com/scopes/elastifile-com-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Company
- Cloud Storage
- File Storage
- Enterprise Storage
- Acquired
- Google Cloud
token_bound: false
token_urls: []
---
