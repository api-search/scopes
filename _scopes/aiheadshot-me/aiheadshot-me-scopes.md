---
api_specs:
- filename: aiheadshot-me-health-api-openapi.yml
  format: yaml
  label: aiheadshot.me Health API
  slug: aiheadshot-me-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiheadshot-me/openapi/aiheadshot-me-health-api-openapi.yml
- filename: aiheadshot-me-me-api-openapi.yml
  format: yaml
  label: aiheadshot.me Me API
  slug: aiheadshot-me-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiheadshot-me/openapi/aiheadshot-me-me-api-openapi.yml
authorization_urls:
- https://aiheadshot.me/api/auth/oauth2/authorize
description: ''
docs: ''
flows:
- authorizationCode
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: aiheadshot.me Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'aiheadshot.me publishes 2 OAuth 2.0 scopes via the authorizationCode and clientCredentials flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the aiheadshot.me API on a user''s behalf.


  Tokens are issued from https://aiheadshot.me/api/auth/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: aiheadshot.me
provider_slug: aiheadshot-me
schemes:
- description: 'OAuth 2.1 for an agent acting for a signed-in account: the authorization code flow with PKCE (S256), or client credentials for a client registered from the dashboard. Send the RFC 8707 `resource` parameter `https://aiheadshot.me/v1` on the authorization and token requests: a token minted for another resource, the MCP server included, is refused here. Authorization server metadata: `https://aiheadshot.me/.well-known/oauth-authorization-server`.'
  flows:
  - authorizationUrl: https://aiheadshot.me/api/auth/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://aiheadshot.me/api/auth/oauth2/token
  - flow: clientCredentials
    tokenUrl: https://aiheadshot.me/api/auth/oauth2/token
  name: oauth2
  source: openapi/aiheadshot-me-openapi.json
scope_count: 2
scope_names:
- generate
- read
scopes:
- description: Start runs that spend credits, and file new creations in the Library.
  flows:
  - authorizationCode
  - clientCredentials
  scope: generate
- description: Read the account, models, quotes, runs, batches and the Library.
  flows:
  - authorizationCode
  - clientCredentials
  scope: read
slug: aiheadshot-me-scopes
source_filename: aiheadshot-me-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/aiheadshot-me-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/aiheadshot-me-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://aiheadshot.me/api/auth/oauth2/authorize\n    tokenUrl: https://aiheadshot.me/api/auth/oauth2/token\n  - flow: clientCredentials\n    tokenUrl: https://aiheadshot.me/api/auth/oauth2/token\n  description: 'OAuth 2.1 for an agent acting for a signed-in account: the authorization code\n    flow with PKCE (S256), or client credentials for a client registered from the dashboard.\n    Send the RFC 8707 `resource` parameter `https://aiheadshot.me/v1` on the authorization and\n    token requests: a token minted for another resource, the MCP server included, is refused\n    here. Authorization server metadata: `https://aiheadshot.me/.well-known/oauth-authorization-server`.'\nscopes:\n- scope: generate\n  description: Start runs that spend credits, and file new\
  \ creations in the Library.\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/aiheadshot-me-openapi.json\n- scope: read\n  description: Read the account, models, quotes, runs, batches and the Library.\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/aiheadshot-me-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/aiheadshot-me/scopes/aiheadshot-me-scopes.yml
summary_line: 2 scopes · authorizationCode/clientCredentials
tags:
- AI headshots
- Professional photography
token_bound: false
token_urls:
- https://aiheadshot.me/api/auth/oauth2/token
---
