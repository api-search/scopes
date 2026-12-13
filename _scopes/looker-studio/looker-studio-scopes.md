---
api_specs:
- filename: looker-studio-assets-api-openapi.yml
  format: yaml
  label: Looker Studio Assets API
  slug: looker-studio-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looker-studio/openapi/looker-studio-assets-api-openapi.yml
- filename: looker-studio-authentication-api-openapi.yml
  format: yaml
  label: Looker Studio Authentication API
  slug: looker-studio-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looker-studio/openapi/looker-studio-authentication-api-openapi.yml
- filename: looker-studio-configuration-api-openapi.yml
  format: yaml
  label: Looker Studio Configuration API
  slug: looker-studio-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looker-studio/openapi/looker-studio-configuration-api-openapi.yml
- filename: looker-studio-data-api-openapi.yml
  format: yaml
  label: Looker Studio Data API
  slug: looker-studio-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looker-studio/openapi/looker-studio-data-api-openapi.yml
- filename: looker-studio-embed-api-openapi.yml
  format: yaml
  label: Looker Studio Embed API
  slug: looker-studio-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looker-studio/openapi/looker-studio-embed-api-openapi.yml
- filename: looker-studio-manifest-api-openapi.yml
  format: yaml
  label: Looker Studio Manifest API
  slug: looker-studio-manifest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looker-studio/openapi/looker-studio-manifest-api-openapi.yml
- filename: looker-studio-permissions-api-openapi.yml
  format: yaml
  label: Looker Studio Permissions API
  slug: looker-studio-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looker-studio/openapi/looker-studio-permissions-api-openapi.yml
- filename: looker-studio-reports-api-openapi.yml
  format: yaml
  label: Looker Studio Reports API
  slug: looker-studio-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looker-studio/openapi/looker-studio-reports-api-openapi.yml
- filename: looker-studio-schema-api-openapi.yml
  format: yaml
  label: Looker Studio Schema API
  slug: looker-studio-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looker-studio/openapi/looker-studio-schema-api-openapi.yml
- filename: looker-studio-visualization-api-openapi.yml
  format: yaml
  label: Looker Studio Visualization API
  slug: looker-studio-visualization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looker-studio/openapi/looker-studio-visualization-api-openapi.yml
- filename: looker-studio-o-embed-api-openapi.yml
  format: yaml
  label: Looker Studio o Embed API
  slug: looker-studio-o-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looker-studio/openapi/looker-studio-o-embed-api-openapi.yml
authorization_urls:
- https://accounts.google.com/o/oauth2/v2/auth
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Looker Studio Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Looker Studio publishes 3 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Looker Studio API on a user''s behalf.


  Tokens are issued from https://oauth2.googleapis.com/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Looker Studio
provider_slug: looker-studio
schemes:
- description: OAuth 2.0 authentication with domain-wide delegation. Requires Google Workspace or Cloud Identity organization.
  flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/v2/auth
    flow: authorizationCode
    tokenUrl: https://oauth2.googleapis.com/token
  name: oauth2
  source: openapi/looker-studio-assets-api-openapi.yml
- description: OAuth 2.0 authentication with domain-wide delegation. Requires Google Workspace or Cloud Identity organization.
  flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/v2/auth
    flow: authorizationCode
    tokenUrl: https://oauth2.googleapis.com/token
  name: oauth2
  source: openapi/looker-studio-permissions-api-openapi.yml
scope_count: 3
scope_names:
- https://www.googleapis.com/auth/datastudio
- https://www.googleapis.com/auth/datastudio.readonly
- https://www.googleapis.com/auth/userinfo.profile
scopes:
- description: Full access to manage Looker Studio assets and permissions.
  flows:
  - authorizationCode
  scope: https://www.googleapis.com/auth/datastudio
- description: Read-only access to Looker Studio assets.
  flows:
  - authorizationCode
  scope: https://www.googleapis.com/auth/datastudio.readonly
- description: Access to user profile information.
  flows:
  - authorizationCode
  scope: https://www.googleapis.com/auth/userinfo.profile
slug: looker-studio-scopes
source_filename: looker-studio-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: derived\nsource: openapi/looker-studio-assets-api-openapi.yml, openapi/looker-studio-permissions-api-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/looker-studio-assets-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/v2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\n  description: OAuth 2.0 authentication with domain-wide delegation. Requires Google Workspace\n    or Cloud Identity organization.\n- name: oauth2\n  source: openapi/looker-studio-permissions-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/v2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\n  description: OAuth 2.0 authentication with domain-wide delegation. Requires Google Workspace\n    or Cloud Identity organization.\nscopes:\n- scope: https://www.googleapis.com/auth/datastudio\n  description: Full access to manage Looker\
  \ Studio assets and permissions.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/looker-studio-assets-api-openapi.yml\n  - openapi/looker-studio-permissions-api-openapi.yml\n- scope: https://www.googleapis.com/auth/datastudio.readonly\n  description: Read-only access to Looker Studio assets.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/looker-studio-assets-api-openapi.yml\n  - openapi/looker-studio-permissions-api-openapi.yml\n- scope: https://www.googleapis.com/auth/userinfo.profile\n  description: Access to user profile information.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/looker-studio-assets-api-openapi.yml\n  - openapi/looker-studio-permissions-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/looker-studio/scopes/looker-studio-scopes.yml
summary_line: 3 scopes · authorizationCode
tags:
- Analytics
- Business Intelligence
- Dashboards
- Data Visualization
- Google
- Reports
token_bound: false
token_urls:
- https://oauth2.googleapis.com/token
---
