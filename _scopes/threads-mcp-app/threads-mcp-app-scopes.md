---
api_specs:
- filename: threads-mcp-app-authorization-api-openapi.yml
  format: yaml
  label: Threads MCP Authorization API
  slug: threads-mcp-app-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threads-mcp-app/openapi/threads-mcp-app-authorization-api-openapi.yml
- filename: threads-mcp-app-discovery-api-openapi.yml
  format: yaml
  label: Threads MCP Discovery API
  slug: threads-mcp-app-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threads-mcp-app/openapi/threads-mcp-app-discovery-api-openapi.yml
- filename: threads-mcp-app-mcp-api-openapi.yml
  format: yaml
  label: Threads MCP MCP API
  slug: threads-mcp-app-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threads-mcp-app/openapi/threads-mcp-app-mcp-api-openapi.yml
authorization_urls:
- https://xcrbqlttioslgdggfdit.supabase.co/auth/v1/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Threads MCP Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Threads MCP publishes 4 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Threads MCP API on a user''s behalf.


  Tokens are issued from https://xcrbqlttioslgdggfdit.supabase.co/auth/v1/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Threads MCP
provider_slug: threads-mcp-app
schemes:
- description: 'OAuth 2.1 authorization code flow with PKCE (S256) and dynamic client registration (https://xcrbqlttioslgdggfdit.supabase.co/auth/v1/oauth/clients/register). The user signs in with Threads. These scopes identify the user; what the server may do on Threads is limited by the Threads permissions granted on Meta''s consent screen: threads_basic, threads_content_publish, threads_read_replies, threads_manage_replies, threads_manage_insights, threads_delete, threads_manage_mentions, threads_keyword_search, threads_profile_discovery.'
  flows:
  - authorizationUrl: https://xcrbqlttioslgdggfdit.supabase.co/auth/v1/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://xcrbqlttioslgdggfdit.supabase.co/auth/v1/oauth/token
  name: oauth2
  source: openapi/threads-mcp-app-openapi.json
scope_count: 4
scope_names:
- email
- offline_access
- openid
- profile
scopes:
- description: Read the internal account email of the user on this server.
  flows:
  - authorizationCode
  scope: email
- description: Receive a refresh token so the MCP client stays connected.
  flows:
  - authorizationCode
  scope: offline_access
- description: Identify the signed-in user (OpenID Connect).
  flows:
  - authorizationCode
  scope: openid
- description: Read the user's basic profile (Threads username) on this server.
  flows:
  - authorizationCode
  scope: profile
slug: threads-mcp-app-scopes
source_filename: threads-mcp-app-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/threads-mcp-app-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/threads-mcp-app-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://xcrbqlttioslgdggfdit.supabase.co/auth/v1/oauth/authorize\n    tokenUrl: https://xcrbqlttioslgdggfdit.supabase.co/auth/v1/oauth/token\n  description: 'OAuth 2.1 authorization code flow with PKCE (S256) and dynamic client registration\n    (https://xcrbqlttioslgdggfdit.supabase.co/auth/v1/oauth/clients/register). The user signs\n    in with Threads. These scopes identify the user; what the server may do on Threads is limited\n    by the Threads permissions granted on Meta''s consent screen: threads_basic, threads_content_publish,\n    threads_read_replies, threads_manage_replies, threads_manage_insights, threads_delete, threads_manage_mentions,\n    threads_keyword_search, threads_profile_discovery.'\nscopes:\n- scope: email\n  description: Read the\
  \ internal account email of the user on this server.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/threads-mcp-app-openapi.json\n- scope: offline_access\n  description: Receive a refresh token so the MCP client stays connected.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/threads-mcp-app-openapi.json\n- scope: openid\n  description: Identify the signed-in user (OpenID Connect).\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/threads-mcp-app-openapi.json\n- scope: profile\n  description: Read the user's basic profile (Threads username) on this server.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/threads-mcp-app-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/threads-mcp-app/scopes/threads-mcp-app-scopes.yml
summary_line: 4 scopes · authorizationCode
tags:
- Company
- Threads
- MCP
- Artificial Intelligence
- Connector
token_bound: false
token_urls:
- https://xcrbqlttioslgdggfdit.supabase.co/auth/v1/oauth/token
---
