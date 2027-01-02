---
api_specs:
- filename: subimage-analysis-api-openapi.yml
  format: yaml
  label: Subimage Analysis API
  slug: subimage-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-analysis-api-openapi.yml
- filename: subimage-api-keys-api-openapi.yml
  format: yaml
  label: Subimage API Keys API
  slug: subimage-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-api-keys-api-openapi.yml
- filename: subimage-attack-path-api-openapi.yml
  format: yaml
  label: Subimage Attack Path API
  slug: subimage-attack-path-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-attack-path-api-openapi.yml
- filename: subimage-audit-api-openapi.yml
  format: yaml
  label: Subimage Audit API
  slug: subimage-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-audit-api-openapi.yml
- filename: subimage-configurations-api-openapi.yml
  format: yaml
  label: Subimage Configurations API
  slug: subimage-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-configurations-api-openapi.yml
- filename: subimage-credentials-api-openapi.yml
  format: yaml
  label: Subimage Credentials API
  slug: subimage-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-credentials-api-openapi.yml
- filename: subimage-destinations-api-openapi.yml
  format: yaml
  label: Subimage Destinations API
  slug: subimage-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-destinations-api-openapi.yml
- filename: subimage-findings-api-openapi.yml
  format: yaml
  label: Subimage Findings API
  slug: subimage-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-findings-api-openapi.yml
- filename: subimage-inventory-api-openapi.yml
  format: yaml
  label: Subimage Inventory API
  slug: subimage-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-inventory-api-openapi.yml
- filename: subimage-issues-api-openapi.yml
  format: yaml
  label: Subimage Issues API
  slug: subimage-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-issues-api-openapi.yml
- filename: subimage-ontology-api-openapi.yml
  format: yaml
  label: Subimage Ontology API
  slug: subimage-ontology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-ontology-api-openapi.yml
- filename: subimage-outposts-api-openapi.yml
  format: yaml
  label: Subimage Outposts API
  slug: subimage-outposts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-outposts-api-openapi.yml
- filename: subimage-ownership-api-openapi.yml
  format: yaml
  label: Subimage Ownership API
  slug: subimage-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-ownership-api-openapi.yml
- filename: subimage-query-api-openapi.yml
  format: yaml
  label: Subimage Query API
  slug: subimage-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-query-api-openapi.yml
- filename: subimage-scopes-api-openapi.yml
  format: yaml
  label: Subimage Scopes API
  slug: subimage-scopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-scopes-api-openapi.yml
- filename: subimage-search-api-openapi.yml
  format: yaml
  label: Subimage Search API
  slug: subimage-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-search-api-openapi.yml
- filename: subimage-tenant-api-openapi.yml
  format: yaml
  label: Subimage Tenant API
  slug: subimage-tenant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-tenant-api-openapi.yml
- filename: subimage-vulnerabilities-api-openapi.yml
  format: yaml
  label: Subimage Vulnerabilities API
  slug: subimage-vulnerabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-vulnerabilities-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.subimage.io/docs/agents/connect_via_mcp
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: searched
name: Subimage Scopes
name_suffix: OAuth Scopes
note: The REST OpenAPI declares no OAuth scopes; the only published scopes are the OIDC scopes the MCP protected-resource metadata advertises.
oauth_evidence: true
overview: 'Subimage publishes 4 OAuth 2.0 scopes via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Subimage API on a user''s behalf.


  Tokens are issued from https://auth.subimage.io/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Subimage
provider_slug: subimage
schemes:
- description: Machine-to-machine access token. Alternative to cookie_session. Authorization after authenticate is by role capability (verb:domain), not OAuth scopes on this token.
  flows:
  - flow: clientCredentials
    tokenUrl: https://auth.subimage.io/oauth2/token
  name: oauth2_m2m
  source: openapi/subimage-openapi.yml
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in for the MCP resource
  flows: []
  scope: openid
- description: User profile claims
  flows: []
  scope: profile
- description: User email claim
  flows: []
  scope: email
- description: Refresh token issuance for long-lived agent sessions
  flows: []
  scope: offline_access
slug: subimage-scopes
source_filename: subimage-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://app.subimage.io/.well-known/oauth-protected-resource/mcp; https://docs.subimage.io/docs/agents/connect_via_mcp\nschemes:\n- name: oauth2_m2m\n  source: openapi/subimage-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://auth.subimage.io/oauth2/token\n  description: Machine-to-machine access token. Alternative to cookie_session. Authorization after authenticate is by role capability (verb:domain), not OAuth scopes on this token.\nscopes:\n- name: openid\n  resource: https://app.subimage.io/mcp\n  description: OpenID Connect sign-in for the MCP resource\n  source: scopes_supported in https://app.subimage.io/.well-known/oauth-protected-resource/mcp (HTTP 200); device-flow example requests scope=openid profile email offline_access\n- name: profile\n  resource: https://app.subimage.io/mcp\n  description: User profile claims\n  source: scopes_supported in https://app.subimage.io/.well-known/oauth-protected-resource/mcp\
  \ (HTTP 200); device-flow example requests scope=openid profile email offline_access\n- name: email\n  resource: https://app.subimage.io/mcp\n  description: User email claim\n  source: scopes_supported in https://app.subimage.io/.well-known/oauth-protected-resource/mcp (HTTP 200); device-flow example requests scope=openid profile email offline_access\n- name: offline_access\n  resource: https://app.subimage.io/mcp\n  description: Refresh token issuance for long-lived agent sessions\n  source: scopes_supported in https://app.subimage.io/.well-known/oauth-protected-resource/mcp (HTTP 200); device-flow example requests scope=openid profile email offline_access\nnote: The REST OpenAPI declares no OAuth scopes; the only published scopes are the OIDC scopes the MCP protected-resource metadata advertises.\ndocs: https://docs.subimage.io/docs/agents/connect_via_mcp\nroles:\n  model: role capability (verb:domain)\n  roles:\n  - member\n  - operator\n  - admin\n  note: REST and MCP authorization\
  \ is decided by the caller role, not by OAuth scopes; the REST oauth2_m2m scheme declares no scopes.\n"
source_yaml_url: https://artifacts.apis.io/subimage/scopes/subimage-scopes.yml
summary_line: 4 scopes · clientCredentials
tags:
- Company
- Cloud Security
- Security Graph
- Attack Path Analysis
- Vulnerability Management
- CSPM
- Identity Security
- MCP
- Agent Skills
- Neo4j
token_bound: false
token_urls:
- https://auth.subimage.io/oauth2/token
---
