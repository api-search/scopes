---
api_specs:
- filename: ma3-io-commons-api-openapi.yml
  format: yaml
  label: ma3 Commons API
  slug: ma3-io-commons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ma3-io/openapi/ma3-io-commons-api-openapi.yml
- filename: ma3-io-meta-api-openapi.yml
  format: yaml
  label: ma3 Meta API
  slug: ma3-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ma3-io/openapi/ma3-io-meta-api-openapi.yml
- filename: ma3-io-nlweb-api-openapi.yml
  format: yaml
  label: ma3 NL Web API
  slug: ma3-io-nlweb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ma3-io/openapi/ma3-io-nlweb-api-openapi.yml
- filename: ma3-io-workspace-api-openapi.yml
  format: yaml
  label: ma3 Workspace API
  slug: ma3-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ma3-io/openapi/ma3-io-workspace-api-openapi.yml
authorization_urls:
- https://ma3.io/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: ma3 Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'ma3 publishes 3 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the ma3 API on a user''s behalf.


  Tokens are issued from https://ma3.io/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ma3
provider_slug: ma3-io
schemes:
- description: OAuth 2.0 Authorization Code + PKCE S256 with Dynamic Client Registration (/oauth/register).
  flows:
  - authorizationUrl: https://ma3.io/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://ma3.io/oauth/token
  name: OAuth2
  source: openapi/ma3-io-openapi.yml
scope_count: 3
scope_names:
- ma3
- ma3:read
- ma3:write
scopes:
- description: Full read and write access across authorized spaces.
  flows:
  - authorizationCode
  scope: ma3
- description: Read-only access to search, get records, and inspect account status.
  flows:
  - authorizationCode
  scope: ma3:read
- description: Create records, submit attestations, and manage own records.
  flows:
  - authorizationCode
  scope: ma3:write
slug: ma3-io-scopes
source_filename: ma3-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/ma3-io-openapi.yml\nschemes:\n- name: OAuth2\n  source: openapi/ma3-io-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://ma3.io/oauth/authorize\n    tokenUrl: https://ma3.io/oauth/token\n  description: OAuth 2.0 Authorization Code + PKCE S256 with Dynamic Client Registration (/oauth/register).\nscopes:\n- scope: ma3\n  description: Full read and write access across authorized spaces.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/ma3-io-openapi.yml\n- scope: ma3:read\n  description: Read-only access to search, get records, and inspect account status.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/ma3-io-openapi.yml\n- scope: ma3:write\n  description: Create records, submit attestations, and manage own records.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/ma3-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/ma3-io/scopes/ma3-io-scopes.yml
summary_line: 3 scopes · authorizationCode
tags:
- Company
- AI Agents
- Agent Memory
- MCP
- Knowledge Base
- Debugging
- Developer Tools
token_bound: false
token_urls:
- https://ma3.io/oauth/token
---
