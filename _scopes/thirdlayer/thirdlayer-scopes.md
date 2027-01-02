---
api_specs:
- filename: thirdlayer-agents-api-openapi.yml
  format: yaml
  label: ThirdLayer Agents API
  slug: thirdlayer-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-agents-api-openapi.yml
- filename: thirdlayer-cards-api-openapi.yml
  format: yaml
  label: ThirdLayer Cards API
  slug: thirdlayer-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-cards-api-openapi.yml
- filename: thirdlayer-datasets-api-openapi.yml
  format: yaml
  label: ThirdLayer Datasets API
  slug: thirdlayer-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-datasets-api-openapi.yml
- filename: thirdlayer-identity-api-openapi.yml
  format: yaml
  label: ThirdLayer Identity API
  slug: thirdlayer-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-identity-api-openapi.yml
- filename: thirdlayer-knowledge-api-openapi.yml
  format: yaml
  label: ThirdLayer Knowledge API
  slug: thirdlayer-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-knowledge-api-openapi.yml
- filename: thirdlayer-objects-api-openapi.yml
  format: yaml
  label: ThirdLayer Objects API
  slug: thirdlayer-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-objects-api-openapi.yml
- filename: thirdlayer-observations-api-openapi.yml
  format: yaml
  label: ThirdLayer Observations API
  slug: thirdlayer-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-observations-api-openapi.yml
- filename: thirdlayer-pending-actions-api-openapi.yml
  format: yaml
  label: ThirdLayer Pending Actions API
  slug: thirdlayer-pending-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-pending-actions-api-openapi.yml
- filename: thirdlayer-records-api-openapi.yml
  format: yaml
  label: ThirdLayer Records API
  slug: thirdlayer-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-records-api-openapi.yml
- filename: thirdlayer-scopes-api-openapi.yml
  format: yaml
  label: ThirdLayer Scopes API
  slug: thirdlayer-scopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-scopes-api-openapi.yml
- filename: thirdlayer-sql-api-openapi.yml
  format: yaml
  label: ThirdLayer SQL API
  slug: thirdlayer-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-sql-api-openapi.yml
- filename: thirdlayer-views-api-openapi.yml
  format: yaml
  label: ThirdLayer Views API
  slug: thirdlayer-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-views-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.joindex.com/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: ThirdLayer Scopes
name_suffix: OAuth Scopes
note: Personal API keys are created scoped in Dex -> Settings -> MCP & APIs -> API keys; calls run with the user workspace permissions (Postgres RLS) narrowed to the granted scopes. GET /v1/scopes and /v1/scopes/catalog list per-app data scopes at runtime.
oauth_evidence: true
overview: 'ThirdLayer publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the ThirdLayer API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ThirdLayer
provider_slug: thirdlayer
schemes: []
scope_count: 7
scope_names:
- openid
- profile
- email
- offline_access
- records:write
- schema:write
- sharing:write
scopes:
- description: OIDC sign-in scope requested by DexAuth.signIn() in the official SDK (dist/auth.js).
  flows: []
  scope: openid
- description: Requested by DexAuth.signIn() in the official SDK.
  flows: []
  scope: profile
- description: Requested by DexAuth.signIn() in the official SDK.
  flows: []
  scope: email
- description: Requested by DexAuth.signIn(); enables refresh tokens (grant_types_supported includes refresh_token).
  flows: []
  scope: offline_access
- description: 'Token permission: may change records beyond reading (Me.permissions in the OpenAPI).'
  flows: []
  scope: records:write
- description: 'Token permission: may change object schema beyond reading (Me.permissions in the OpenAPI).'
  flows: []
  scope: schema:write
- description: 'Token permission: may change sharing beyond reading (Me.permissions in the OpenAPI).'
  flows: []
  scope: sharing:write
slug: thirdlayer-scopes
source_filename: thirdlayer-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://registry.npmjs.org/@thirdlayer/dex/-/dex-0.7.0.tgz\n- https://app.joindex.com/api/v1/oauth/metadata\ndocs: https://docs.joindex.com/\nscopes:\n- name: openid\n  description: OIDC sign-in scope requested by DexAuth.signIn() in the official SDK (dist/auth.js).\n  kind: oauth\n- name: profile\n  description: Requested by DexAuth.signIn() in the official SDK.\n  kind: oauth\n- name: email\n  description: Requested by DexAuth.signIn() in the official SDK.\n  kind: oauth\n- name: offline_access\n  description: Requested by DexAuth.signIn(); enables refresh tokens (grant_types_supported includes refresh_token).\n  kind: oauth\n- name: records:write\n  description: 'Token permission: may change records beyond reading (Me.permissions in the OpenAPI).'\n  kind: permission\n- name: schema:write\n  description: 'Token permission: may change object schema beyond reading (Me.permissions in the OpenAPI).'\n  kind: permission\n\
  - name: sharing:write\n  description: 'Token permission: may change sharing beyond reading (Me.permissions in the OpenAPI).'\n  kind: permission\nnote: Personal API keys are created scoped in Dex -> Settings -> MCP & APIs -> API keys; calls run with the user workspace permissions (Postgres RLS) narrowed to the granted scopes. GET /v1/scopes and /v1/scopes/catalog list per-app data scopes at runtime.\n"
source_yaml_url: https://artifacts.apis.io/thirdlayer/scopes/thirdlayer-scopes.yml
summary_line: 7 scopes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Workflow Automation
- Knowledge Management
- MCP
- Productivity
token_bound: false
token_urls: []
---
