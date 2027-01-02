---
api_specs:
- filename: ripae-ai-party-api-openapi.yml
  format: yaml
  label: Ripae Party API
  slug: ripae-ai-party-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ripae-ai/openapi/ripae-ai-party-api-openapi.yml
- filename: ripae-ai-public-api-openapi.yml
  format: yaml
  label: Ripae Public API
  slug: ripae-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ripae-ai/openapi/ripae-ai-public-api-openapi.yml
authorization_urls:
- https://record.ripae.ai/oauth/authorize
description: ''
docs: https://ripae.ai/mcp
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Ripae Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Ripae publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Ripae API on a user''s behalf.


  Tokens are issued from https://record.ripae.ai/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Ripae
provider_slug: ripae-ai
schemes:
- description: Authorization code with PKCE S256. The client registers at /oauth/register. Server metadata is at /.well-known/oauth-authorization-server.
  flows:
  - authorizationUrl: https://record.ripae.ai/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://record.ripae.ai/oauth/token
  name: ripae
  source: openapi/ripae-ai-openapi.yml
scope_count: 1
scope_names:
- ripae
scopes:
- description: Act for the company that signed in.
  flows:
  - authorizationCode
  scope: ripae
slug: ripae-ai-scopes
source_filename: ripae-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/ripae-ai-openapi.yml\n- https://record.ripae.ai/.well-known/oauth-authorization-server\nschemes:\n- name: ripae\n  source: openapi/ripae-ai-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://record.ripae.ai/oauth/authorize\n    tokenUrl: https://record.ripae.ai/oauth/token\n  description: Authorization code with PKCE S256. The client registers at /oauth/register. Server metadata is at /.well-known/oauth-authorization-server.\nscopes:\n- scope: ripae\n  description: Act for the company that signed in.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/ripae-ai-openapi.yml\ndocs: https://ripae.ai/mcp\n"
source_yaml_url: https://artifacts.apis.io/ripae-ai/scopes/ripae-ai-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Company
- Agents
- MCP
- Deal Records
- Contracts
- Ledger
- Verification
- A2A
- Fintech
token_bound: false
token_urls:
- https://record.ripae.ai/oauth/token
---
