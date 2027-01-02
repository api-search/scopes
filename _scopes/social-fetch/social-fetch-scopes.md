---
api_specs:
- filename: social-fetch-openapi.json
  format: json
  label: Social Fetch API
  slug: social-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/social-fetch/openapi/social-fetch-openapi.json
authorization_urls: []
description: OAuth is used only by the hosted MCP server. The REST API takes an API key.
docs: https://www.socialfetch.dev/docs/integrations/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Social Fetch Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Social Fetch publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Social Fetch API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Social Fetch
provider_slug: social-fetch
schemes:
- authorizationUrl: https://app.socialfetch.dev/api/auth/oauth2/authorize
  grant_types:
  - authorization_code
  - client_credentials
  - refresh_token
  name: Social Fetch MCP OAuth
  pkce:
  - S256
  tokenUrl: https://app.socialfetch.dev/api/auth/oauth2/token
  type: oauth2
scope_count: 5
scope_names:
- socialfetch:read
- openid
- profile
- email
- offline_access
scopes:
- description: The scope the MCP server names in its WWW-Authenticate challenge.
  flows: []
  scope: socialfetch:read
- description: OpenID Connect sign-in.
  flows: []
  scope: openid
- description: OpenID Connect profile claims.
  flows: []
  scope: profile
- description: OpenID Connect email claim.
  flows: []
  scope: email
- description: Refresh token.
  flows: []
  scope: offline_access
slug: social-fetch-scopes
source_filename: social-fetch-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://app.socialfetch.dev/.well-known/oauth-authorization-server\ndocs: https://www.socialfetch.dev/docs/integrations/mcp\ndescription: OAuth is used only by the hosted MCP server. The REST API takes an API key.\nschemes:\n- name: Social Fetch MCP OAuth\n  type: oauth2\n  grant_types:\n  - authorization_code\n  - client_credentials\n  - refresh_token\n  authorizationUrl: https://app.socialfetch.dev/api/auth/oauth2/authorize\n  tokenUrl: https://app.socialfetch.dev/api/auth/oauth2/token\n  pkce:\n  - S256\nscopes:\n- scope: socialfetch:read\n  description: The scope the MCP server names in its WWW-Authenticate challenge.\n- scope: openid\n  description: OpenID Connect sign-in.\n- scope: profile\n  description: OpenID Connect profile claims.\n- scope: email\n  description: OpenID Connect email claim.\n- scope: offline_access\n  description: Refresh token.\n"
source_yaml_url: https://artifacts.apis.io/social-fetch/scopes/social-fetch-scopes.yml
summary_line: 5 scopes
tags:
- Social Media
- Web Scraping
- Data
- Social Listening
- Creators
- Transcripts
- Search
- Monitoring
- MCP
- x402
token_bound: false
token_urls: []
---
