---
api_specs:
- filename: apoxy-reference-openapi-generated.yml
  format: yaml
  label: Apoxy Platform API
  slug: reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apoxy/openapi/_ae-authored/apoxy-reference-openapi-generated.yml
- filename: apoxy-clrk-openapi-generated.yml
  format: yaml
  label: Apoxy CLRK API
  slug: clrk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apoxy/openapi/_ae-authored/apoxy-clrk-openapi-generated.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Apoxy Scopes
name_suffix: OAuth Scopes
note: The public MCP reference documents API-key auth (X-Apoxy-API-Key); the OAuth metadata was read from the served well-known documents, not from prose docs.
oauth_evidence: true
overview: 'Apoxy publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Apoxy API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Apoxy
provider_slug: apoxy
schemes: []
scope_count: 1
scope_names:
- mcp:query
scopes:
- description: Query access to the Apoxy MCP server (https://api.apoxy.dev/mcp); advertised in scopes_supported of both the protected-resource and authorization-server metadata.
  flows: []
  scope: mcp:query
slug: apoxy-scopes
source_filename: apoxy-scopes.yml
source_heading: OAuth Scopes
source_url: https://api.apoxy.dev/.well-known/oauth-protected-resource
source_yaml: "name: Apoxy OAuth scopes\ngenerated: '2026-12-09'\nmethod: probed\nsource: https://api.apoxy.dev/.well-known/oauth-protected-resource\nsources:\n- https://api.apoxy.dev/.well-known/oauth-protected-resource\n- https://api.apoxy.dev/.well-known/oauth-authorization-server\nscopes:\n- name: mcp:query\n  description: Query access to the Apoxy MCP server (https://api.apoxy.dev/mcp); advertised in scopes_supported of both the protected-resource and authorization-server metadata.\n  resource: https://api.apoxy.dev/mcp\nnote: The public MCP reference documents API-key auth (X-Apoxy-API-Key); the OAuth metadata was read from the served well-known documents, not from prose docs.\n"
source_yaml_url: https://artifacts.apis.io/apoxy/scopes/apoxy-scopes.yml
summary_line: 1 scope
tags:
- Company
- API Gateway
- Edge Computing
- Envoy
- Kubernetes
- Networking
- Tunneling
- MCP
- Observability
token_bound: false
token_urls: []
---
