---
api_specs:
- filename: oakallow-io-activity-api-openapi.yml
  format: yaml
  label: oakallow Activity API
  slug: oakallow-io-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-activity-api-openapi.yml
- filename: oakallow-io-approvals-api-openapi.yml
  format: yaml
  label: oakallow Approvals API
  slug: oakallow-io-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-approvals-api-openapi.yml
- filename: oakallow-io-billing-api-openapi.yml
  format: yaml
  label: oakallow Billing API
  slug: oakallow-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-billing-api-openapi.yml
- filename: oakallow-io-executions-api-openapi.yml
  format: yaml
  label: oakallow Executions API
  slug: oakallow-io-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-executions-api-openapi.yml
- filename: oakallow-io-internal-api-openapi.yml
  format: yaml
  label: oakallow Internal API
  slug: oakallow-io-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-internal-api-openapi.yml
- filename: oakallow-io-keyless-api-openapi.yml
  format: yaml
  label: oakallow Keyless API
  slug: oakallow-io-keyless-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-keyless-api-openapi.yml
- filename: oakallow-io-methods-api-openapi.yml
  format: yaml
  label: oakallow Methods API
  slug: oakallow-io-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-methods-api-openapi.yml
- filename: oakallow-io-oakguard-api-openapi.yml
  format: yaml
  label: oakallow Oak Guard API
  slug: oakallow-io-oakguard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-oakguard-api-openapi.yml
- filename: oakallow-io-organizations-api-openapi.yml
  format: yaml
  label: oakallow Organizations API
  slug: oakallow-io-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-organizations-api-openapi.yml
- filename: oakallow-io-partners-api-openapi.yml
  format: yaml
  label: oakallow Partners API
  slug: oakallow-io-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-partners-api-openapi.yml
- filename: oakallow-io-permissionrules-api-openapi.yml
  format: yaml
  label: oakallow Permission Rules API
  slug: oakallow-io-permissionrules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-permissionrules-api-openapi.yml
- filename: oakallow-io-permissions-api-openapi.yml
  format: yaml
  label: oakallow Permissions API
  slug: oakallow-io-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-permissions-api-openapi.yml
- filename: oakallow-io-resources-api-openapi.yml
  format: yaml
  label: oakallow Resources API
  slug: oakallow-io-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-resources-api-openapi.yml
- filename: oakallow-io-status-api-openapi.yml
  format: yaml
  label: oakallow Status API
  slug: oakallow-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-status-api-openapi.yml
- filename: oakallow-io-tenants-api-openapi.yml
  format: yaml
  label: oakallow Tenants API
  slug: oakallow-io-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-tenants-api-openapi.yml
- filename: oakallow-io-tokens-api-openapi.yml
  format: yaml
  label: oakallow Tokens API
  slug: oakallow-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-tokens-api-openapi.yml
- filename: oakallow-io-tools-api-openapi.yml
  format: yaml
  label: oakallow Tools API
  slug: oakallow-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-tools-api-openapi.yml
authorization_urls:
- https://api.oakallow.io/authorize
description: ''
docs: https://www.oakallow.com/docs/oauth
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: oakallow Scopes
name_suffix: OAuth Scopes
note: 'Docs: scopes are advertised in the authorization-server metadata; the user picks which to grant on the consent screen. Authorization Code with PKCE (S256) is the only interactive grant; refresh tokens rotate.'
oauth_evidence: true
overview: 'oakallow publishes 3 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the oakallow API on a user''s behalf.


  Tokens are issued from https://api.oakallow.io/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: oakallow
provider_slug: oakallow-io
schemes:
- description: 'OAuth 2.1 access tokens issued by oakallow''s self-hosted

    authorization server. Used by the MCP connector at `/mcp`

    (Claude, ChatGPT). The authorization-code flow with PKCE is the

    only supported interactive grant. Tokens are presented as

    `Authorization: Bearer <token>`.


    Full compliance documentation, including the endpoint table,

    scope descriptions, supported flows, and token lifetimes, lives

    at https://oakallow.io/docs/oauth.'
  flows:
  - authorizationUrl: https://api.oakallow.io/authorize
    flow: authorizationCode
    tokenUrl: https://api.oakallow.io/token
  name: OAuth2
  source: openapi/oakallow-io-openapi.yml
scope_count: 3
scope_names:
- mcp:read
- mcp:write
- oakallow:manage
scopes:
- description: List your tools, view pending approvals, check permissions, and read activity logs.
  flows:
  - authorizationCode
  scope: mcp:read
- description: Create approval requests, decide approvals you are authorised to decide, and mint run tokens.
  flows:
  - authorizationCode
  scope: mcp:write
- description: ''
  flows: []
  scope: oakallow:manage
slug: oakallow-io-scopes
source_filename: oakallow-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.oakallow.com/docs/oauth\nschemes:\n- name: OAuth2\n  source: openapi/oakallow-io-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.oakallow.io/authorize\n    tokenUrl: https://api.oakallow.io/token\n  description: 'OAuth 2.1 access tokens issued by oakallow''s self-hosted\n\n    authorization server. Used by the MCP connector at `/mcp`\n\n    (Claude, ChatGPT). The authorization-code flow with PKCE is the\n\n    only supported interactive grant. Tokens are presented as\n\n    `Authorization: Bearer <token>`.\n\n\n    Full compliance documentation, including the endpoint table,\n\n    scope descriptions, supported flows, and token lifetimes, lives\n\n    at https://oakallow.io/docs/oauth.'\nscopes:\n- scope: mcp:read\n  description: List your tools, view pending approvals, check permissions, and read activity logs.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/oakallow-io-openapi.yml\n\
  \  - https://www.oakallow.com/docs/oauth\n- scope: mcp:write\n  description: Create approval requests, decide approvals you are authorised to decide, and mint run tokens.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/oakallow-io-openapi.yml\n  - https://www.oakallow.com/docs/oauth\n- scope: oakallow:manage\n  sources:\n  - openapi/oakallow-io-openapi.yml\ndocs: https://www.oakallow.com/docs/oauth\nnote: 'Docs: scopes are advertised in the authorization-server metadata; the user picks which to grant on the consent screen.\n  Authorization Code with PKCE (S256) is the only interactive grant; refresh tokens rotate.'\n"
source_yaml_url: https://artifacts.apis.io/oakallow-io/scopes/oakallow-io-scopes.yml
summary_line: 3 scopes · authorizationCode
tags:
- Company
- AI Agents
- Agent Security
- MCP
- Approvals
- Human-in-the-loop
- Authorization
- Audit
token_bound: false
token_urls:
- https://api.oakallow.io/token
---
