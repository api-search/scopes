---
api_specs:
- filename: audd-account-api-oauth-api-openapi.yml
  format: yaml
  label: AudD Account API (OAuth)
  slug: audd-account-api-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audd/openapi/audd-account-api-oauth-api-openapi.yml
- filename: audd-recognition-api-openapi.yml
  format: yaml
  label: AudD Recognition API
  slug: audd-recognition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audd/openapi/audd-recognition-api-openapi.yml
- filename: audd-agent-payments-api-openapi.yml
  format: yaml
  label: AudD Agent payments API
  slug: audd-agent-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audd/openapi/audd-agent-payments-api-openapi.yml
- filename: audd-custom-catalog-api-openapi.yml
  format: yaml
  label: AudD Custom catalog API
  slug: audd-custom-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audd/openapi/audd-custom-catalog-api-openapi.yml
- filename: audd-streams-api-openapi.yml
  format: yaml
  label: AudD Streams API
  slug: audd-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audd/openapi/audd-streams-api-openapi.yml
authorization_urls:
- https://dashboard.audd.io/api/oauth2/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: AudD Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'AudD publishes 10 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the AudD API on a user''s behalf.


  Tokens are issued from https://dashboard-api.audd.io/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AudD
provider_slug: audd
schemes:
- description: 'OAuth 2.1 access token of an AudD account, sent as Authorization: Bearer. Authorization code flow with PKCE (S256) and refresh tokens; dynamic client registration and client ID metadata documents are supported. Accepted by the account API (https://dashboard-api.audd.io/v1/) and the MCP server (https://mcp.audd.io); not by the recognition API on api.audd.io, which takes an api_token. Authorization server metadata: https://dashboard-api.audd.io/.well-known/oauth-authorization-server'
  flows:
  - authorizationUrl: https://dashboard.audd.io/api/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://dashboard-api.audd.io/oauth2/token
  name: oauth2
  source: openapi/audd-account-api-oauth-api-openapi.yml
- description: 'OAuth 2.1 access token of an AudD account, sent as Authorization: Bearer. Authorization code flow with PKCE (S256) and refresh tokens; dynamic client registration and client ID metadata documents are supported. Accepted by the account API (https://dashboard-api.audd.io/v1/) and the MCP server (https://mcp.audd.io); not by the recognition API on api.audd.io, which takes an api_token. Authorization server metadata: https://dashboard-api.audd.io/.well-known/oauth-authorization-server'
  flows:
  - authorizationUrl: https://dashboard.audd.io/api/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://dashboard-api.audd.io/oauth2/token
  name: oauth2
  source: openapi/audd-agent-payments-api-openapi.yml
- description: 'OAuth 2.1 access token of an AudD account, sent as Authorization: Bearer. Authorization code flow with PKCE (S256) and refresh tokens; dynamic client registration and client ID metadata documents are supported. Accepted by the account API (https://dashboard-api.audd.io/v1/) and the MCP server (https://mcp.audd.io); not by the recognition API on api.audd.io, which takes an api_token. Authorization server metadata: https://dashboard-api.audd.io/.well-known/oauth-authorization-server'
  flows:
  - authorizationUrl: https://dashboard.audd.io/api/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://dashboard-api.audd.io/oauth2/token
  name: oauth2
  source: openapi/audd-custom-catalog-api-openapi.yml
- description: 'OAuth 2.1 access token of an AudD account, sent as Authorization: Bearer. Authorization code flow with PKCE (S256) and refresh tokens; dynamic client registration and client ID metadata documents are supported. Accepted by the account API (https://dashboard-api.audd.io/v1/) and the MCP server (https://mcp.audd.io); not by the recognition API on api.audd.io, which takes an api_token. Authorization server metadata: https://dashboard-api.audd.io/.well-known/oauth-authorization-server'
  flows:
  - authorizationUrl: https://dashboard.audd.io/api/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://dashboard-api.audd.io/oauth2/token
  name: oauth2
  source: openapi/audd-recognition-api-openapi.yml
- description: 'OAuth 2.1 access token of an AudD account, sent as Authorization: Bearer. Authorization code flow with PKCE (S256) and refresh tokens; dynamic client registration and client ID metadata documents are supported. Accepted by the account API (https://dashboard-api.audd.io/v1/) and the MCP server (https://mcp.audd.io); not by the recognition API on api.audd.io, which takes an api_token. Authorization server metadata: https://dashboard-api.audd.io/.well-known/oauth-authorization-server'
  flows:
  - authorizationUrl: https://dashboard.audd.io/api/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://dashboard-api.audd.io/oauth2/token
  name: oauth2
  source: openapi/audd-streams-api-openapi.yml
scope_count: 10
scope_names:
- account:read
- api:request
- billing:pay
- billing:read
- email
- openid
- profile:read
- token:read
- token:write
- usage:read
scopes:
- description: See your plan, subscription status, and remaining allowance
  flows:
  - authorizationCode
  scope: account:read
- description: 'Make AudD API requests on your behalf: music recognition and stream management (uses your plan quota)'
  flows:
  - authorizationCode
  scope: api:request
- description: Create payment links (renewals, extra-request packs) for you to approve
  flows:
  - authorizationCode
  scope: billing:pay
- description: See your payment history and any amount owed
  flows:
  - authorizationCode
  scope: billing:read
- description: See your verified account email address
  flows:
  - authorizationCode
  scope: email
- description: Confirm your identity (OpenID Connect sign-in)
  flows:
  - authorizationCode
  scope: openid
- description: See your account email and connected sign-in methods
  flows:
  - authorizationCode
  scope: profile:read
- description: Read your AudD api_token (grants API access as you)
  flows:
  - authorizationCode
  scope: token:read
- description: Rotate (replace) your AudD api_token - the old token stops working
  flows:
  - authorizationCode
  scope: token:write
- description: See your API usage statistics (daily request counts)
  flows:
  - authorizationCode
  scope: usage:read
slug: audd-scopes
source_filename: audd-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: derived\nsource: openapi/audd-account-api-oauth-api-openapi.yml, openapi/audd-agent-payments-api-openapi.yml,\n  openapi/audd-custom-catalog-api-openapi.yml, openapi/audd-recognition-api-openapi.yml, openapi/audd-streams-api-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/audd-account-api-oauth-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://dashboard.audd.io/api/oauth2/authorize\n    tokenUrl: https://dashboard-api.audd.io/oauth2/token\n  description: 'OAuth 2.1 access token of an AudD account, sent as Authorization: Bearer. Authorization\n    code flow with PKCE (S256) and refresh tokens; dynamic client registration and client ID\n    metadata documents are supported. Accepted by the account API (https://dashboard-api.audd.io/v1/)\n    and the MCP server (https://mcp.audd.io); not by the recognition API on api.audd.io, which\n    takes an api_token. Authorization server metadata: https://dashboard-api.audd.io/.well-known/oauth-authorization-server'\n\
  - name: oauth2\n  source: openapi/audd-agent-payments-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://dashboard.audd.io/api/oauth2/authorize\n    tokenUrl: https://dashboard-api.audd.io/oauth2/token\n  description: 'OAuth 2.1 access token of an AudD account, sent as Authorization: Bearer. Authorization\n    code flow with PKCE (S256) and refresh tokens; dynamic client registration and client ID\n    metadata documents are supported. Accepted by the account API (https://dashboard-api.audd.io/v1/)\n    and the MCP server (https://mcp.audd.io); not by the recognition API on api.audd.io, which\n    takes an api_token. Authorization server metadata: https://dashboard-api.audd.io/.well-known/oauth-authorization-server'\n- name: oauth2\n  source: openapi/audd-custom-catalog-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://dashboard.audd.io/api/oauth2/authorize\n    tokenUrl: https://dashboard-api.audd.io/oauth2/token\n\
  \  description: 'OAuth 2.1 access token of an AudD account, sent as Authorization: Bearer. Authorization\n    code flow with PKCE (S256) and refresh tokens; dynamic client registration and client ID\n    metadata documents are supported. Accepted by the account API (https://dashboard-api.audd.io/v1/)\n    and the MCP server (https://mcp.audd.io); not by the recognition API on api.audd.io, which\n    takes an api_token. Authorization server metadata: https://dashboard-api.audd.io/.well-known/oauth-authorization-server'\n- name: oauth2\n  source: openapi/audd-recognition-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://dashboard.audd.io/api/oauth2/authorize\n    tokenUrl: https://dashboard-api.audd.io/oauth2/token\n  description: 'OAuth 2.1 access token of an AudD account, sent as Authorization: Bearer. Authorization\n    code flow with PKCE (S256) and refresh tokens; dynamic client registration and client ID\n    metadata documents are supported. Accepted\
  \ by the account API (https://dashboard-api.audd.io/v1/)\n    and the MCP server (https://mcp.audd.io); not by the recognition API on api.audd.io, which\n    takes an api_token. Authorization server metadata: https://dashboard-api.audd.io/.well-known/oauth-authorization-server'\n- name: oauth2\n  source: openapi/audd-streams-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://dashboard.audd.io/api/oauth2/authorize\n    tokenUrl: https://dashboard-api.audd.io/oauth2/token\n  description: 'OAuth 2.1 access token of an AudD account, sent as Authorization: Bearer. Authorization\n    code flow with PKCE (S256) and refresh tokens; dynamic client registration and client ID\n    metadata documents are supported. Accepted by the account API (https://dashboard-api.audd.io/v1/)\n    and the MCP server (https://mcp.audd.io); not by the recognition API on api.audd.io, which\n    takes an api_token. Authorization server metadata: https://dashboard-api.audd.io/.well-known/oauth-authorization-server'\n\
  scopes:\n- scope: account:read\n  description: See your plan, subscription status, and remaining allowance\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/audd-account-api-oauth-api-openapi.yml\n  - openapi/audd-agent-payments-api-openapi.yml\n  - openapi/audd-custom-catalog-api-openapi.yml\n  - openapi/audd-recognition-api-openapi.yml\n  - openapi/audd-streams-api-openapi.yml\n- scope: api:request\n  description: 'Make AudD API requests on your behalf: music recognition and stream management\n    (uses your plan quota)'\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/audd-account-api-oauth-api-openapi.yml\n  - openapi/audd-agent-payments-api-openapi.yml\n  - openapi/audd-custom-catalog-api-openapi.yml\n  - openapi/audd-recognition-api-openapi.yml\n  - openapi/audd-streams-api-openapi.yml\n- scope: billing:pay\n  description: Create payment links (renewals, extra-request packs) for you to approve\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/audd-account-api-oauth-api-openapi.yml\n\
  \  - openapi/audd-agent-payments-api-openapi.yml\n  - openapi/audd-custom-catalog-api-openapi.yml\n  - openapi/audd-recognition-api-openapi.yml\n  - openapi/audd-streams-api-openapi.yml\n- scope: billing:read\n  description: See your payment history and any amount owed\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/audd-account-api-oauth-api-openapi.yml\n  - openapi/audd-agent-payments-api-openapi.yml\n  - openapi/audd-custom-catalog-api-openapi.yml\n  - openapi/audd-recognition-api-openapi.yml\n  - openapi/audd-streams-api-openapi.yml\n- scope: email\n  description: See your verified account email address\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/audd-account-api-oauth-api-openapi.yml\n  - openapi/audd-agent-payments-api-openapi.yml\n  - openapi/audd-custom-catalog-api-openapi.yml\n  - openapi/audd-recognition-api-openapi.yml\n  - openapi/audd-streams-api-openapi.yml\n- scope: openid\n  description: Confirm your identity (OpenID Connect sign-in)\n  flows:\n\
  \  - authorizationCode\n  sources:\n  - openapi/audd-account-api-oauth-api-openapi.yml\n  - openapi/audd-agent-payments-api-openapi.yml\n  - openapi/audd-custom-catalog-api-openapi.yml\n  - openapi/audd-recognition-api-openapi.yml\n  - openapi/audd-streams-api-openapi.yml\n- scope: profile:read\n  description: See your account email and connected sign-in methods\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/audd-account-api-oauth-api-openapi.yml\n  - openapi/audd-agent-payments-api-openapi.yml\n  - openapi/audd-custom-catalog-api-openapi.yml\n  - openapi/audd-recognition-api-openapi.yml\n  - openapi/audd-streams-api-openapi.yml\n- scope: token:read\n  description: Read your AudD api_token (grants API access as you)\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/audd-account-api-oauth-api-openapi.yml\n  - openapi/audd-agent-payments-api-openapi.yml\n  - openapi/audd-custom-catalog-api-openapi.yml\n  - openapi/audd-recognition-api-openapi.yml\n  - openapi/audd-streams-api-openapi.yml\n\
  - scope: token:write\n  description: Rotate (replace) your AudD api_token - the old token stops working\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/audd-account-api-oauth-api-openapi.yml\n  - openapi/audd-agent-payments-api-openapi.yml\n  - openapi/audd-custom-catalog-api-openapi.yml\n  - openapi/audd-recognition-api-openapi.yml\n  - openapi/audd-streams-api-openapi.yml\n- scope: usage:read\n  description: See your API usage statistics (daily request counts)\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/audd-account-api-oauth-api-openapi.yml\n  - openapi/audd-agent-payments-api-openapi.yml\n  - openapi/audd-custom-catalog-api-openapi.yml\n  - openapi/audd-recognition-api-openapi.yml\n  - openapi/audd-streams-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/audd/scopes/audd-scopes.yml
summary_line: 10 scopes · authorizationCode
tags:
- Music
- Music Recognition
- Audio
- Fingerprinting
- Audio Identification
- Content Analysis
- Copyright Protection
- Stream Monitoring
- AI Agents
- MCP
- Agentic Commerce
token_bound: false
token_urls:
- https://dashboard-api.audd.io/oauth2/token
---
