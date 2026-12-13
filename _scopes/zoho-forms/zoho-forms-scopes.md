---
api_specs:
- filename: zoho-forms-forms-api-openapi.yml
  format: yaml
  label: Zoho Forms Forms API
  slug: zoho-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-forms/openapi/zoho-forms-forms-api-openapi.yml
- filename: zoho-forms-records-api-openapi.yml
  format: yaml
  label: Zoho Forms Records API
  slug: zoho-forms-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-forms/openapi/zoho-forms-records-api-openapi.yml
- filename: zoho-forms-reports-api-openapi.yml
  format: yaml
  label: Zoho Forms Reports API
  slug: zoho-forms-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-forms/openapi/zoho-forms-reports-api-openapi.yml
- filename: zoho-forms-files-api-openapi.yml
  format: yaml
  label: Zoho Forms Files API
  slug: zoho-forms-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-forms/openapi/zoho-forms-files-api-openapi.yml
authorization_urls:
- https://accounts.zoho.com/oauth/v2/auth
description: ''
docs: https://www.zoho.com/forms/help/restapi/v1/oauth/
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Zoho Forms Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Zoho Forms publishes 10 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Zoho Forms API on a user''s behalf.


  Tokens are issued from https://accounts.zoho.com/oauth/v2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Zoho Forms
provider_slug: zoho-forms
schemes:
- flows:
  - authorizationUrl: https://accounts.zoho.com/oauth/v2/auth
    flow: authorizationCode
    tokenUrl: https://accounts.zoho.com/oauth/v2/token
  name: Zoho_Auth
  source: openapi/zoho-forms-files-api-openapi.yml
- flows:
  - authorizationUrl: https://accounts.zoho.com/oauth/v2/auth
    flow: authorizationCode
    tokenUrl: https://accounts.zoho.com/oauth/v2/token
  name: Zoho_Auth
  source: openapi/zoho-forms-forms-api-openapi.yml
- flows:
  - authorizationUrl: https://accounts.zoho.com/oauth/v2/auth
    flow: authorizationCode
    tokenUrl: https://accounts.zoho.com/oauth/v2/token
  name: Zoho_Auth
  source: openapi/zoho-forms-records-api-openapi.yml
- flows:
  - authorizationUrl: https://accounts.zoho.com/oauth/v2/auth
    flow: authorizationCode
    tokenUrl: https://accounts.zoho.com/oauth/v2/token
  name: Zoho_Auth
  source: openapi/zoho-forms-reports-api-openapi.yml
scope_count: 10
scope_names:
- ZohoFiles.files.READ
- ZohoFiles.files.WRITE
- ZohoForms.api.files.CREATE
- ZohoForms.api.files.READ
- ZohoForms.api.forms.CREATE
- ZohoForms.api.forms.DELETE
- ZohoForms.api.forms.READ
- ZohoForms.api.forms.UPDATE
- ZohoForms.api.records.CREATE
- ZohoForms.api.records.READ
scopes:
- description: Read files in Zoho Files for form attachments.
  flows:
  - authorizationCode
  scope: ZohoFiles.files.READ
- description: Write files in Zoho Files for form attachments.
  flows:
  - authorizationCode
  scope: ZohoFiles.files.WRITE
- description: Upload files for File Upload, Image Upload and Media Upload fields.
  flows:
  - authorizationCode
  scope: ZohoForms.api.files.CREATE
- description: Download files attached to form records.
  flows:
  - authorizationCode
  scope: ZohoForms.api.files.READ
- description: Create forms, pages and fields, and duplicate fields.
  flows:
  - authorizationCode
  scope: ZohoForms.api.forms.CREATE
- description: Delete pages.
  flows:
  - authorizationCode
  scope: ZohoForms.api.forms.DELETE
- description: List forms, read form metadata, pages and fields, list form reports.
  flows:
  - authorizationCode
  scope: ZohoForms.api.forms.READ
- description: Update form properties, pages and fields, and change field order.
  flows:
  - authorizationCode
  scope: ZohoForms.api.forms.UPDATE
- description: Submit new form records.
  flows:
  - authorizationCode
  scope: ZohoForms.api.records.CREATE
- description: List and fetch form records, list and search report records.
  flows:
  - authorizationCode
  scope: ZohoForms.api.records.READ
slug: zoho-forms-scopes
source_filename: zoho-forms-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://www.zoho.com/forms/help/restapi/v1/oauth/\nschemes:\n- name: Zoho_Auth\n  source: openapi/zoho-forms-files-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.zoho.com/oauth/v2/auth\n    tokenUrl: https://accounts.zoho.com/oauth/v2/token\n- name: Zoho_Auth\n  source: openapi/zoho-forms-forms-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.zoho.com/oauth/v2/auth\n    tokenUrl: https://accounts.zoho.com/oauth/v2/token\n- name: Zoho_Auth\n  source: openapi/zoho-forms-records-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.zoho.com/oauth/v2/auth\n    tokenUrl: https://accounts.zoho.com/oauth/v2/token\n- name: Zoho_Auth\n  source: openapi/zoho-forms-reports-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.zoho.com/oauth/v2/auth\n    tokenUrl:\
  \ https://accounts.zoho.com/oauth/v2/token\nscopes:\n- scope: ZohoFiles.files.READ\n  description: Read files in Zoho Files for form attachments.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/zoho-forms-files-api-openapi.yml\n- scope: ZohoFiles.files.WRITE\n  description: Write files in Zoho Files for form attachments.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/zoho-forms-files-api-openapi.yml\n- scope: ZohoForms.api.files.CREATE\n  description: Upload files for File Upload, Image Upload and Media Upload fields.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/zoho-forms-files-api-openapi.yml\n- scope: ZohoForms.api.files.READ\n  description: Download files attached to form records.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/zoho-forms-files-api-openapi.yml\n- scope: ZohoForms.api.forms.CREATE\n  description: Create forms, pages and fields, and duplicate fields.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/zoho-forms-files-api-openapi.yml\n\
  \  - openapi/zoho-forms-forms-api-openapi.yml\n  - openapi/zoho-forms-records-api-openapi.yml\n  - openapi/zoho-forms-reports-api-openapi.yml\n- scope: ZohoForms.api.forms.DELETE\n  description: Delete pages.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/zoho-forms-files-api-openapi.yml\n  - openapi/zoho-forms-forms-api-openapi.yml\n  - openapi/zoho-forms-records-api-openapi.yml\n  - openapi/zoho-forms-reports-api-openapi.yml\n- scope: ZohoForms.api.forms.READ\n  description: List forms, read form metadata, pages and fields, list form reports.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/zoho-forms-files-api-openapi.yml\n  - openapi/zoho-forms-forms-api-openapi.yml\n  - openapi/zoho-forms-records-api-openapi.yml\n  - openapi/zoho-forms-reports-api-openapi.yml\n- scope: ZohoForms.api.forms.UPDATE\n  description: Update form properties, pages and fields, and change field order.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/zoho-forms-files-api-openapi.yml\n\
  \  - openapi/zoho-forms-forms-api-openapi.yml\n  - openapi/zoho-forms-records-api-openapi.yml\n  - openapi/zoho-forms-reports-api-openapi.yml\n- scope: ZohoForms.api.records.CREATE\n  description: Submit new form records.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/zoho-forms-files-api-openapi.yml\n  - openapi/zoho-forms-forms-api-openapi.yml\n  - openapi/zoho-forms-records-api-openapi.yml\n  - openapi/zoho-forms-reports-api-openapi.yml\n- scope: ZohoForms.api.records.READ\n  description: List and fetch form records, list and search report records.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/zoho-forms-files-api-openapi.yml\n  - openapi/zoho-forms-forms-api-openapi.yml\n  - openapi/zoho-forms-records-api-openapi.yml\n  - openapi/zoho-forms-reports-api-openapi.yml\ndocs: https://www.zoho.com/forms/help/restapi/v1/oauth/\n"
source_yaml_url: https://artifacts.apis.io/zoho-forms/scopes/zoho-forms-scopes.yml
summary_line: 10 scopes · authorizationCode
tags:
- Forms
- Form Builder
- Surveys
- Data Collection
- Workflow Automation
- No-Code
- Zoho
token_bound: false
token_urls:
- https://accounts.zoho.com/oauth/v2/token
---
