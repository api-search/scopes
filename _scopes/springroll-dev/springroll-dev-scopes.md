---
api_specs:
- filename: springroll-dev-applications-api-openapi.yml
  format: yaml
  label: SpringRoll Applications API
  slug: springroll-dev-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/springroll-dev/openapi/springroll-dev-applications-api-openapi.yml
- filename: springroll-dev-approvals-api-openapi.yml
  format: yaml
  label: SpringRoll Approvals API
  slug: springroll-dev-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/springroll-dev/openapi/springroll-dev-approvals-api-openapi.yml
- filename: springroll-dev-audit-api-openapi.yml
  format: yaml
  label: SpringRoll Audit API
  slug: springroll-dev-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/springroll-dev/openapi/springroll-dev-audit-api-openapi.yml
- filename: springroll-dev-data-access-api-openapi.yml
  format: yaml
  label: SpringRoll Data access API
  slug: springroll-dev-data-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/springroll-dev/openapi/springroll-dev-data-access-api-openapi.yml
- filename: springroll-dev-deployments-api-openapi.yml
  format: yaml
  label: SpringRoll Deployments API
  slug: springroll-dev-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/springroll-dev/openapi/springroll-dev-deployments-api-openapi.yml
- filename: springroll-dev-discovery-api-openapi.yml
  format: yaml
  label: SpringRoll Discovery API
  slug: springroll-dev-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/springroll-dev/openapi/springroll-dev-discovery-api-openapi.yml
- filename: springroll-dev-mcp-api-openapi.yml
  format: yaml
  label: SpringRoll MCP API
  slug: springroll-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/springroll-dev/openapi/springroll-dev-mcp-api-openapi.yml
- filename: springroll-dev-releases-api-openapi.yml
  format: yaml
  label: SpringRoll Releases API
  slug: springroll-dev-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/springroll-dev/openapi/springroll-dev-releases-api-openapi.yml
authorization_urls:
- https://springroll.dev/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: none
name: SpringRoll Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'SpringRoll uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://springroll.dev/api/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: SpringRoll
provider_slug: springroll-dev
schemes:
- description: OAuth 2.1 with PKCE. A client identifies itself with an OAuth client ID metadata document (an HTTPS URL used as client_id) or with RFC 7591 dynamic client registration. Discover the endpoints from /.well-known/oauth-authorization-server rather than hard-coding them.
  flows:
  - authorizationUrl: https://springroll.dev/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://springroll.dev/api/oauth/token
  name: oauth2
  source: openapi/springroll-dev-openapi.json
scope_count: 0
scope_names: []
scopes: []
slug: springroll-dev-scopes
source_filename: springroll-dev-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: none\nsource: openapi/springroll-dev-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/springroll-dev-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://springroll.dev/oauth/authorize\n    tokenUrl: https://springroll.dev/api/oauth/token\n  description: OAuth 2.1 with PKCE. A client identifies itself with an OAuth client ID metadata\n    document (an HTTPS URL used as client_id) or with RFC 7591 dynamic client registration.\n    Discover the endpoints from /.well-known/oauth-authorization-server rather than hard-coding\n    them.\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/springroll-dev/scopes/springroll-dev-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Platform
- Artificial Intelligence
- Deployment
- Internal Apps
- Security
token_bound: false
token_urls:
- https://springroll.dev/api/oauth/token
---
