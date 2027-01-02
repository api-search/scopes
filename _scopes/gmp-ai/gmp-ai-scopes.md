---
api_specs:
- filename: gmp-ai-action-api-openapi.yml
  format: yaml
  label: GMP.ai Action API
  slug: gmp-ai-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmp-ai/openapi/gmp-ai-action-api-openapi.yml
- filename: gmp-ai-ai-api-openapi.yml
  format: yaml
  label: GMP.ai AI API
  slug: gmp-ai-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmp-ai/openapi/gmp-ai-ai-api-openapi.yml
- filename: gmp-ai-default-api-openapi.yml
  format: yaml
  label: GMP.ai 대화 명령 API
  slug: gmp-ai-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmp-ai/openapi/gmp-ai-default-api-openapi.yml
- filename: gmp-ai-publish-api-openapi.yml
  format: yaml
  label: GMP.ai Publish API
  slug: gmp-ai-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmp-ai/openapi/gmp-ai-publish-api-openapi.yml
- filename: gmp-ai-write-api-openapi.yml
  format: yaml
  label: GMP.ai Write API
  slug: gmp-ai-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmp-ai/openapi/gmp-ai-write-api-openapi.yml
- filename: gmp-ai-read-api-openapi.yml
  format: yaml
  label: GMP.ai Read API
  slug: gmp-ai-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmp-ai/openapi/gmp-ai-read-api-openapi.yml
authorization_urls:
- https://cqlozjlezlpyzbirxavh.supabase.co/auth/v1/oauth/authorize
description: ''
docs: https://daas.gmp.ai/docs
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: probed
name: GMP.ai Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'GMP.ai publishes 5 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the GMP.ai API on a user''s behalf.


  Tokens are issued from https://cqlozjlezlpyzbirxavh.supabase.co/auth/v1/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: GMP.ai
provider_slug: gmp-ai
schemes:
- authorization_endpoint: https://mcp.gmp.ai/authorize
  dynamic_client_registration: true
  issuer: https://mcp.gmp.ai
  name: gmp-gateway-oauth
  note: Advertised by the GEOcare gateway authorization-server metadata (HTTP 200).
  pkce: S256
  token_endpoint: https://mcp.gmp.ai/token
- flows:
  - authorizationUrl: https://cqlozjlezlpyzbirxavh.supabase.co/auth/v1/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://cqlozjlezlpyzbirxavh.supabase.co/auth/v1/oauth/token
  name: oauth2
  note: SmartDash and LOGGER ACT OpenAPI declare this flow with an empty scope map.
  source: openapi/gmp-ai-smartdash-api-openapi.yml
scope_count: 5
scope_names:
- geo.read
- geo.act
- nunchi:read
- nunchi:write
- openid email profile
scopes:
- description: Read access to GEOcare data tools (scopes_supported in the protected-resource and authorization-server metadata).
  flows: []
  scope: geo.read
- description: Action tools (crawls, analyses, settings changes) — scopes_supported in the protected-resource metadata; the OpenAPI tags these operations "action".
  flows: []
  scope: geo.act
- description: Read scope named in the WWW-Authenticate challenge.
  flows: []
  scope: nunchi:read
- description: Write scope named in the WWW-Authenticate challenge.
  flows: []
  scope: nunchi:write
- description: OIDC scopes named in the WWW-Authenticate challenge for the SmartDash MCP server.
  flows: []
  scope: openid email profile
slug: gmp-ai-scopes
source_filename: gmp-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://mcp.gmp.ai/.well-known/oauth-authorization-server\n- https://api.gmp.ai/.well-known/oauth-protected-resource\n- https://mcp.gmp.ai/nunchi (401 WWW-Authenticate)\n- https://mcp.gmp.ai/smartdash (401 WWW-Authenticate)\ndocs: https://daas.gmp.ai/docs\nschemes:\n- name: gmp-gateway-oauth\n  issuer: https://mcp.gmp.ai\n  authorization_endpoint: https://mcp.gmp.ai/authorize\n  token_endpoint: https://mcp.gmp.ai/token\n  pkce: S256\n  dynamic_client_registration: true\n  note: Advertised by the GEOcare gateway authorization-server metadata (HTTP 200).\n- name: oauth2\n  source: openapi/gmp-ai-smartdash-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://cqlozjlezlpyzbirxavh.supabase.co/auth/v1/oauth/authorize\n    tokenUrl: https://cqlozjlezlpyzbirxavh.supabase.co/auth/v1/oauth/token\n  note: SmartDash and LOGGER ACT OpenAPI declare this flow with an empty scope map.\nscopes:\n- name: geo.read\n\
  \  service: GEOcare (api.gmp.ai/geocare-user, mcp.gmp.ai/geocare-user)\n  description: Read access to GEOcare data tools (scopes_supported in the protected-resource and authorization-server metadata).\n  evidence: https://api.gmp.ai/.well-known/oauth-protected-resource\n- name: geo.act\n  service: GEOcare\n  description: Action tools (crawls, analyses, settings changes) — scopes_supported in the protected-resource metadata; the OpenAPI tags these operations \"action\".\n  evidence: https://mcp.gmp.ai/.well-known/oauth-authorization-server\n- name: nunchi:read\n  service: nunchi (mcp.gmp.ai/nunchi)\n  description: Read scope named in the WWW-Authenticate challenge.\n  evidence: https://mcp.gmp.ai/nunchi\n- name: nunchi:write\n  service: nunchi (mcp.gmp.ai/nunchi)\n  description: Write scope named in the WWW-Authenticate challenge.\n  evidence: https://mcp.gmp.ai/nunchi\n- name: openid email profile\n  service: SmartDash (mcp.gmp.ai/smartdash)\n  description: OIDC scopes named in the WWW-Authenticate\
  \ challenge for the SmartDash MCP server.\n  evidence: https://mcp.gmp.ai/smartdash\n"
source_yaml_url: https://artifacts.apis.io/gmp-ai/scopes/gmp-ai-scopes.yml
summary_line: 5 scopes · authorizationCode
tags:
- Company
- Marketing
- Advertising
- AI Search Optimization
- Content Marketing
- Data as a Service
- MCP
- South Korea
token_bound: false
token_urls:
- https://cqlozjlezlpyzbirxavh.supabase.co/auth/v1/oauth/token
---
