---
api_specs:
- filename: pirros-authentication-api-openapi.yml
  format: yaml
  label: Pirros Authentication API
  slug: pirros-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirros/openapi/pirros-authentication-api-openapi.yml
- filename: pirros-details-api-openapi.yml
  format: yaml
  label: Pirros Details API
  slug: pirros-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirros/openapi/pirros-details-api-openapi.yml
- filename: pirros-downloads-api-openapi.yml
  format: yaml
  label: Pirros Downloads API
  slug: pirros-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirros/openapi/pirros-downloads-api-openapi.yml
- filename: pirros-families-api-openapi.yml
  format: yaml
  label: Pirros Families API
  slug: pirros-families-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirros/openapi/pirros-families-api-openapi.yml
- filename: pirros-stashes-api-openapi.yml
  format: yaml
  label: Pirros Stashes API
  slug: pirros-stashes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirros/openapi/pirros-stashes-api-openapi.yml
- filename: pirros-tags-api-openapi.yml
  format: yaml
  label: Pirros Tags API
  slug: pirros-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirros/openapi/pirros-tags-api-openapi.yml
- filename: pirros-workspaces-api-openapi.yml
  format: yaml
  label: Pirros Workspaces API
  slug: pirros-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirros/openapi/pirros-workspaces-api-openapi.yml
authorization_urls:
- https://auth.pirros.com/oauth/authorize
description: ''
docs: https://help.pirros.com/en/articles/17456710-connect-your-ai-assistant-to-pirros-claude-chatgpt-copilot-cursor-codex
flows:
- clientCredentials
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Pirros Scopes
name_suffix: OAuth Scopes
note: The External API's clientCredentials flow declares no OAuth scopes in the OpenAPI. Access to /v1/workspaces/* is governed instead by per-credential scope grants (workspace + resource filter + action read/write/download) configured by a firm admin, documented at https://help.pirros.com/en/articles/15426804-resource-filters-controlling-what-your-api-integrations-can-access. Insufficient grants return 403 insufficient_scope.
oauth_evidence: true
overview: 'Pirros publishes 2 OAuth 2.0 scopes via the clientCredentials and authorizationCode flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Pirros API on a user''s behalf.


  Tokens are issued from https://auth.pirros.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Pirros
provider_slug: pirros
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://auth.pirros.com/oauth/token
  name: oauth2
  source: openapi/pirros-openapi.yml
- flows:
  - authorizationUrl: https://auth.pirros.com/oauth/authorize
    flow: authorizationCode
    pkce: S256
    tokenUrl: https://auth.pirros.com/oauth/token
  name: pirros-mcp-oauth
  source: https://external-api.pirros.com/.well-known/oauth-protected-resource
scope_count: 2
scope_names:
- pirros.mcp
- offline_access
scopes:
- description: Access to the Pirros MCP server (resource https://external-api.pirros.com/mcp). Listed in scopes_supported of the protected-resource and authorization-server metadata; the help center instructs Copilot admins to request "pirros.mcp offline_access".
  flows: []
  scope: pirros.mcp
- description: Requests a refresh token for the MCP authorization-code flow (the authorization server lists refresh_token among grant_types_supported).
  flows: []
  scope: offline_access
slug: pirros-scopes
source_filename: pirros-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://auth.pirros.com/.well-known/oauth-authorization-server (via https://external-api.pirros.com/.well-known/oauth-authorization-server)\ndocs: https://help.pirros.com/en/articles/17456710-connect-your-ai-assistant-to-pirros-claude-chatgpt-copilot-cursor-codex\nschemes:\n- name: oauth2\n  source: openapi/pirros-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://auth.pirros.com/oauth/token\n- name: pirros-mcp-oauth\n  source: https://external-api.pirros.com/.well-known/oauth-protected-resource\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://auth.pirros.com/oauth/authorize\n    tokenUrl: https://auth.pirros.com/oauth/token\n    pkce: S256\nscopes:\n- name: pirros.mcp\n  description: Access to the Pirros MCP server (resource https://external-api.pirros.com/mcp). Listed in scopes_supported of the\n    protected-resource and authorization-server metadata; the help center instructs\
  \ Copilot admins to request \"pirros.mcp offline_access\".\n  source: https://external-api.pirros.com/.well-known/oauth-protected-resource\n- name: offline_access\n  description: Requests a refresh token for the MCP authorization-code flow (the authorization server lists refresh_token among grant_types_supported).\n  source: https://external-api.pirros.com/.well-known/oauth-authorization-server\nnote: The External API's clientCredentials flow declares no OAuth scopes in the OpenAPI. Access to /v1/workspaces/* is governed instead\n  by per-credential scope grants (workspace + resource filter + action read/write/download) configured by a firm admin, documented at\n  https://help.pirros.com/en/articles/15426804-resource-filters-controlling-what-your-api-integrations-can-access. Insufficient grants\n  return 403 insufficient_scope.\n"
source_yaml_url: https://artifacts.apis.io/pirros/scopes/pirros-scopes.yml
summary_line: 2 scopes · clientCredentials/authorizationCode
tags:
- Company
- Architecture
- Engineering
- Revit
- BIM
- Construction
- AI Agents
- MCP
token_bound: false
token_urls:
- https://auth.pirros.com/oauth/token
---
