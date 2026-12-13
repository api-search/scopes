---
api_specs:
- filename: apis-guru-apis-api-openapi.yml
  format: yaml
  label: APIs.guru APIs API
  slug: apis-guru-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apis-guru/openapi/apis-guru-apis-api-openapi.yml
- filename: apis-guru-documents-api-openapi.yml
  format: yaml
  label: APIs.guru Documents API
  slug: apis-guru-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apis-guru/openapi/apis-guru-documents-api-openapi.yml
authorization_urls:
- https://accounts.google.com/o/oauth2/auth
description: ''
docs: ''
flows:
- implicit
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: APIs.guru Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'APIs.guru publishes 5 OAuth 2.0 scopes via the implicit and authorizationCode flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the APIs.guru API on a user''s behalf.


  Tokens are issued from https://accounts.google.com/o/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: APIs.guru
provider_slug: apis-guru
schemes:
- description: Oauth 2.0 implicit authentication
  flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/auth
    flow: implicit
  name: Oauth2
  source: openapi/apis-guru-documents-api-openapi.yml
- description: Oauth 2.0 authorizationCode authentication
  flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://accounts.google.com/o/oauth2/token
  name: Oauth2c
  source: openapi/apis-guru-documents-api-openapi.yml
scope_count: 5
scope_names:
- https://www.googleapis.com/auth/documents
- https://www.googleapis.com/auth/documents.readonly
- https://www.googleapis.com/auth/drive
- https://www.googleapis.com/auth/drive.file
- https://www.googleapis.com/auth/drive.readonly
scopes:
- description: See, edit, create, and delete all your Google Docs documents
  flows:
  - authorizationCode
  - implicit
  scope: https://www.googleapis.com/auth/documents
- description: See all your Google Docs documents
  flows:
  - authorizationCode
  - implicit
  scope: https://www.googleapis.com/auth/documents.readonly
- description: See, edit, create, and delete all of your Google Drive files
  flows:
  - authorizationCode
  - implicit
  scope: https://www.googleapis.com/auth/drive
- description: See, edit, create, and delete only the specific Google Drive files you use with this app
  flows:
  - authorizationCode
  - implicit
  scope: https://www.googleapis.com/auth/drive.file
- description: See and download all your Google Drive files
  flows:
  - authorizationCode
  - implicit
  scope: https://www.googleapis.com/auth/drive.readonly
slug: apis-guru-scopes
source_filename: apis-guru-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: derived\nsource: openapi/apis-guru-documents-api-openapi.yml\nschemes:\n- name: Oauth2\n  source: openapi/apis-guru-documents-api-openapi.yml\n  flows:\n  - flow: implicit\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n  description: Oauth 2.0 implicit authentication\n- name: Oauth2c\n  source: openapi/apis-guru-documents-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n    tokenUrl: https://accounts.google.com/o/oauth2/token\n  description: Oauth 2.0 authorizationCode authentication\nscopes:\n- scope: https://www.googleapis.com/auth/documents\n  description: See, edit, create, and delete all your Google Docs documents\n  flows:\n  - authorizationCode\n  - implicit\n  sources:\n  - openapi/apis-guru-documents-api-openapi.yml\n- scope: https://www.googleapis.com/auth/documents.readonly\n  description: See all your Google Docs documents\n  flows:\n  - authorizationCode\n\
  \  - implicit\n  sources:\n  - openapi/apis-guru-documents-api-openapi.yml\n- scope: https://www.googleapis.com/auth/drive\n  description: See, edit, create, and delete all of your Google Drive files\n  flows:\n  - authorizationCode\n  - implicit\n  sources:\n  - openapi/apis-guru-documents-api-openapi.yml\n- scope: https://www.googleapis.com/auth/drive.file\n  description: See, edit, create, and delete only the specific Google Drive files you use with\n    this app\n  flows:\n  - authorizationCode\n  - implicit\n  sources:\n  - openapi/apis-guru-documents-api-openapi.yml\n- scope: https://www.googleapis.com/auth/drive.readonly\n  description: See and download all your Google Drive files\n  flows:\n  - authorizationCode\n  - implicit\n  sources:\n  - openapi/apis-guru-documents-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/apis-guru/scopes/apis-guru-scopes.yml
summary_line: 5 scopes · implicit/authorizationCode
tags:
- API Catalog
- API Directory
- API Discovery
- Community
- GraphQL
- Open Source
- OpenAPI
token_bound: false
token_urls:
- https://accounts.google.com/o/oauth2/token
---
