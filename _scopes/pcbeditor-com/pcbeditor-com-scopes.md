---
api_specs:
- filename: pcbeditor-com-agent-api-api-openapi.yml
  format: yaml
  label: PCBEditor Agent API
  slug: pcbeditor-com-agent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pcbeditor-com/openapi/pcbeditor-com-agent-api-api-openapi.yml
authorization_urls:
- https://mcp.pcbeditor.com/oauth/authorize
description: ''
docs: https://pcbeditor.com/mcp
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: PCBEditor Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'PCBEditor publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the PCBEditor API on a user''s behalf.


  Tokens are issued from https://mcp.pcbeditor.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: PCBEditor
provider_slug: pcbeditor-com
schemes:
- flows:
  - authorizationUrl: https://mcp.pcbeditor.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://mcp.pcbeditor.com/oauth/token
  name: oauth2
  source: openapi/pcbeditor-com-agent-api-openapi.yml
scope_count: 1
scope_names:
- pcb
scopes:
- description: Design, read, check and export your PCBEditor boards
  flows:
  - authorizationCode
  scope: pcb
slug: pcbeditor-com-scopes
source_filename: pcbeditor-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- openapi/pcbeditor-com-agent-api-openapi.yml\n- https://pcbeditor.com/mcp\nschemes:\n- name: oauth2\n  source: openapi/pcbeditor-com-agent-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://mcp.pcbeditor.com/oauth/authorize\n    tokenUrl: https://mcp.pcbeditor.com/oauth/token\nscopes:\n- scope: pcb\n  description: Design, read, check and export your PCBEditor boards\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/pcbeditor-com-agent-api-openapi.yml\ndocs: https://pcbeditor.com/mcp\n"
source_yaml_url: https://artifacts.apis.io/pcbeditor-com/scopes/pcbeditor-com-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Company
- PCB Design
- Electronics
- EDA
- Hardware
- MCP
- AI Agents
- KI Cad
token_bound: false
token_urls:
- https://mcp.pcbeditor.com/oauth/token
---
