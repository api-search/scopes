---
api_specs:
- filename: momentra-org-openapi.yml
  format: yaml
  label: Momentra Events API
  slug: momentra-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/momentra-org/openapi/momentra-org-openapi.yml
- filename: momentra-org-zeroclick-agent-openapi.yml
  format: yaml
  label: Momentra ZeroClick Agent API
  slug: momentra-zeroclick-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/momentra-org/openapi/momentra-org-zeroclick-agent-openapi.yml
authorization_urls:
- https://mcp.momentra.org/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Momentra Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Momentra publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Momentra API on a user''s behalf.


  Tokens are issued from https://mcp.momentra.org/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Momentra
provider_slug: momentra-org
schemes:
- description: 'MCP auth: OAuth 2.1 + PKCE with Client ID Metadata Documents (CIMD). Authorization-server metadata (RFC 8414) and protected-resource metadata (RFC 9728) are served from the MCP endpoint origin (mcp.momentra.org).'
  flows:
  - authorizationUrl: https://mcp.momentra.org/authorize
    flow: authorizationCode
    tokenUrl: https://mcp.momentra.org/token
  name: oauth2
  source: openapi/momentra-org-openapi.yml
scope_count: 1
scope_names:
- mcp
scopes:
- description: Access the Momentra Events MCP tools for the linked account.
  flows:
  - authorizationCode
  scope: mcp
slug: momentra-org-scopes
source_filename: momentra-org-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/momentra-org-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/momentra-org-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://mcp.momentra.org/authorize\n    tokenUrl: https://mcp.momentra.org/token\n  description: 'MCP auth: OAuth 2.1 + PKCE with Client ID Metadata Documents (CIMD). Authorization-server\n    metadata (RFC 8414) and protected-resource metadata (RFC 9728) are served from the MCP endpoint\n    origin (mcp.momentra.org).'\nscopes:\n- scope: mcp\n  description: Access the Momentra Events MCP tools for the linked account.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/momentra-org-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/momentra-org/scopes/momentra-org-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Event
- Local Events
- Calendar
- Event Data
- MCP
- Agents
token_bound: false
token_urls:
- https://mcp.momentra.org/token
---
