---
api_specs:
- filename: boldo-io-access-domains-api-openapi.yml
  format: yaml
  label: Boldo Access Domains API
  slug: boldo-io-access-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-access-domains-api-openapi.yml
- filename: boldo-io-analytics-api-openapi.yml
  format: yaml
  label: Boldo Analytics API
  slug: boldo-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-analytics-api-openapi.yml
- filename: boldo-io-api-keys-api-openapi.yml
  format: yaml
  label: Boldo API Keys API
  slug: boldo-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-api-keys-api-openapi.yml
- filename: boldo-io-assets-api-openapi.yml
  format: yaml
  label: Boldo Assets API
  slug: boldo-io-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-assets-api-openapi.yml
- filename: boldo-io-bulk-operations-api-openapi.yml
  format: yaml
  label: Boldo Bulk Operations API
  slug: boldo-io-bulk-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-bulk-operations-api-openapi.yml
- filename: boldo-io-meta-api-openapi.yml
  format: yaml
  label: Boldo Meta API
  slug: boldo-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-meta-api-openapi.yml
- filename: boldo-io-metamodel-api-openapi.yml
  format: yaml
  label: Boldo Metamodel API
  slug: boldo-io-metamodel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-metamodel-api-openapi.yml
- filename: boldo-io-relationships-api-openapi.yml
  format: yaml
  label: Boldo Relationships API
  slug: boldo-io-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-relationships-api-openapi.yml
- filename: boldo-io-roles-api-openapi.yml
  format: yaml
  label: Boldo Roles API
  slug: boldo-io-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-roles-api-openapi.yml
- filename: boldo-io-scenarios-api-openapi.yml
  format: yaml
  label: Boldo Scenarios API
  slug: boldo-io-scenarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-scenarios-api-openapi.yml
- filename: boldo-io-users-api-openapi.yml
  format: yaml
  label: Boldo Users API
  slug: boldo-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-users-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.boldo.io/integrate/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Boldo Scopes
name_suffix: OAuth Scopes
note: OAuth scopes are generic OIDC scopes; Boldo authorizes MCP access by per-connection access level (Platform, Read, Suggest, Write) chosen at consent, capped by the member's MCP level. API v1 uses API keys with delegated types and roles, not OAuth scopes.
oauth_evidence: true
overview: 'Boldo publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Boldo API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Boldo
provider_slug: boldo-io
schemes: []
scope_count: 4
scope_names:
- openid
- offline_access
- profile
- email
scopes:
- description: OpenID Connect sign-in (MCP protected resource)
  flows: []
  scope: openid
- description: Refresh tokens for the MCP connection
  flows: []
  scope: offline_access
- description: Advertised by the authorization server metadata
  flows: []
  scope: profile
- description: Advertised by the authorization server metadata
  flows: []
  scope: email
slug: boldo-io-scopes
source_filename: boldo-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://app.boldo.io/.well-known/oauth-protected-resource\n- https://app.boldo.io/.well-known/oauth-authorization-server\ndocs: https://docs.boldo.io/integrate/mcp\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (MCP protected resource)\n- name: offline_access\n  description: Refresh tokens for the MCP connection\n- name: profile\n  description: Advertised by the authorization server metadata\n- name: email\n  description: Advertised by the authorization server metadata\nnote: OAuth scopes are generic OIDC scopes; Boldo authorizes MCP access by per-connection access level (Platform, Read, Suggest, Write) chosen at consent, capped by the member's MCP level. API v1 uses API\n  keys with delegated types and roles, not OAuth scopes.\n"
source_yaml_url: https://artifacts.apis.io/boldo-io/scopes/boldo-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Enterprise Architecture
- IT Mapping
- Application Portfolio Management
- CMDB
- MCP
- Software-as-a-Service
- France
token_bound: false
token_urls: []
---
