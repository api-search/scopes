---
api_specs:
- filename: uploads-sh-files-api-openapi.yml
  format: yaml
  label: uploads.sh Files API
  slug: uploads-sh-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-files-api-openapi.yml
- filename: uploads-sh-galleries-api-openapi.yml
  format: yaml
  label: uploads.sh Galleries API
  slug: uploads-sh-galleries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-galleries-api-openapi.yml
- filename: uploads-sh-github-api-openapi.yml
  format: yaml
  label: uploads.sh GitHub API
  slug: uploads-sh-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-github-api-openapi.yml
- filename: uploads-sh-live-links-api-openapi.yml
  format: yaml
  label: uploads.sh Live links API
  slug: uploads-sh-live-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-live-links-api-openapi.yml
- filename: uploads-sh-maintenance-api-openapi.yml
  format: yaml
  label: uploads.sh Maintenance API
  slug: uploads-sh-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-maintenance-api-openapi.yml
- filename: uploads-sh-public-api-openapi.yml
  format: yaml
  label: uploads.sh Public API
  slug: uploads-sh-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-public-api-openapi.yml
- filename: uploads-sh-review-api-openapi.yml
  format: yaml
  label: uploads.sh Review API
  slug: uploads-sh-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-review-api-openapi.yml
- filename: uploads-sh-usage-api-openapi.yml
  format: yaml
  label: uploads.sh Usage API
  slug: uploads-sh-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploads-sh/openapi/uploads-sh-usage-api-openapi.yml
authorization_urls:
- https://uploads.sh/api/auth/oauth2/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: uploads.sh Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'uploads.sh publishes 3 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the uploads.sh API on a user''s behalf.


  Tokens are issued from https://auth.uploads.sh/api/auth/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: uploads.sh
provider_slug: uploads-sh
schemes:
- description: 'Named permission scopes for workspace tokens (this API) and for OAuth 2.1 access tokens on the hosted MCP at https://agents.uploads.sh/mcp. REST v1 authenticates with `bearerAuth` only. Request the scopes listed on each operation. Discovery: https://uploads.sh/.well-known/oauth-authorization-server and https://api.uploads.sh/.well-known/oauth-protected-resource'
  flows:
  - authorizationUrl: https://uploads.sh/api/auth/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://auth.uploads.sh/api/auth/oauth2/token
  name: oauth2
  source: openapi/uploads-sh-openapi.json
scope_count: 3
scope_names:
- files:delete
- files:read
- files:write
scopes:
- description: Delete stored objects and purge expired objects.
  flows:
  - authorizationCode
  scope: files:delete
- description: List, search, read metadata, usage, galleries, and feeds.
  flows:
  - authorizationCode
  scope: files:read
- description: Upload, update metadata, galleries, feeds, and usage reconcile.
  flows:
  - authorizationCode
  scope: files:write
slug: uploads-sh-scopes
source_filename: uploads-sh-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/uploads-sh-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/uploads-sh-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://uploads.sh/api/auth/oauth2/authorize\n    tokenUrl: https://auth.uploads.sh/api/auth/oauth2/token\n  description: 'Named permission scopes for workspace tokens (this API) and for OAuth 2.1 access\n    tokens on the hosted MCP at https://agents.uploads.sh/mcp. REST v1 authenticates with `bearerAuth`\n    only. Request the scopes listed on each operation. Discovery: https://uploads.sh/.well-known/oauth-authorization-server\n    and https://api.uploads.sh/.well-known/oauth-protected-resource'\nscopes:\n- scope: files:delete\n  description: Delete stored objects and purge expired objects.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/uploads-sh-openapi.json\n- scope: files:read\n  description: List, search, read metadata, usage, galleries, and feeds.\n\
  \  flows:\n  - authorizationCode\n  sources:\n  - openapi/uploads-sh-openapi.json\n- scope: files:write\n  description: Upload, update metadata, galleries, feeds, and usage reconcile.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/uploads-sh-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/uploads-sh/scopes/uploads-sh-scopes.yml
summary_line: 3 scopes · authorizationCode
tags:
- Company
- Developer Tools
- CI
- Automation
- Screenshots
token_bound: false
token_urls:
- https://auth.uploads.sh/api/auth/oauth2/token
---
