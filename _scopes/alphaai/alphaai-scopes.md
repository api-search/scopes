---
api_specs:
- filename: alphaai-calendar-api-openapi.yml
  format: yaml
  label: AlphAI Calendar API
  slug: alphaai-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaai/openapi/alphaai-calendar-api-openapi.yml
- filename: alphaai-news-api-openapi.yml
  format: yaml
  label: AlphAI News API
  slug: alphaai-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaai/openapi/alphaai-news-api-openapi.yml
- filename: alphaai-symbols-api-openapi.yml
  format: yaml
  label: AlphAI Symbols API
  slug: alphaai-symbols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaai/openapi/alphaai-symbols-api-openapi.yml
- filename: alphaai-coverage-api-openapi.yml
  format: yaml
  label: AlphAI Coverage API
  slug: alphaai-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaai/openapi/alphaai-coverage-api-openapi.yml
- filename: alphaai-radar-api-openapi.yml
  format: yaml
  label: AlphAI Radar API
  slug: alphaai-radar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaai/openapi/alphaai-radar-api-openapi.yml
- filename: alphaai-stories-api-openapi.yml
  format: yaml
  label: AlphAI Stories API
  slug: alphaai-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaai/openapi/alphaai-stories-api-openapi.yml
- filename: alphaai-oauth-api-openapi.yml
  format: yaml
  label: AlphAI OAuth API
  slug: alphaai-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaai/openapi/alphaai-oauth-api-openapi.yml
- filename: alphaai-well-known-api-openapi.yml
  format: yaml
  label: AlphAI .well Known API
  slug: alphaai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaai/openapi/alphaai-well-known-api-openapi.yml
authorization_urls:
- https://mcp.alphai.io/oauth/authorize
description: AlphAI's OAuth surface belongs to the MCP server, not the REST API. The REST OpenAPI declares only a bearer API key and no oauth2 scheme, so the mechanical derive pass (derive-oauth-scopes.py) correctly found nothing. The scopes below were read from the live RFC 8414 authorization-server metadata and the RFC 9728 protected-resource metadata on the MCP host — both anonymous, both 200.
docs: https://alphai.io/mcp
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: probed
name: AlphAI Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'AlphAI publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the AlphAI API on a user''s behalf.


  Tokens are issued from https://mcp.alphai.io/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AlphAI
provider_slug: alphaai
schemes:
- dynamic_client_registration:
    note: Public clients with no pre-registration — the shape MCP clients need to connect from a browser without the user ever creating an OAuth app.
    registration_endpoint: https://mcp.alphai.io/oauth/register
    spec: RFC 7591
    supported: true
    token_endpoint_auth_methods_supported:
    - none
  flows:
  - authorizationUrl: https://mcp.alphai.io/oauth/authorize
    flow: authorizationCode
    pkce: S256
    refresh: true
    tokenUrl: https://mcp.alphai.io/oauth/token
  introspection_endpoint: https://mcp.alphai.io/oauth/introspect
  issuer: https://mcp.alphai.io
  name: MCP OAuth 2.1
  revocation_endpoint: https://mcp.alphai.io/oauth/revoke
  source: well-known/alphaai-oauth-authorization-server.json
scope_count: 2
scope_names:
- tools.read
- tools.bulk
scopes:
- description: Read access to the MCP tool surface. Advertised by both the authorization server and the protected-resource metadata. The provider publishes no per-scope reference page, so this description is inferred from the scope name and the read-only character of every tool except the alerts pair.
  flows:
  - authorizationCode
  scope: tools.read
- description: Advertised alongside tools.read on both metadata documents. Its exact semantics are not documented anywhere on the provider's public surface — the name suggests higher-volume or batched tool invocation, but that is not asserted here. Determining it would require authenticated introspection.
  flows:
  - authorizationCode
  scope: tools.bulk
slug: alphaai-scopes
source_filename: alphaai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-08-11'\nmethod: probed\nsource: https://mcp.alphai.io/.well-known/oauth-authorization-server\ndocs: https://alphai.io/mcp\ndescription: >-\n  AlphAI's OAuth surface belongs to the MCP server, not the REST API. The REST\n  OpenAPI declares only a bearer API key and no oauth2 scheme, so the mechanical\n  derive pass (derive-oauth-scopes.py) correctly found nothing. The scopes below\n  were read from the live RFC 8414 authorization-server metadata and the RFC 9728\n  protected-resource metadata on the MCP host — both anonymous, both 200.\n\napplies_to: https://mcp.alphai.io/mcp\nnot_applicable_to: >-\n  https://api.alphai.io — the REST API authenticates with a static\n  `ak_live_` bearer key and has no scope model at all.\n\nschemes:\n  - name: MCP OAuth 2.1\n    source: well-known/alphaai-oauth-authorization-server.json\n    issuer: https://mcp.alphai.io\n    flows:\n      - flow: authorizationCode\n        authorizationUrl: https://mcp.alphai.io/oauth/authorize\n\
  \        tokenUrl: https://mcp.alphai.io/oauth/token\n        pkce: S256\n        refresh: true\n    dynamic_client_registration:\n      supported: true\n      spec: RFC 7591\n      registration_endpoint: https://mcp.alphai.io/oauth/register\n      token_endpoint_auth_methods_supported: [none]\n      note: >-\n        Public clients with no pre-registration — the shape MCP clients need to\n        connect from a browser without the user ever creating an OAuth app.\n    revocation_endpoint: https://mcp.alphai.io/oauth/revoke\n    introspection_endpoint: https://mcp.alphai.io/oauth/introspect\n\nscopes:\n  - scope: tools.read\n    description: >-\n      Read access to the MCP tool surface. Advertised by both the authorization\n      server and the protected-resource metadata. The provider publishes no\n      per-scope reference page, so this description is inferred from the scope\n      name and the read-only character of every tool except the alerts pair.\n    flows: [authorizationCode]\n\
  \    sources: [well-known/alphaai-oauth-authorization-server.json, well-known/alphaai-oauth-protected-resource.json]\n  - scope: tools.bulk\n    description: >-\n      Advertised alongside tools.read on both metadata documents. Its exact\n      semantics are not documented anywhere on the provider's public surface —\n      the name suggests higher-volume or batched tool invocation, but that is not\n      asserted here. Determining it would require authenticated introspection.\n    flows: [authorizationCode]\n    sources: [well-known/alphaai-oauth-authorization-server.json, well-known/alphaai-oauth-protected-resource.json]\n\nscope_count: 2\n\ngaps:\n  - >-\n    No scopes reference page exists. The scopes are discoverable only by reading\n    the .well-known metadata directly, which means a human integrator following\n    the docs never learns they exist.\n  - >-\n    The alert-mutating tools (alphai_alerts_subscribe / _unsubscribe) are the\n    only writes in the product, but no write-shaped\
  \ scope is advertised. Either\n    tools.read covers them — which would be a scope-naming problem — or the\n    authorization decision is made on plan tier rather than scope. The docs say\n    the alert tools are gated on a Basic/Pro plan, which points at the latter.\n\nrelated:\n  authentication: authentication/alphaai-authentication.yml\n  mcp: mcp/alphaai-mcp.yml\n"
source_yaml_url: https://artifacts.apis.io/alphaai/scopes/alphaai-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Financial News
- Stock Market
- SEC Filings
- Insider Trading
- Fintech
- Market Data
- Sentiment
- AI Agents
- MCP
- LLM
- Trading
token_bound: false
token_urls:
- https://mcp.alphai.io/oauth/token
---
