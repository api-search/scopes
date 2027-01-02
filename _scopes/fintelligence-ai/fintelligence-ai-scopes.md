---
api_specs:
- filename: fintelligence-ai-criminal-api-openapi.yml
  format: yaml
  label: Fintelligence Criminal API
  slug: fintelligence-ai-criminal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintelligence-ai/openapi/fintelligence-ai-criminal-api-openapi.yml
- filename: fintelligence-ai-peps-api-openapi.yml
  format: yaml
  label: Fintelligence PEPs API
  slug: fintelligence-ai-peps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintelligence-ai/openapi/fintelligence-ai-peps-api-openapi.yml
- filename: fintelligence-ai-query-api-openapi.yml
  format: yaml
  label: Fintelligence Query API
  slug: fintelligence-ai-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintelligence-ai/openapi/fintelligence-ai-query-api-openapi.yml
- filename: fintelligence-ai-sanctions-api-openapi.yml
  format: yaml
  label: Fintelligence Sanctions API
  slug: fintelligence-ai-sanctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintelligence-ai/openapi/fintelligence-ai-sanctions-api-openapi.yml
authorization_urls:
- https://online.fintelligence.ai/api/oauth/authorize
description: ''
docs: https://fintelligence.ai/developers#oauth
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Fintelligence Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Fintelligence publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Fintelligence API on a user''s behalf.


  Tokens are issued from https://online.fintelligence.ai/api/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Fintelligence
provider_slug: fintelligence-ai
schemes:
- description: 'For AI agents acting for a user, who approves the agent once. Authorization code with PKCE (S256); register the client at https://online.fintelligence.ai/api/oauth/register or use the URL of its client metadata document as client_id. Send the access token as `Authorization: Bearer <token>`. Metadata: https://online.fintelligence.ai/.well-known/oauth-authorization-server'
  flows:
  - authorizationUrl: https://online.fintelligence.ai/api/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://online.fintelligence.ai/api/oauth/token
  name: oauth2
  source: openapi/fintelligence-ai-openapi.yml
scope_count: 1
scope_names:
- screening
scopes:
- description: Screen people and companies against sanctions, PEP and criminal lists and in adverse media
  flows:
  - authorizationCode
  scope: screening
slug: fintelligence-ai-scopes
source_filename: fintelligence-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://fintelligence.ai/developers#oauth\nschemes:\n- name: oauth2\n  source: openapi/fintelligence-ai-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://online.fintelligence.ai/api/oauth/authorize\n    tokenUrl: https://online.fintelligence.ai/api/oauth/token\n  description: 'For AI agents acting for a user, who approves the agent once. Authorization code with PKCE (S256); register the client at https://online.fintelligence.ai/api/oauth/register or use the URL of its client metadata document as client_id. Send the access token as `Authorization: Bearer <token>`. Metadata: https://online.fintelligence.ai/.well-known/oauth-authorization-server'\nscopes:\n- scope: screening\n  description: Screen people and companies against sanctions, PEP and criminal lists and in adverse media\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/fintelligence-ai-openapi.yml\n  - https://online.fintelligence.ai/.well-known/oauth-authorization-server\n\
  \  note: The only scope in scopes_supported of the authorization server and protected resource metadata. Send resource=https://online.fintelligence.ai/api/mcp/ for an MCP-only token, or omit it (or send https://online.fintelligence.ai) for a token that also works at the REST search endpoints.\ndocs: https://fintelligence.ai/developers#oauth\n"
source_yaml_url: https://artifacts.apis.io/fintelligence-ai/scopes/fintelligence-ai-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Company
- AML
- KYC
- Sanctions Screening
- PEP Screening
- Adverse Media
- Compliance
- RegTech
- MCP
token_bound: false
token_urls:
- https://online.fintelligence.ai/api/oauth/token
---
