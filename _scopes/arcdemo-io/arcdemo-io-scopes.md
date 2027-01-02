---
api_specs:
- filename: arcdemo-io-openapi-generated.yml
  format: yaml
  label: ArcDemo Demo Agent API
  slug: demo-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcdemo-io/openapi/_ae-authored/arcdemo-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://docs.arcdemo.io/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: ArcDemo Scopes
name_suffix: OAuth Scopes
note: MCP scopes are read from the live RFC 9728 protected-resource document; users choose one workspace and the scopes a client gets at sign-in. agents:converse is the API-key scope documented for the Demo Agent API.
oauth_evidence: true
overview: 'ArcDemo publishes 22 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the ArcDemo API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ArcDemo
provider_slug: arcdemo-io
schemes: []
scope_count: 22
scope_names:
- workspace:read
- demos:read
- assets:read
- voices:read
- demos:write
- workspace:knowledge:read
- agents:read
- voice:generate
- assets:write
- demos:publish
- links:write
- analytics:read
- analytics:sessions:read
- leads:read
- integrations:read
- integrations:write
- crm:write
- crm:read
- agent:write
- agents:write
- leads:write
- agents:converse
scopes:
- description: ''
  flows: []
  scope: workspace:read
- description: ''
  flows: []
  scope: demos:read
- description: ''
  flows: []
  scope: assets:read
- description: ''
  flows: []
  scope: voices:read
- description: ''
  flows: []
  scope: demos:write
- description: ''
  flows: []
  scope: workspace:knowledge:read
- description: ''
  flows: []
  scope: agents:read
- description: ''
  flows: []
  scope: voice:generate
- description: ''
  flows: []
  scope: assets:write
- description: ''
  flows: []
  scope: demos:publish
- description: ''
  flows: []
  scope: links:write
- description: ''
  flows: []
  scope: analytics:read
- description: ''
  flows: []
  scope: analytics:sessions:read
- description: ''
  flows: []
  scope: leads:read
- description: ''
  flows: []
  scope: integrations:read
- description: ''
  flows: []
  scope: integrations:write
- description: ''
  flows: []
  scope: crm:write
- description: ''
  flows: []
  scope: crm:read
- description: ''
  flows: []
  scope: agent:write
- description: ''
  flows: []
  scope: agents:write
- description: ''
  flows: []
  scope: leads:write
- description: Talk to demo agents
  flows: []
  scope: agents:converse
slug: arcdemo-io-scopes
source_filename: arcdemo-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: ArcDemo OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://mcp.arcdemo.io/.well-known/oauth-protected-resource (HTTP 200, scopes_supported); https://docs.arcdemo.io/agent-api\ndocs: https://docs.arcdemo.io/mcp-server\nscopes:\n- scope: workspace:read\n  source: probed\n  surface: mcp\n- scope: demos:read\n  source: probed\n  surface: mcp\n- scope: assets:read\n  source: probed\n  surface: mcp\n- scope: voices:read\n  source: probed\n  surface: mcp\n- scope: demos:write\n  source: probed\n  surface: mcp\n- scope: workspace:knowledge:read\n  source: probed\n  surface: mcp\n- scope: agents:read\n  source: probed\n  surface: mcp\n- scope: voice:generate\n  source: probed\n  surface: mcp\n- scope: assets:write\n  source: probed\n  surface: mcp\n- scope: demos:publish\n  source: probed\n  surface: mcp\n- scope: links:write\n  source: probed\n  surface: mcp\n- scope: analytics:read\n  source: probed\n  surface: mcp\n- scope: analytics:sessions:read\n  source:\
  \ probed\n  surface: mcp\n- scope: leads:read\n  source: probed\n  surface: mcp\n- scope: integrations:read\n  source: probed\n  surface: mcp\n- scope: integrations:write\n  source: probed\n  surface: mcp\n- scope: crm:write\n  source: probed\n  surface: mcp\n- scope: crm:read\n  source: probed\n  surface: mcp\n- scope: agent:write\n  source: probed\n  surface: mcp\n- scope: agents:write\n  source: probed\n  surface: mcp\n- scope: leads:write\n  source: probed\n  surface: mcp\n- scope: agents:converse\n  description: Talk to demo agents\n  source: searched\n  surface: demo-agent-api\n  docs: https://docs.arcdemo.io/agent-api\nnote: MCP scopes are read from the live RFC 9728 protected-resource document; users choose one workspace and the scopes a client gets at sign-in. agents:converse is the API-key scope documented for the Demo Agent API.\n"
source_yaml_url: https://artifacts.apis.io/arcdemo-io/scopes/arcdemo-io-scopes.yml
summary_line: 22 scopes
tags:
- Company
- Interactive Demos
- Product Demos
- Sales Enablement
- Demo Automation
- AI Agents
- MCP
- Lead Capture
- Analytics
token_bound: false
token_urls: []
---
