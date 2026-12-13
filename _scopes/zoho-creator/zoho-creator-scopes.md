---
api_specs:
- filename: zoho-creator-bulk-insert-apis-api-openapi.yml
  format: yaml
  label: Zoho Creator Bulk Insert APIs API
  slug: zoho-creator-bulk-insert-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-creator/openapi/zoho-creator-bulk-insert-apis-api-openapi.yml
- filename: zoho-creator-bulk-read-apis-api-openapi.yml
  format: yaml
  label: Zoho Creator Bulk Read APIs API
  slug: zoho-creator-bulk-read-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-creator/openapi/zoho-creator-bulk-read-apis-api-openapi.yml
- filename: zoho-creator-data-apis-api-openapi.yml
  format: yaml
  label: Zoho Creator Data APIs API
  slug: zoho-creator-data-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-creator/openapi/zoho-creator-data-apis-api-openapi.yml
- filename: zoho-creator-file-apis-api-openapi.yml
  format: yaml
  label: Zoho Creator File APIs API
  slug: zoho-creator-file-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-creator/openapi/zoho-creator-file-apis-api-openapi.yml
- filename: zoho-creator-meta-apis-api-openapi.yml
  format: yaml
  label: Zoho Creator Meta APIs API
  slug: zoho-creator-meta-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-creator/openapi/zoho-creator-meta-apis-api-openapi.yml
- filename: zoho-creator-publish-apis-api-openapi.yml
  format: yaml
  label: Zoho Creator Publish APIs API
  slug: zoho-creator-publish-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-creator/openapi/zoho-creator-publish-apis-api-openapi.yml
authorization_urls:
- https://accounts.zoho.com/oauth/v2/auth?access_type=offline
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Zoho Creator Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Zoho Creator publishes 10 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Zoho Creator API on a user''s behalf.


  Tokens are issued from https://accounts.zoho.com/oauth/v2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Zoho Creator
provider_slug: zoho-creator
schemes:
- flows:
  - authorizationUrl: https://accounts.zoho.com/oauth/v2/auth?access_type=offline
    flow: authorizationCode
    tokenUrl: https://accounts.zoho.com/oauth/v2/token
  name: oauth2
  source: openapi/zoho-creator-bulk-insert-apis-api-openapi.yml
- flows:
  - authorizationUrl: https://accounts.zoho.com/oauth/v2/auth?access_type=offline
    flow: authorizationCode
    tokenUrl: https://accounts.zoho.com/oauth/v2/token
  name: oauth2
  source: openapi/zoho-creator-bulk-read-apis-api-openapi.yml
- flows:
  - authorizationUrl: https://accounts.zoho.com/oauth/v2/auth?access_type=offline
    flow: authorizationCode
    tokenUrl: https://accounts.zoho.com/oauth/v2/token
  name: oauth2
  source: openapi/zoho-creator-data-apis-api-openapi.yml
- flows:
  - authorizationUrl: https://accounts.zoho.com/oauth/v2/auth?access_type=offline
    flow: authorizationCode
    tokenUrl: https://accounts.zoho.com/oauth/v2/token
  name: oauth2
  source: openapi/zoho-creator-file-apis-api-openapi.yml
- flows:
  - authorizationUrl: https://accounts.zoho.com/oauth/v2/auth?access_type=offline
    flow: authorizationCode
    tokenUrl: https://accounts.zoho.com/oauth/v2/token
  name: oauth2
  source: openapi/zoho-creator-meta-apis-api-openapi.yml
- flows:
  - authorizationUrl: https://accounts.zoho.com/oauth/v2/auth?access_type=offline
    flow: authorizationCode
    tokenUrl: https://accounts.zoho.com/oauth/v2/token
  name: oauth2
  source: openapi/zoho-creator-publish-apis-api-openapi.yml
scope_count: 10
scope_names:
- ZohoCreator.bulk.CREATE
- ZohoCreator.bulk.READ
- ZohoCreator.dashboard.READ
- ZohoCreator.form.CREATE
- ZohoCreator.meta.application.READ
- ZohoCreator.meta.form.READ
- ZohoCreator.report.CREATE
- ZohoCreator.report.DELETE
- ZohoCreator.report.READ
- ZohoCreator.report.UPDATE
scopes:
- description: Create a bulk read or bulk insert job.
  flows:
  - authorizationCode
  scope: ZohoCreator.bulk.CREATE
- description: Check the status or download the result of a bulk read or bulk insert job.
  flows:
  - authorizationCode
  scope: ZohoCreator.bulk.READ
- description: Get applications.
  flows:
  - authorizationCode
  scope: ZohoCreator.dashboard.READ
- description: Add records to a form.
  flows:
  - authorizationCode
  scope: ZohoCreator.form.CREATE
- description: Get forms, reports in an application.
  flows:
  - authorizationCode
  scope: ZohoCreator.meta.application.READ
- description: Get list of fields in a form.
  flows:
  - authorizationCode
  scope: ZohoCreator.meta.form.READ
- description: Upload file to a record in a report.
  flows:
  - authorizationCode
  scope: ZohoCreator.report.CREATE
- description: Delete records in a report.
  flows:
  - authorizationCode
  scope: ZohoCreator.report.DELETE
- description: Get records and download file in a report.
  flows:
  - authorizationCode
  scope: ZohoCreator.report.READ
- description: Update records in a report.
  flows:
  - authorizationCode
  scope: ZohoCreator.report.UPDATE
slug: zoho-creator-scopes
source_filename: zoho-creator-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/zoho-creator-bulk-insert-apis-api-openapi.yml, openapi/zoho-creator-bulk-read-apis-api-openapi.yml,\n  openapi/zoho-creator-data-apis-api-openapi.yml, openapi/zoho-creator-file-apis-api-openapi.yml,\n  openapi/zoho-creator-meta-apis-api-openapi.yml, openapi/zoho-creator-publish-apis-api-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/zoho-creator-bulk-insert-apis-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.zoho.com/oauth/v2/auth?access_type=offline\n    tokenUrl: https://accounts.zoho.com/oauth/v2/token\n- name: oauth2\n  source: openapi/zoho-creator-bulk-read-apis-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.zoho.com/oauth/v2/auth?access_type=offline\n    tokenUrl: https://accounts.zoho.com/oauth/v2/token\n- name: oauth2\n  source: openapi/zoho-creator-data-apis-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n\
  \    authorizationUrl: https://accounts.zoho.com/oauth/v2/auth?access_type=offline\n    tokenUrl: https://accounts.zoho.com/oauth/v2/token\n- name: oauth2\n  source: openapi/zoho-creator-file-apis-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.zoho.com/oauth/v2/auth?access_type=offline\n    tokenUrl: https://accounts.zoho.com/oauth/v2/token\n- name: oauth2\n  source: openapi/zoho-creator-meta-apis-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.zoho.com/oauth/v2/auth?access_type=offline\n    tokenUrl: https://accounts.zoho.com/oauth/v2/token\n- name: oauth2\n  source: openapi/zoho-creator-publish-apis-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.zoho.com/oauth/v2/auth?access_type=offline\n    tokenUrl: https://accounts.zoho.com/oauth/v2/token\nscopes:\n- scope: ZohoCreator.bulk.CREATE\n  description: Create a bulk read or bulk insert job.\n  flows:\n\
  \  - authorizationCode\n  sources:\n  - openapi/zoho-creator-bulk-insert-apis-api-openapi.yml\n  - openapi/zoho-creator-bulk-read-apis-api-openapi.yml\n  - openapi/zoho-creator-data-apis-api-openapi.yml\n  - openapi/zoho-creator-file-apis-api-openapi.yml\n  - openapi/zoho-creator-meta-apis-api-openapi.yml\n  - openapi/zoho-creator-publish-apis-api-openapi.yml\n- scope: ZohoCreator.bulk.READ\n  description: Check the status or download the result of a bulk read or bulk insert job.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/zoho-creator-bulk-insert-apis-api-openapi.yml\n  - openapi/zoho-creator-bulk-read-apis-api-openapi.yml\n  - openapi/zoho-creator-data-apis-api-openapi.yml\n  - openapi/zoho-creator-file-apis-api-openapi.yml\n  - openapi/zoho-creator-meta-apis-api-openapi.yml\n  - openapi/zoho-creator-publish-apis-api-openapi.yml\n- scope: ZohoCreator.dashboard.READ\n  description: Get applications.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/zoho-creator-bulk-insert-apis-api-openapi.yml\n\
  \  - openapi/zoho-creator-bulk-read-apis-api-openapi.yml\n  - openapi/zoho-creator-data-apis-api-openapi.yml\n  - openapi/zoho-creator-file-apis-api-openapi.yml\n  - openapi/zoho-creator-meta-apis-api-openapi.yml\n  - openapi/zoho-creator-publish-apis-api-openapi.yml\n- scope: ZohoCreator.form.CREATE\n  description: Add records to a form.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/zoho-creator-bulk-insert-apis-api-openapi.yml\n  - openapi/zoho-creator-bulk-read-apis-api-openapi.yml\n  - openapi/zoho-creator-data-apis-api-openapi.yml\n  - openapi/zoho-creator-file-apis-api-openapi.yml\n  - openapi/zoho-creator-meta-apis-api-openapi.yml\n  - openapi/zoho-creator-publish-apis-api-openapi.yml\n- scope: ZohoCreator.meta.application.READ\n  description: Get forms, reports in an application.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/zoho-creator-bulk-insert-apis-api-openapi.yml\n  - openapi/zoho-creator-bulk-read-apis-api-openapi.yml\n  - openapi/zoho-creator-data-apis-api-openapi.yml\n\
  \  - openapi/zoho-creator-file-apis-api-openapi.yml\n  - openapi/zoho-creator-meta-apis-api-openapi.yml\n  - openapi/zoho-creator-publish-apis-api-openapi.yml\n- scope: ZohoCreator.meta.form.READ\n  description: Get list of fields in a form.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/zoho-creator-bulk-insert-apis-api-openapi.yml\n  - openapi/zoho-creator-bulk-read-apis-api-openapi.yml\n  - openapi/zoho-creator-data-apis-api-openapi.yml\n  - openapi/zoho-creator-file-apis-api-openapi.yml\n  - openapi/zoho-creator-meta-apis-api-openapi.yml\n  - openapi/zoho-creator-publish-apis-api-openapi.yml\n- scope: ZohoCreator.report.CREATE\n  description: Upload file to a record in a report.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/zoho-creator-bulk-insert-apis-api-openapi.yml\n  - openapi/zoho-creator-bulk-read-apis-api-openapi.yml\n  - openapi/zoho-creator-data-apis-api-openapi.yml\n  - openapi/zoho-creator-file-apis-api-openapi.yml\n  - openapi/zoho-creator-meta-apis-api-openapi.yml\n\
  \  - openapi/zoho-creator-publish-apis-api-openapi.yml\n- scope: ZohoCreator.report.DELETE\n  description: Delete records in a report.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/zoho-creator-bulk-insert-apis-api-openapi.yml\n  - openapi/zoho-creator-bulk-read-apis-api-openapi.yml\n  - openapi/zoho-creator-data-apis-api-openapi.yml\n  - openapi/zoho-creator-file-apis-api-openapi.yml\n  - openapi/zoho-creator-meta-apis-api-openapi.yml\n  - openapi/zoho-creator-publish-apis-api-openapi.yml\n- scope: ZohoCreator.report.READ\n  description: Get records and download file in a report.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/zoho-creator-bulk-insert-apis-api-openapi.yml\n  - openapi/zoho-creator-bulk-read-apis-api-openapi.yml\n  - openapi/zoho-creator-data-apis-api-openapi.yml\n  - openapi/zoho-creator-file-apis-api-openapi.yml\n  - openapi/zoho-creator-meta-apis-api-openapi.yml\n  - openapi/zoho-creator-publish-apis-api-openapi.yml\n- scope: ZohoCreator.report.UPDATE\n\
  \  description: Update records in a report.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/zoho-creator-bulk-insert-apis-api-openapi.yml\n  - openapi/zoho-creator-bulk-read-apis-api-openapi.yml\n  - openapi/zoho-creator-data-apis-api-openapi.yml\n  - openapi/zoho-creator-file-apis-api-openapi.yml\n  - openapi/zoho-creator-meta-apis-api-openapi.yml\n  - openapi/zoho-creator-publish-apis-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/zoho-creator/scopes/zoho-creator-scopes.yml
summary_line: 10 scopes · authorizationCode
tags:
- Low-Code
- Application Development
- No-Code
- Forms
- Records
- Workflows
- Database
- CRUD
- Business Applications
token_bound: false
token_urls:
- https://accounts.zoho.com/oauth/v2/token
---
