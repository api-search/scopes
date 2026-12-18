---
api_specs:
- filename: diversion-analytics-api-openapi.yml
  format: yaml
  label: Diversion Analytics API
  slug: diversion-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-analytics-api-openapi.yml
- filename: diversion-authentication-api-openapi.yml
  format: yaml
  label: Diversion Authentication API
  slug: diversion-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-authentication-api-openapi.yml
- filename: diversion-collaborators-api-openapi.yml
  format: yaml
  label: Diversion Collaborators API
  slug: diversion-collaborators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-collaborators-api-openapi.yml
- filename: diversion-debug-api-openapi.yml
  format: yaml
  label: Diversion Debug API
  slug: diversion-debug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-debug-api-openapi.yml
- filename: diversion-file-mutation-api-openapi.yml
  format: yaml
  label: Diversion File Mutation API
  slug: diversion-file-mutation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-file-mutation-api-openapi.yml
- filename: diversion-github-app-integration-api-openapi.yml
  format: yaml
  label: Diversion Github App Integration API
  slug: diversion-github-app-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-github-app-integration-api-openapi.yml
- filename: diversion-repository-branch-manipulation-api-openapi.yml
  format: yaml
  label: Diversion Repository Branch Manipulation API
  slug: diversion-repository-branch-manipulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-branch-manipulation-api-openapi.yml
- filename: diversion-repository-commit-manipulation-api-openapi.yml
  format: yaml
  label: Diversion Repository Commit Manipulation API
  slug: diversion-repository-commit-manipulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-commit-manipulation-api-openapi.yml
- filename: diversion-repository-content-comparison-api-openapi.yml
  format: yaml
  label: Diversion Repository Content Comparison API
  slug: diversion-repository-content-comparison-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-content-comparison-api-openapi.yml
- filename: diversion-repository-management-api-openapi.yml
  format: yaml
  label: Diversion Repository Management API
  slug: diversion-repository-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-management-api-openapi.yml
- filename: diversion-repository-manipulation-api-openapi.yml
  format: yaml
  label: Diversion Repository Manipulation API
  slug: diversion-repository-manipulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-manipulation-api-openapi.yml
- filename: diversion-repository-merge-manipulation-api-openapi.yml
  format: yaml
  label: Diversion Repository Merge Manipulation API
  slug: diversion-repository-merge-manipulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-merge-manipulation-api-openapi.yml
- filename: diversion-repository-shelves-manipulation-api-openapi.yml
  format: yaml
  label: Diversion Repository Shelves Manipulation API
  slug: diversion-repository-shelves-manipulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-shelves-manipulation-api-openapi.yml
- filename: diversion-repository-tag-manipulation-api-openapi.yml
  format: yaml
  label: Diversion Repository Tag Manipulation API
  slug: diversion-repository-tag-manipulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-tag-manipulation-api-openapi.yml
- filename: diversion-repository-workspace-manipulation-api-openapi.yml
  format: yaml
  label: Diversion Repository Workspace Manipulation API
  slug: diversion-repository-workspace-manipulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-workspace-manipulation-api-openapi.yml
- filename: diversion-support-api-openapi.yml
  format: yaml
  label: Diversion Support API
  slug: diversion-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-support-api-openapi.yml
authorization_urls:
- https://auth.diversion.dev/oauth2/authorize
description: ''
docs: ''
flows:
- implicit
kind: oauth-scopes
layout: scope
method: derived
name: Diversion Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Diversion publishes 3 OAuth 2.0 scopes via the implicit flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Diversion API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Diversion
provider_slug: diversion
schemes:
- description: This API uses OAuth 2 with the implicit grant flow
  flows:
  - authorizationUrl: https://auth.diversion.dev/oauth2/authorize
    flow: implicit
  name: OAuth2
  source: openapi/diversion-core-api-openapi.yml
scope_count: 3
scope_names:
- coreapi/admin
- coreapi/read
- coreapi/write
scopes:
- description: Organizational operations like adding a repo or changing repo properties
  flows:
  - implicit
  scope: coreapi/admin
- description: Operations with no possible side-effects
  flows:
  - implicit
  scope: coreapi/read
- description: Modifying operations
  flows:
  - implicit
  scope: coreapi/write
slug: diversion-scopes
source_filename: diversion-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: derived\nsource: openapi/diversion-core-api-openapi.yml\nschemes:\n- name: OAuth2\n  source: openapi/diversion-core-api-openapi.yml\n  flows:\n  - flow: implicit\n    authorizationUrl: https://auth.diversion.dev/oauth2/authorize\n  description: This API uses OAuth 2 with the implicit grant flow\nscopes:\n- scope: coreapi/admin\n  description: Organizational operations like adding a repo or changing repo properties\n  flows:\n  - implicit\n  sources:\n  - openapi/diversion-core-api-openapi.yml\n- scope: coreapi/read\n  description: Operations with no possible side-effects\n  flows:\n  - implicit\n  sources:\n  - openapi/diversion-core-api-openapi.yml\n- scope: coreapi/write\n  description: Modifying operations\n  flows:\n  - implicit\n  sources:\n  - openapi/diversion-core-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/diversion/scopes/diversion-scopes.yml
summary_line: 3 scopes · implicit
tags:
- Company
- Version Control
- Game Development
- Developer Tools
- Source Control
- Unreal Engine
- Unity
- Cloud
token_bound: false
token_urls: []
---
