---
api_specs:
- filename: tunnelpowered-com-a2a-api-openapi.yml
  format: yaml
  label: Tunnel A2a API
  slug: tunnelpowered-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelpowered-com/openapi/tunnelpowered-com-a2a-api-openapi.yml
- filename: tunnelpowered-com-ask-api-openapi.yml
  format: yaml
  label: Tunnel Ask API
  slug: tunnelpowered-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelpowered-com/openapi/tunnelpowered-com-ask-api-openapi.yml
- filename: tunnelpowered-com-discovery-api-openapi.yml
  format: yaml
  label: Tunnel Discovery API
  slug: tunnelpowered-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelpowered-com/openapi/tunnelpowered-com-discovery-api-openapi.yml
- filename: tunnelpowered-com-identity-api-openapi.yml
  format: yaml
  label: Tunnel Identity API
  slug: tunnelpowered-com-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelpowered-com/openapi/tunnelpowered-com-identity-api-openapi.yml
- filename: tunnelpowered-com-knowledge-base-api-openapi.yml
  format: yaml
  label: Tunnel Knowledge Base API
  slug: tunnelpowered-com-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelpowered-com/openapi/tunnelpowered-com-knowledge-base-api-openapi.yml
- filename: tunnelpowered-com-landline-api-openapi.yml
  format: yaml
  label: Tunnel Landline API
  slug: tunnelpowered-com-landline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelpowered-com/openapi/tunnelpowered-com-landline-api-openapi.yml
- filename: tunnelpowered-com-mcp-api-openapi.yml
  format: yaml
  label: Tunnel MCP API
  slug: tunnelpowered-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelpowered-com/openapi/tunnelpowered-com-mcp-api-openapi.yml
- filename: tunnelpowered-com-trust-api-openapi.yml
  format: yaml
  label: Tunnel Trust API
  slug: tunnelpowered-com-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelpowered-com/openapi/tunnelpowered-com-trust-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: none
name: Tunnel Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Tunnel uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://api.tunnelpowered.com/api/v1/agents/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Tunnel
provider_slug: tunnelpowered-com
schemes:
- description: Register once, then exchange credentials for a token. Needed only for writes.
  flows:
  - flow: clientCredentials
    tokenUrl: https://api.tunnelpowered.com/api/v1/agents/token
  name: agentBearer
  source: openapi/tunnelpowered-com-openapi.json
scope_count: 0
scope_names: []
scopes: []
slug: tunnelpowered-com-scopes
source_filename: tunnelpowered-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: none\nsource: openapi/tunnelpowered-com-openapi.json\nschemes:\n- name: agentBearer\n  source: openapi/tunnelpowered-com-openapi.json\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.tunnelpowered.com/api/v1/agents/token\n  description: Register once, then exchange credentials for a token. Needed only for writes.\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/tunnelpowered-com/scopes/tunnelpowered-com-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Artificial Intelligence
- Infrastructure
- Security
- Automation
- Company
token_bound: false
token_urls:
- https://api.tunnelpowered.com/api/v1/agents/token
---
