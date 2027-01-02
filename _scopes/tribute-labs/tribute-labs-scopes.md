---
api_specs:
- filename: tribute-labs-openapi-generated.yml
  format: yaml
  label: Tribute Labs API
  slug: tribute-labs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tribute-labs/openapi/_ae-authored/tribute-labs-openapi-generated.yml
authorization_urls: []
description: OAuth scopes for the ADIN MCP server, read from scopes_supported in ADIN's RFC 8414 authorization-server metadata (HTTP 200). ADIN publishes no scope reference page, so no scope descriptions are recorded. The MCP endpoint's 401 challenge names mcp:access.
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Tribute Labs Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Tribute Labs publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Tribute Labs API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Tribute Labs
provider_slug: tribute-labs
schemes:
- authorizationUrl: https://adin.online/oauth/authorize
  name: ADIN MCP OAuth
  tokenUrl: https://adin.online/api/oauth/token
  type: oauth2
scope_count: 5
scope_names:
- mcp:access
- mcp:submit
- mcp:admin
- mcp:investor:read
- mcp:scout:read
scopes:
- description: ''
  flows: []
  scope: mcp:access
- description: ''
  flows: []
  scope: mcp:submit
- description: ''
  flows: []
  scope: mcp:admin
- description: ''
  flows: []
  scope: mcp:investor:read
- description: ''
  flows: []
  scope: mcp:scout:read
slug: tribute-labs-scopes
source_filename: tribute-labs-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://adin.online/.well-known/oauth-authorization-server\ndescription: >-\n  OAuth scopes for the ADIN MCP server, read from scopes_supported in ADIN's RFC 8414 authorization-server\n  metadata (HTTP 200). ADIN publishes no scope reference page, so no scope descriptions are recorded.\n  The MCP endpoint's 401 challenge names mcp:access.\nschemes:\n- name: ADIN MCP OAuth\n  type: oauth2\n  authorizationUrl: https://adin.online/oauth/authorize\n  tokenUrl: https://adin.online/api/oauth/token\nscopes:\n- name: mcp:access\n  description: null\n  note: Scope named in the WWW-Authenticate challenge of https://adin.online/api/mcp/mcp.\n- name: mcp:submit\n  description: null\n- name: mcp:admin\n  description: null\n- name: mcp:investor:read\n  description: null\n- name: mcp:scout:read\n  description: null\n"
source_yaml_url: https://artifacts.apis.io/tribute-labs/scopes/tribute-labs-scopes.yml
summary_line: 5 scopes
tags:
- Company
- DAOs
- Decentralized Autonomous Organizations
- AI Agents
- Venture Capital
- Blockchain
- Web3
token_bound: false
token_urls: []
---
