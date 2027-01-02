---
authorization_urls:
- https://aimusicis.com/api/auth/oauth2/authorize
description: ''
docs: ''
flows:
- authorizationCode
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: Aimusicis Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Aimusicis publishes 2 OAuth 2.0 scopes via the authorizationCode and clientCredentials flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Aimusicis API on a user''s behalf.


  Tokens are issued from https://aimusicis.com/api/auth/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Aimusicis
provider_slug: aimusicis-com
schemes:
- description: 'OAuth 2.1 for an agent acting for a signed-in account: the authorization code flow with PKCE (S256), or client credentials for a client registered from the dashboard. Send the RFC 8707 `resource` parameter `https://aimusicis.com/v1` on the authorization and token requests: a token minted for another resource, the MCP server included, is refused here. Authorization server metadata: `https://aimusicis.com/.well-known/oauth-authorization-server`.'
  flows:
  - authorizationUrl: https://aimusicis.com/api/auth/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://aimusicis.com/api/auth/oauth2/token
  - flow: clientCredentials
    tokenUrl: https://aimusicis.com/api/auth/oauth2/token
  name: oauth2
  source: openapi/aimusicis-com-openapi.json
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
slug: aimusicis-com-scopes
source_filename: aimusicis-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/aimusicis-com-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/aimusicis-com-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://aimusicis.com/api/auth/oauth2/authorize\n    tokenUrl: https://aimusicis.com/api/auth/oauth2/token\n  - flow: clientCredentials\n    tokenUrl: https://aimusicis.com/api/auth/oauth2/token\n  description: 'OAuth 2.1 for an agent acting for a signed-in account: the authorization code\n    flow with PKCE (S256), or client credentials for a client registered from the dashboard.\n    Send the RFC 8707 `resource` parameter `https://aimusicis.com/v1` on the authorization and\n    token requests: a token minted for another resource, the MCP server included, is refused\n    here. Authorization server metadata: `https://aimusicis.com/.well-known/oauth-authorization-server`.'\nscopes:\n- scope: generate\n  description: Start runs that spend credits, and file new\
  \ creations in the Library.\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/aimusicis-com-openapi.json\n- scope: read\n  description: Read the account, models, quotes, runs, batches and the Library.\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/aimusicis-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/aimusicis-com/scopes/aimusicis-com-scopes.yml
summary_line: 2 scopes · authorizationCode/clientCredentials
tags:
- AI Music
- Music Generation
- Lyrics Generator
- Stem Separation
- Audio Mastering
- Music Video
- Creator Tools
token_bound: false
token_urls:
- https://aimusicis.com/api/auth/oauth2/token
---
