---
api_specs:
- filename: zoho-writer-combine-api-openapi.yml
  format: yaml
  label: Zoho Writer Combine API
  slug: zoho-writer-combine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-writer/openapi/zoho-writer-combine-api-openapi.yml
- filename: zoho-writer-documents-api-openapi.yml
  format: yaml
  label: Zoho Writer Documents API
  slug: zoho-writer-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-writer/openapi/zoho-writer-documents-api-openapi.yml
- filename: zoho-writer-merge-api-openapi.yml
  format: yaml
  label: Zoho Writer Merge API
  slug: zoho-writer-merge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-writer/openapi/zoho-writer-merge-api-openapi.yml
- filename: zoho-writer-signatures-api-openapi.yml
  format: yaml
  label: Zoho Writer Signatures API
  slug: zoho-writer-signatures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-writer/openapi/zoho-writer-signatures-api-openapi.yml
- filename: zoho-writer-templates-api-openapi.yml
  format: yaml
  label: Zoho Writer Templates API
  slug: zoho-writer-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-writer/openapi/zoho-writer-templates-api-openapi.yml
- filename: zoho-writer-translation-api-openapi.yml
  format: yaml
  label: Zoho Writer Translation API
  slug: zoho-writer-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-writer/openapi/zoho-writer-translation-api-openapi.yml
- filename: zoho-writer-publish-api-openapi.yml
  format: yaml
  label: Zoho Writer Publish API
  slug: zoho-writer-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-writer/openapi/zoho-writer-publish-api-openapi.yml
- filename: zoho-writer-sign-api-openapi.yml
  format: yaml
  label: Zoho Writer Sign API
  slug: zoho-writer-sign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-writer/openapi/zoho-writer-sign-api-openapi.yml
authorization_urls:
- https://accounts.zoho.com/oauth/v2/auth
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Zoho Writer Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Zoho Writer publishes 6 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Zoho Writer API on a user''s behalf.


  Tokens are issued from https://accounts.zoho.com/oauth/v2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Zoho Writer
provider_slug: zoho-writer
schemes:
- description: OAuth 2.0 authentication. Refer to https://www.zoho.com/writer/help/api/v1/oauth-2.html for setup.
  flows:
  - authorizationUrl: https://accounts.zoho.com/oauth/v2/auth
    flow: authorizationCode
    tokenUrl: https://accounts.zoho.com/oauth/v2/token
  name: OAuth2
  source: openapi/zoho-writer-combine-api-openapi.yml
- description: OAuth 2.0 authentication. Refer to https://www.zoho.com/writer/help/api/v1/oauth-2.html for setup.
  flows:
  - authorizationUrl: https://accounts.zoho.com/oauth/v2/auth
    flow: authorizationCode
    tokenUrl: https://accounts.zoho.com/oauth/v2/token
  name: OAuth2
  source: openapi/zoho-writer-documents-api-openapi.yml
- description: OAuth 2.0 authentication. Refer to https://www.zoho.com/writer/help/api/v1/oauth-2.html for setup.
  flows:
  - authorizationUrl: https://accounts.zoho.com/oauth/v2/auth
    flow: authorizationCode
    tokenUrl: https://accounts.zoho.com/oauth/v2/token
  name: OAuth2
  source: openapi/zoho-writer-merge-api-openapi.yml
- description: OAuth 2.0 authentication. Refer to https://www.zoho.com/writer/help/api/v1/oauth-2.html for setup.
  flows:
  - authorizationUrl: https://accounts.zoho.com/oauth/v2/auth
    flow: authorizationCode
    tokenUrl: https://accounts.zoho.com/oauth/v2/token
  name: OAuth2
  source: openapi/zoho-writer-signatures-api-openapi.yml
scope_count: 6
scope_names:
- WorkDrive.files.ALL
- WorkDrive.organization.ALL
- WorkDrive.workspace.ALL
- ZohoPC.files.ALL
- ZohoWriter.documentEditor.ALL
- ZohoWriter.merge.ALL
scopes:
- description: Access to WorkDrive files
  flows:
  - authorizationCode
  scope: WorkDrive.files.ALL
- description: Organization-level WorkDrive access
  flows:
  - authorizationCode
  scope: WorkDrive.organization.ALL
- description: Workspace-level WorkDrive access
  flows:
  - authorizationCode
  scope: WorkDrive.workspace.ALL
- description: Access to Zoho personal cloud files
  flows:
  - authorizationCode
  scope: ZohoPC.files.ALL
- description: Full access to document editor operations
  flows:
  - authorizationCode
  scope: ZohoWriter.documentEditor.ALL
- description: Full access to merge operations
  flows:
  - authorizationCode
  scope: ZohoWriter.merge.ALL
slug: zoho-writer-scopes
source_filename: zoho-writer-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/zoho-writer-combine-api-openapi.yml, openapi/zoho-writer-documents-api-openapi.yml,\n  openapi/zoho-writer-merge-api-openapi.yml, openapi/zoho-writer-signatures-api-openapi.yml\nschemes:\n- name: OAuth2\n  source: openapi/zoho-writer-combine-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.zoho.com/oauth/v2/auth\n    tokenUrl: https://accounts.zoho.com/oauth/v2/token\n  description: OAuth 2.0 authentication. Refer to https://www.zoho.com/writer/help/api/v1/oauth-2.html\n    for setup.\n- name: OAuth2\n  source: openapi/zoho-writer-documents-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.zoho.com/oauth/v2/auth\n    tokenUrl: https://accounts.zoho.com/oauth/v2/token\n  description: OAuth 2.0 authentication. Refer to https://www.zoho.com/writer/help/api/v1/oauth-2.html\n    for setup.\n- name: OAuth2\n  source: openapi/zoho-writer-merge-api-openapi.yml\n\
  \  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.zoho.com/oauth/v2/auth\n    tokenUrl: https://accounts.zoho.com/oauth/v2/token\n  description: OAuth 2.0 authentication. Refer to https://www.zoho.com/writer/help/api/v1/oauth-2.html\n    for setup.\n- name: OAuth2\n  source: openapi/zoho-writer-signatures-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.zoho.com/oauth/v2/auth\n    tokenUrl: https://accounts.zoho.com/oauth/v2/token\n  description: OAuth 2.0 authentication. Refer to https://www.zoho.com/writer/help/api/v1/oauth-2.html\n    for setup.\nscopes:\n- scope: WorkDrive.files.ALL\n  description: Access to WorkDrive files\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/zoho-writer-combine-api-openapi.yml\n  - openapi/zoho-writer-documents-api-openapi.yml\n  - openapi/zoho-writer-merge-api-openapi.yml\n  - openapi/zoho-writer-signatures-api-openapi.yml\n- scope: WorkDrive.organization.ALL\n  description:\
  \ Organization-level WorkDrive access\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/zoho-writer-combine-api-openapi.yml\n  - openapi/zoho-writer-documents-api-openapi.yml\n  - openapi/zoho-writer-merge-api-openapi.yml\n  - openapi/zoho-writer-signatures-api-openapi.yml\n- scope: WorkDrive.workspace.ALL\n  description: Workspace-level WorkDrive access\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/zoho-writer-combine-api-openapi.yml\n  - openapi/zoho-writer-documents-api-openapi.yml\n  - openapi/zoho-writer-merge-api-openapi.yml\n  - openapi/zoho-writer-signatures-api-openapi.yml\n- scope: ZohoPC.files.ALL\n  description: Access to Zoho personal cloud files\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/zoho-writer-combine-api-openapi.yml\n  - openapi/zoho-writer-documents-api-openapi.yml\n  - openapi/zoho-writer-merge-api-openapi.yml\n  - openapi/zoho-writer-signatures-api-openapi.yml\n- scope: ZohoWriter.documentEditor.ALL\n  description: Full access\
  \ to document editor operations\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/zoho-writer-combine-api-openapi.yml\n  - openapi/zoho-writer-documents-api-openapi.yml\n  - openapi/zoho-writer-merge-api-openapi.yml\n  - openapi/zoho-writer-signatures-api-openapi.yml\n- scope: ZohoWriter.merge.ALL\n  description: Full access to merge operations\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/zoho-writer-combine-api-openapi.yml\n  - openapi/zoho-writer-documents-api-openapi.yml\n  - openapi/zoho-writer-merge-api-openapi.yml\n  - openapi/zoho-writer-signatures-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/zoho-writer/scopes/zoho-writer-scopes.yml
summary_line: 6 scopes · authorizationCode
tags:
- Documents
- Word Processor
- Mail Merge
- Document Generation
- E-Signature
- Zoho
- Office Suite
- Automation
token_bound: false
token_urls:
- https://accounts.zoho.com/oauth/v2/token
---
