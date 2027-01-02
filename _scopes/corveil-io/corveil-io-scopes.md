---
api_specs:
- filename: corveil-io-clients-openapi-generated.yml
  format: yaml
  label: Corveil AI Gateway
  slug: corveil-ai-gateway
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corveil-io/openapi/_ae-authored/corveil-io-clients-openapi-generated.yml
- filename: corveil-io-core-openapi-generated.yml
  format: yaml
  label: Corveil Webhooks
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corveil-io/openapi/_ae-authored/corveil-io-core-openapi-generated.yml
- filename: corveil-io-sensors-openapi-generated.yml
  format: yaml
  label: Corveil Sensors API
  slug: sensors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corveil-io/openapi/_ae-authored/corveil-io-sensors-openapi-generated.yml
authorization_urls:
- https://corveil.io/mcp/oauth/authorize
description: ''
docs: https://corveil.com/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Corveil Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Corveil publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Corveil API on a user''s behalf.


  Tokens are issued from https://corveil.io/mcp/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Corveil
provider_slug: corveil-io
schemes: []
scope_count: 6
scope_names:
- mcp.read
- mcp.tools
- mcp.write
- gateway:invoke
- orgs.read
- keys.provision
scopes:
- description: Read entities, search the ontology, and call read-only MCP tools.
  flows: []
  scope: mcp.read
- description: Invoke MCP tools against your Corveil ontology.
  flows: []
  scope: mcp.tools
- description: Create and modify entities, relationships, and ingested source material in your Corveil knowledge graph.
  flows: []
  scope: mcp.write
- description: Call read-only tools on MCP servers your organization has registered with Corveil.
  flows: []
  scope: gateway:invoke
- description: See your organizations.
  flows: []
  scope: orgs.read
- description: Create gateway API keys in your organizations.
  flows: []
  scope: keys.provision
slug: corveil-io-scopes
source_filename: corveil-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-24''

  method: probed

  source: https://corveil.io/.well-known/oauth-authorization-server

  docs: https://corveil.com/docs/mcp

  authorization_server: https://corveil.io

  authorization_endpoint: https://corveil.io/mcp/oauth/authorize

  token_endpoint: https://corveil.io/mcp/oauth/token

  registration_endpoint: https://corveil.io/mcp/oauth/register

  scopes:

  - {name: mcp.read, description: ''Read entities, search the ontology, and call read-only MCP tools.'', resource: ''https://corveil.io/mcp''}

  - {name: mcp.tools, description: ''Invoke MCP tools against your Corveil ontology.'', resource: ''https://corveil.io/mcp''}

  - {name: mcp.write, description: ''Create and modify entities, relationships, and ingested source material in your Corveil knowledge graph.'', resource: ''https://corveil.io/mcp'', note: ''Not implied by mcp.tools; also requires the Write to the knowledge graph permission in the caller role.''}

  - {name: ''gateway:invoke'', description: ''Call read-only tools on MCP servers your organization has registered with Corveil.'', resource: ''https://corveil.io/mcp''}

  - {name: orgs.read, description: ''See your organizations.'', note: ''Advertised by the authorization server, not by the MCP protected-resource document.''}

  - {name: keys.provision, description: ''Create gateway API keys in your organizations.'', note: ''Advertised by the authorization server, not by the MCP protected-resource document.''}

  '
source_yaml_url: https://artifacts.apis.io/corveil-io/scopes/corveil-io-scopes.yml
summary_line: 6 scopes
tags:
- Company
- AI Gateway
- Knowledge Graph
- MCP
- AI Governance
- LLM
- Agents
- Developer Tools
token_bound: false
token_urls:
- https://corveil.io/mcp/oauth/token
---
