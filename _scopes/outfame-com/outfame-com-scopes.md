---
api_specs:
- filename: outfame-com-agents-api-openapi.yml
  format: yaml
  label: Outfame Agents API
  slug: outfame-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outfame-com/openapi/outfame-com-agents-api-openapi.yml
authorization_urls:
- https://www.outfame.com/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Outfame Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Outfame publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Outfame API on a user''s behalf.


  Tokens are issued from https://www.outfame.com/api/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Outfame
provider_slug: outfame-com
schemes:
- description: 'OAuth 2.1 authorization code with PKCE (S256) for public clients; dynamic client registration at https://www.outfame.com/api/oauth/register. Metadata: https://www.outfame.com/.well-known/oauth-authorization-server'
  flows:
  - authorizationUrl: https://www.outfame.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://www.outfame.com/api/oauth/token
  name: oauth2
  source: openapi/outfame-com-openapi.yml
scope_count: 1
scope_names:
- account:read
scopes:
- description: 'Read your Outfame account summary: connected accounts, growth numbers and plan status'
  flows:
  - authorizationCode
  scope: account:read
slug: outfame-com-scopes
source_filename: outfame-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/outfame-com-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/outfame-com-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://www.outfame.com/oauth/authorize\n    tokenUrl: https://www.outfame.com/api/oauth/token\n  description: 'OAuth 2.1 authorization code with PKCE (S256) for public clients; dynamic client\n    registration at https://www.outfame.com/api/oauth/register. Metadata: https://www.outfame.com/.well-known/oauth-authorization-server'\nscopes:\n- scope: account:read\n  description: 'Read your Outfame account summary: connected accounts, growth numbers and plan\n    status'\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/outfame-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/outfame-com/scopes/outfame-com-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Company
- Instagram
- TikTok
- Social Media Marketing
- Growth Marketing
- Influencer Marketing
- MCP
- A2A
- AI Agents
token_bound: false
token_urls:
- https://www.outfame.com/api/oauth/token
---
